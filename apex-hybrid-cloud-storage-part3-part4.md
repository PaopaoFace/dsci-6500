# Apex 金融分析公司 · 安全合规框架与实施计划

本文承接混合云存储架构设计。第三部分只给出云安全与合规的思路框架。第四部分给出四个实施阶段的任务、目标和核心代码。代码是 Terraform 片段，使用同一套名称，按阶段衔接，不构成一份可以直接 `apply` 的完整仓库。

物理专线、账户编号和数据库口令都用变量表示。口令只从 Secrets Manager 注入，不写进本文。

## 1. 实施所继承的决定

| 项目 | 决定 |
| --- | --- |
| 平台 | 只使用 AWS。主区域 `us-east-1`，灾备区域 `us-west-2` |
| 容灾级别 | 温备。灾备计算约为主区域的 20%，数据保留完整副本 |
| 恢复指标 | RTO < 1 小时，RPO < 15 分钟 |
| 对象存储 | S3。版本控制、SSE-KMS、阻止公共访问。审计桶启用 Object Lock |
| 复制 | S3 跨区域复制加复制时间控制。删除标记不复制 |
| 交易库 | RDS for MySQL，Multi-AZ，存储为 io2 Block Express。灾备区域保留跨区域只读副本 |
| 应用 | EKS。容器无状态，业务数据只在 RDS 和 S3 |
| 身份 | IAM Identity Center 联合本地 Active Directory。人员不使用长期访问密钥 |
| 网络 | Direct Connect 经 Direct Connect Gateway 接入两端的 Transit Gateway。站点到站点 VPN 作备份 |
| 流量切换 | Route 53 故障转移。数据库提升和集群扩容由运行手册执行 |
| 本地网段 | `192.168.0.0/16`，迁移期继续运行遗留库、HSM 和 Active Directory |

账户分为网络、生产、灾备、日志、备份五个。生产 VPC `10.20.0.0/16`，检查 VPC `10.30.0.0/16`，灾备 VPC `10.40.0.0/16`。每个业务 VPC 跨 3 个可用区，子网分为公有、应用私有、数据三层。

资源统一打这些标签：`Project=apex`、`Environment`、`DataClassification`（`internal`、`confidential`、`restricted`）、`Compliance`（`pci`、`gdpr`、`hipaa` 或其组合）、`Backup=daily`。

```mermaid
flowchart LR
  P1[阶段一 网络与基础设施] --> P2[阶段二 数据迁移]
  P2 --> P3[阶段三 安全集成]
  P3 --> P4[阶段四 灾难恢复与测试]
```

后一阶段的入口条件就是前一阶段的出口条件。网络路径没有验收，不迁数据。校验和没有通过，不把生产读写切到云上。审计和加密没有启用，不做区域切换演练。

## 2. 第三部分 · 云安全与合规架构（思路框架）

本节说明控制要落在哪里，以及它和哪个合规主题对应。具体资源在第四部分第三阶段创建。

### 2.1 身份与访问

人员走 IAM Identity Center 权限集，应用走 IAM 角色的临时凭证，资源侧再用桶策略、密钥策略和服务控制策略兜底。权限集按岗位划分，属性标签决定同岗位的人能碰到哪一类数据。

| 角色 | 权限范围 | MFA |
| --- | --- | --- |
| 平台管理员 | 网络与计算。不能读取业务数据，不能删除备份 | FIDO2 硬件密钥 |
| 数据库管理员 | 数据库运维。连接生产库需要限时审批 | FIDO2 硬件密钥 |
| 安全审计员 | 全账户只读，包含日志和合规报告 | 软件 MFA |
| 备份操作员 | 发起备份和恢复。不能修改保管库锁定 | 软件 MFA |
| 开发人员 | 仅开发和测试账户 | 软件 MFA |
| 分析师 | 只读 `analytics/` 前缀中已脱敏的数据集。不能读取 `restricted/` 和 `pci/`，不能导出生产库 | 软件 MFA |

分析师是这一部分补上的岗位。分析负载不直接查询交易库，只读数据管道写入分析前缀的结果。

ABAC 使用三个条件键。`aws:PrincipalTag/Environment` 必须等于资源标签 `Environment`。`DataClassification=restricted` 的对象还要求主体标签 `DataClassification=restricted`。缺少标签的主体和对象都拒绝，避免“没打标签就放开”。

下面是分析师权限集里的条件示意，不是完整策略：

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::apex-prod-data/analytics/*",
  "Condition": {
    "StringEquals": {
      "aws:PrincipalTag/Role": "analyst",
      "s3:ExistingObjectTag/DataClassification": "confidential"
    },
    "Bool": { "aws:MultiFactorAuthPresent": "true" }
  }
}
```

同一权限集里用一条显式 `Deny` 覆盖 `restricted/`、`pci/` 前缀，以及 `s3:GetObject` 以外的写操作。服务控制策略在组织根上禁止关闭 CloudTrail、关闭加密，以及在 `us-east-1` 和 `us-west-2` 之外创建资源。根账户启用 MFA 后封存。

### 2.2 加密与密钥

静态数据使用 AES-256，由 KMS 托管密钥实现。传输使用 TLS 1.3：外部负载均衡器只开放 TLS 1.3 策略，桶策略拒绝非 TLS 请求，RDS 参数组强制加密连接。

密钥按数据类别分开，不共用一把通用密钥。主密钥创建在 `us-east-1` 并设为多区域密钥，灾备区域放副本密钥，这样跨区域复制的对象和快照可以在灾备区域直接解密。

| 密钥 | 保护的数据 | 轮换 | 谁能使用 |
| --- | --- | --- | --- |
| `apex-data` | 内部文档、分析数据集 | 每年自动轮换 | 对应应用角色、复制角色 |
| `apex-pci` | 支付卡相关对象和交易库 | 每年自动轮换 | 支付应用角色、数据库管理员的限时角色 |
| `apex-audit` | CloudTrail、Config、访问日志 | 每年自动轮换 | 日志投递服务、安全审计员只读 |

密钥策略只允许本账户管理员做密钥治理，不允许业务角色执行 `kms:ScheduleKeyDeletion` 或 `kms:DisableKey`。禁用和删除由安全审批流程单独授权。

### 2.3 合规自动化

Apex 同时碰到三类要求：持卡人数据对应 PCI DSS，客户个人数据对应 GDPR，健康支付相关记录对应 HIPAA 安全规则。合规不靠定期人工抽查，而靠 AWS Config 对资源持续评估。规则失败时进入 Security Hub，由安全审计员处理。

| 控制 | Config 规则 | 对应的合规关注点 |
| --- | --- | --- |
| 对象存储必须加密 | `S3_BUCKET_SERVER_SIDE_ENCRYPTION_ENABLED` | PCI DSS 要求 3；HIPAA 164.312(a)(2)(iv)；GDPR 第 32 条 |
| 桶不得公共读 | `S3_BUCKET_PUBLIC_READ_PROHIBITED` | PCI DSS 要求 7；GDPR 第 32 条 |
| 卷和数据库存储加密 | `ENCRYPTED_VOLUMES`、`RDS_STORAGE_ENCRYPTED` | PCI DSS 要求 3；HIPAA 164.312(a)(2)(iv) |
| 组织级操作日志开启 | `CLOUD_TRAIL_ENABLED`、`MULTI_REGION_CLOUD_TRAIL_ENABLED` | PCI DSS 要求 10；HIPAA 164.312(b) |
| 日志桶保留并阻止删除 | 自定义规则检查 Object Lock | PCI DSS 要求 10；GDPR 第 5 条第 1 款第 (e) 项的保存期限 |
| 安全组不得对全世界开放管理端口 | `VPC_SG_OPEN_ONLY_TO_AUTHORIZED_PORTS` | PCI DSS 要求 1 的网络分段 |
| 数据保留到期删除 | S3 生命周期，由 Config 检查策略是否存在 | GDPR 第 5 条第 1 款第 (e) 项、第 17 条 |

日志保留和对象生命周期是“保存够期”和“到期能删”两件事。审计日志在保留期内由 Object Lock 禁止删除。交易文档按 7 年生命周期到期删除，不放进合规模式的对象锁，否则锁定期会挡住到期删除。

### 2.4 威胁检测与响应

检测链是 GuardDuty、Security Hub 和 EventBridge。GuardDuty 覆盖 CloudTrail 管理事件、S3 数据事件、EKS 审计日志和 EBS 恶意软件扫描。发现项汇入 Security Hub，严重度大于或等于 7 的发现项触发 Lambda。

Lambda 只做隔离，不做取证以外的变更：把涉事实例的安全组换成只允许安全运维网段的隔离组，向安全通知主题发消息，并在 Security Hub 里把工作流状态改为 `NOTIFIED`。它不删除数据，不关闭密钥，不修改备份保管库。密钥禁用和保管库操作仍由安全审计员按审批执行。

误报由 Security Hub 的工作流抑制。同一资源在抑制窗口内不重复隔离。

### 2.5 框架到实施的边界

第二节到此为止。角色、密钥、Config 规则和告警链的具体 Terraform 在阶段三。阶段三不重新选择服务，只把本节的控制落到资源上。

## 3. 第四部分 · 实施计划

四个阶段共用下面这组变量。后面的片段默认这些名字已经存在。

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.40.0"
    }
  }
}

variable "primary_region" {
  type    = string
  default = "us-east-1"
}

variable "dr_region" {
  type    = string
  default = "us-west-2"
}

variable "prod_account_id" { type = string }
variable "dr_account_id" { type = string }
variable "log_account_id" { type = string }
variable "backup_account_id" { type = string }

variable "onprem_cidr" {
  type    = string
  default = "192.168.0.0/16"
}

variable "dx_connection_id" {
  type        = string
  description = "已开通的 Direct Connect 连接 ID"
}

variable "onprem_bgp_asn" { type = number }
variable "onprem_vpn_ip" { type = string }
variable "dx_vlan" { type = number }
variable "dx_customer_address" { type = string }
variable "dx_amazon_address" { type = string }
variable "acm_certificate_arn" { type = string }
variable "onprem_nfs_host" { type = string }
variable "datasync_agent_arn" { type = string }
variable "security_ops_cidr" { type = string }
variable "security_alert_topic_arn" { type = string }

variable "onprem_mysql_host" { type = string }
variable "onprem_mysql_user" { type = string }
variable "onprem_mysql_password" {
  type      = string
  sensitive = true
}
variable "rds_admin_user" { type = string }
variable "rds_admin_password" {
  type      = string
  sensitive = true
}

provider "aws" {
  region = var.primary_region
}

provider "aws" {
  alias  = "dr"
  region = var.dr_region
}

locals {
  tags = {
    Project     = "apex"
    Environment = "prod"
    Backup      = "daily"
  }
  prod_azs      = ["us-east-1a", "us-east-1b", "us-east-1c"]
  public_cidrs  = ["10.20.0.0/24", "10.20.1.0/24", "10.20.2.0/24"]
  app_cidrs     = ["10.20.16.0/22", "10.20.20.0/22", "10.20.24.0/22"]
  data_cidrs    = ["10.20.32.0/24", "10.20.33.0/24", "10.20.34.0/24"]
  data_bucket   = "apex-prod-data-${var.prod_account_id}"
  dr_bucket     = "apex-dr-data-${var.dr_account_id}"
  audit_bucket  = "apex-audit-logs-${var.log_account_id}"
}
```

### 3.1 阶段一 · 网络与基础设施

**目标。** 主区域和灾备区域的网络成型，本地数据中心有一条专线和一条 VPN 备份，应用入口有负载均衡和可切换的 DNS。数据子网没有通往互联网的默认路由。

**入口。** 五个账户已加入组织。Direct Connect 连接已经由运营商交付，连接 ID 已知。本地网段和 BGP ASN 已确认。

| 编号 | 任务 | 完成时的状态 |
| --- | --- | --- |
| 1.1 | 生产 VPC、三层子网、公网入口和数据子网路由 | 数据路由表只有本地路由、本地网段的 Transit Gateway 路由和 S3 网关端点 |
| 1.2 | 检查 VPC 与 Network Firewall | 跨 VPC 流量的防火墙策略已关联 |
| 1.3 | 两台 Transit Gateway 及跨区域对等 | 生产、检查、灾备三个 VPC 都挂到本区域的网关 |
| 1.4 | Direct Connect Gateway 与传输虚拟接口 | 本地前缀可以经专线到达三个 VPC 网段 |
| 1.5 | 站点到站点 VPN | 专线撤回后，本地前缀仍经 VPN 到达生产 Transit Gateway |
| 1.6 | S3、KMS 等端点 | 数据子网访问 S3 和 KMS 不经过 NAT |
| 1.7 | 应用负载均衡与 Route 53 故障转移 | `app.apex.example.com` 有 PRIMARY 和 SECONDARY 两条别名记录 |

**出口。** 数据子网路由表不存在 `0.0.0.0/0` 指向互联网网关或 NAT。专线和 VPN 的 BGP 会话都为已建立。两条故障转移记录都指向对应区域的负载均衡器，并开启目标健康检查。

生产 VPC 和三层路由：

```hcl
resource "aws_vpc" "prod" {
  cidr_block           = "10.20.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                 = merge(local.tags, { Name = "apex-prod" })
}

resource "aws_internet_gateway" "prod" {
  vpc_id = aws_vpc.prod.id
  tags   = merge(local.tags, { Name = "apex-prod" })
}

resource "aws_subnet" "public" {
  count                   = 3
  vpc_id                  = aws_vpc.prod.id
  cidr_block              = local.public_cidrs[count.index]
  availability_zone       = local.prod_azs[count.index]
  map_public_ip_on_launch = false
  tags                    = merge(local.tags, { Name = "apex-prod-public-${count.index}", Tier = "public" })
}

resource "aws_subnet" "app" {
  count             = 3
  vpc_id            = aws_vpc.prod.id
  cidr_block        = local.app_cidrs[count.index]
  availability_zone = local.prod_azs[count.index]
  tags              = merge(local.tags, { Name = "apex-prod-app-${count.index}", Tier = "app" })
}

resource "aws_subnet" "data" {
  count             = 3
  vpc_id            = aws_vpc.prod.id
  cidr_block        = local.data_cidrs[count.index]
  availability_zone = local.prod_azs[count.index]
  tags              = merge(local.tags, { Name = "apex-prod-data-${count.index}", Tier = "data" })
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.prod.id
  tags   = merge(local.tags, { Name = "apex-prod-public" })
}

resource "aws_route" "public_default" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.prod.id
}

resource "aws_route_table" "data" {
  vpc_id = aws_vpc.prod.id
  tags   = merge(local.tags, { Name = "apex-prod-data" })
}

# 数据子网只去本地数据中心和 Transit Gateway，不设默认路由。
resource "aws_route" "data_to_onprem" {
  route_table_id         = aws_route_table.data.id
  destination_cidr_block = var.onprem_cidr
  transit_gateway_id     = aws_ec2_transit_gateway.prod.id
}

resource "aws_route_table_association" "data" {
  count          = 3
  subnet_id      = aws_subnet.data[count.index].id
  route_table_id = aws_route_table.data.id
}

resource "aws_route_table_association" "public" {
  count          = 3
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table" "app" {
  vpc_id = aws_vpc.prod.id
  tags   = merge(local.tags, { Name = "apex-prod-app" })
}

# 应用子网的默认路由进 Transit Gateway，由检查 VPC 做检查。这里没有互联网网关。
resource "aws_route" "app_default" {
  route_table_id         = aws_route_table.app.id
  destination_cidr_block = "0.0.0.0/0"
  transit_gateway_id     = aws_ec2_transit_gateway.prod.id
}

resource "aws_route_table_association" "app" {
  count          = 3
  subnet_id      = aws_subnet.app[count.index].id
  route_table_id = aws_route_table.app.id
}

resource "aws_security_group" "app" {
  name        = "apex-prod-app"
  description = "Application pods"
  vpc_id      = aws_vpc.prod.id
  tags        = merge(local.tags, { Name = "apex-prod-app", Tier = "app" })
}

resource "aws_security_group" "endpoints" {
  name        = "apex-prod-endpoints"
  description = "Interface endpoints from application and data subnets"
  vpc_id      = aws_vpc.prod.id

  ingress {
    description = "TLS from private subnets"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.20.16.0/20", "10.20.32.0/22"]
  }

  tags = merge(local.tags, { Name = "apex-prod-endpoints" })
}

resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.prod.id
  service_name      = "com.amazonaws.us-east-1.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = [aws_route_table.data.id, aws_route_table.app.id]
  tags              = merge(local.tags, { Name = "apex-prod-s3" })
}

resource "aws_vpc_endpoint" "kms" {
  vpc_id              = aws_vpc.prod.id
  service_name        = "com.amazonaws.us-east-1.kms"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.data[*].id
  private_dns_enabled = true
  security_group_ids  = [aws_security_group.endpoints.id]
  tags                = merge(local.tags, { Name = "apex-prod-kms" })
}
```

应用子网的默认路由下一跳是生产 Transit Gateway，出站和跨 VPC 流量进入检查 VPC。数据子网没有默认路由。端点安全组只接受应用网段 `10.20.16.0/20` 和数据网段 `10.20.32.0/22` 的 443。

专线、网关对等和 VPN 备份：

```hcl
resource "aws_ec2_transit_gateway" "prod" {
  description                     = "apex primary"
  amazon_side_asn                 = 64512
  default_route_table_association = "enable"
  default_route_table_propagation = "enable"
  dns_support                     = "enable"
  vpn_ecmp_support                = "enable"
  tags                            = merge(local.tags, { Name = "apex-prod" })
}

resource "aws_ec2_transit_gateway" "dr" {
  provider                        = aws.dr
  description                     = "apex dr"
  amazon_side_asn                 = 64513
  default_route_table_association = "enable"
  default_route_table_propagation = "enable"
  tags                            = merge(local.tags, { Name = "apex-dr", Environment = "dr" })
}

resource "aws_ec2_transit_gateway_vpc_attachment" "prod" {
  subnet_ids         = aws_subnet.app[*].id
  transit_gateway_id = aws_ec2_transit_gateway.prod.id
  vpc_id             = aws_vpc.prod.id
  tags               = merge(local.tags, { Name = "apex-prod" })
}

resource "aws_ec2_transit_gateway_peering_attachment" "prod_to_dr" {
  peer_account_id         = var.dr_account_id
  peer_region             = var.dr_region
  peer_transit_gateway_id = aws_ec2_transit_gateway.dr.id
  transit_gateway_id      = aws_ec2_transit_gateway.prod.id
  tags                    = merge(local.tags, { Name = "apex-prod-to-dr" })
}

resource "aws_dx_gateway" "apex" {
  name            = "apex-dxgw"
  amazon_side_asn = 64514
}

resource "aws_dx_gateway_association" "prod" {
  dx_gateway_id         = aws_dx_gateway.apex.id
  associated_gateway_id = aws_ec2_transit_gateway.prod.id
  allowed_prefixes      = ["10.20.0.0/16", "10.30.0.0/16"]
}

resource "aws_dx_gateway_association" "dr" {
  dx_gateway_id         = aws_dx_gateway.apex.id
  associated_gateway_id = aws_ec2_transit_gateway.dr.id
  allowed_prefixes      = ["10.40.0.0/16"]
}

resource "aws_dx_transit_virtual_interface" "primary" {
  connection_id    = var.dx_connection_id
  dx_gateway_id    = aws_dx_gateway.apex.id
  name             = "apex-transit-vif"
  vlan             = var.dx_vlan
  address_family   = "ipv4"
  bgp_asn          = var.onprem_bgp_asn
  customer_address = var.dx_customer_address
  amazon_address   = var.dx_amazon_address
  mtu              = 1500
}

resource "aws_customer_gateway" "onprem" {
  bgp_asn    = var.onprem_bgp_asn
  ip_address = var.onprem_vpn_ip
  type       = "ipsec.1"
  tags       = merge(local.tags, { Name = "apex-onprem" })
}

resource "aws_vpn_connection" "backup" {
  customer_gateway_id                     = aws_customer_gateway.onprem.id
  transit_gateway_id                      = aws_ec2_transit_gateway.prod.id
  type                                    = "ipsec.1"
  static_routes_only                      = false
  tunnel1_phase1_encryption_algorithms    = ["AES256"]
  tunnel1_phase1_integrity_algorithms     = ["SHA2-256"]
  tunnel1_ike_versions                    = ["ikev2"]
  tags                                    = merge(local.tags, { Name = "apex-vpn-backup" })
}
```

`var.dx_vlan`、`var.dx_customer_address` 和 `var.dx_amazon_address` 来自专线交付单。第二台 Direct Connect 以同一组资源再声明一次，VLAN 和互联地址不同，形成双链路。检查 VPC 使用单独的 `/16`，其 Transit Gateway 挂载把设备模式设为 `enable`，让同一条流的来回都经过 Network Firewall。

入口流量和故障转移记录：

```hcl
resource "aws_security_group" "alb" {
  name        = "apex-prod-alb"
  description = "Client TLS to the application load balancer"
  vpc_id      = aws_vpc.prod.id

  ingress {
    description = "TLS from clients"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    description = "To application subnets"
    from_port   = 8080
    to_port     = 8080
    protocol    = "tcp"
    cidr_blocks = ["10.20.16.0/20"]
  }

  tags = merge(local.tags, { Name = "apex-prod-alb" })
}

resource "aws_lb" "prod" {
  name               = "apex-prod"
  load_balancer_type = "application"
  internal           = false
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id
  tags               = local.tags
}

resource "aws_lb_target_group" "app" {
  name        = "apex-prod-app"
  port        = 8080
  protocol    = "HTTP"
  target_type = "ip"
  vpc_id      = aws_vpc.prod.id
  health_check {
    path                = "/healthz"
    healthy_threshold   = 2
    unhealthy_threshold = 2
    interval            = 15
  }
}

resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.prod.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-3-2021-06"
  certificate_arn   = var.acm_certificate_arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}

resource "aws_route53_health_check" "prod" {
  fqdn              = aws_lb.prod.dns_name
  port              = 443
  type              = "HTTPS"
  resource_path     = "/healthz"
  failure_threshold = 3
  request_interval  = 10
  tags              = merge(local.tags, { Name = "apex-prod" })
}

resource "aws_route53_record" "primary" {
  zone_id        = aws_route53_zone.public.zone_id
  name           = "app.apex.example.com"
  type           = "A"
  set_identifier = "us-east-1"

  failover_routing_policy { type = "PRIMARY" }

  alias {
    name                   = aws_lb.prod.dns_name
    zone_id                = aws_lb.prod.zone_id
    evaluate_target_health = true
  }

  health_check_id = aws_route53_health_check.prod.id
}

resource "aws_vpc_security_group_ingress_rule" "app_from_alb" {
  security_group_id            = aws_security_group.app.id
  referenced_security_group_id = aws_security_group.alb.id
  ip_protocol                  = "tcp"
  from_port                    = 8080
  to_port                      = 8080
  description                  = "Application port from the load balancer"
}

resource "aws_route53_record" "secondary" {
  zone_id        = aws_route53_zone.public.zone_id
  name           = "app.apex.example.com"
  type           = "A"
  set_identifier = "us-west-2"

  failover_routing_policy { type = "SECONDARY" }

  alias {
    name                   = aws_lb.dr.dns_name
    zone_id                = aws_lb.dr.zone_id
    evaluate_target_health = true
  }
}
```

灾备区域用同一套 VPC 模块，网段换成 `10.40.0.0/16`，提供者换成 `aws.dr`，负载均衡器资源名为 `aws_lb.dr`。公有托管区 `apex.example.com` 放在网络账户。应用负载均衡器只终结 TLS，业务 Pod 留在应用子网。

### 3.2 阶段二 · 数据迁移

**目标。** 本地非结构化数据进入 S3，本地 MySQL 进入 RDS，两边都先做完整性核对，再打开持续复制和自动备份。试点数据集没有核对通过之前，生产读写仍留在本地。

**入口。** 阶段一出口已满足。迁移用的 DataSync 代理已经部署在本地，并能通过专线访问迁移用的 VPC 端点。源端已按前缀完成数据分类。

| 编号 | 任务 | 完成时的状态 |
| --- | --- | --- |
| 2.1 | 生产桶与灾备桶：版本控制、默认加密、阻止公共访问 | 两个桶都拒绝未加密上传的后续策略基础已经具备 |
| 2.2 | 生命周期 | 交易文档按 30 天、90 天、365 天换存储类，7 年后删除。非当前版本 90 天删除 |
| 2.3 | 跨区域复制和 15 分钟复制时间控制 | 删除标记不复制。复制延迟指标可在 CloudWatch 查看 |
| 2.4 | DataSync 试点 | 任务校验模式为只校验已传输文件，执行结果里失败文件数为 0 |
| 2.5 | 校验和抽查 | 源端 SHA-256 清单与 S3 对象校验和一致 |
| 2.6 | DMS 全量加载加持续复制 | 交易库只读副本延迟进入秒级后，才允许计划停写窗口 |
| 2.7 | 备份计划和保管库锁定 | 带 `Backup=daily` 的资源被选中。保管库有 7 天可调整的锁定宽限期 |

**出口。** 试点前缀的 DataSync 执行状态为 `SUCCESS`，校验状态为成功，抽样对象的校验和一致。复制时间控制规则为 `Enabled`。备份计划的选择条件能选中试点库和试点卷。

密钥在本阶段就要用。`apex-data`、`apex-pci`、`apex-audit` 以及 `apex-data` 的灾备副本按阶段三的定义先创建，桶和库再引用它们。生命周期里的 `audit/` 前缀是应用自己的访问记录。CloudTrail 不进这个桶，它写入日志账户里启用了 Object Lock 的审计桶。

对象桶、生命周期和复制：

```hcl
resource "aws_s3_bucket" "data" {
  bucket = local.data_bucket
  tags = merge(local.tags, {
    DataClassification = "confidential"
    Compliance         = "pci-gdpr"
  })
}

resource "aws_s3_bucket_versioning" "data" {
  bucket = aws_s3_bucket.data.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
  bucket = aws_s3_bucket.data.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.data.arn
    }
    bucket_key_enabled = true
  }
}

resource "aws_s3_bucket_public_access_block" "data" {
  bucket                  = aws_s3_bucket.data.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_lifecycle_configuration" "data" {
  bucket = aws_s3_bucket.data.id

  rule {
    id     = "financial-documents"
    status = "Enabled"
    filter { prefix = "documents/" }

    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }
    transition {
      days          = 90
      storage_class = "GLACIER_IR"
    }
    transition {
      days          = 365
      storage_class = "DEEP_ARCHIVE"
    }
    expiration { days = 2555 }

    noncurrent_version_expiration { noncurrent_days = 90 }
  }

  rule {
    id     = "audit-objects"
    status = "Enabled"
    filter { prefix = "audit/" }

    transition {
      days          = 90
      storage_class = "GLACIER_IR"
    }
    transition {
      days          = 365
      storage_class = "DEEP_ARCHIVE"
    }
  }
}

resource "aws_s3_bucket" "replica" {
  provider = aws.dr
  bucket   = local.dr_bucket
  tags     = merge(local.tags, { Environment = "dr" })
}

resource "aws_s3_bucket_versioning" "replica" {
  provider = aws.dr
  bucket   = aws_s3_bucket.replica.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_iam_role" "replication" {
  name = "apex-s3-replication"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "s3.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy" "replication" {
  name = "apex-s3-replication"
  role = aws_iam_role.replication.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["s3:GetReplicationConfiguration", "s3:ListBucket"]
        Resource = aws_s3_bucket.data.arn
      },
      {
        Effect   = "Allow"
        Action   = ["s3:GetObjectVersionForReplication", "s3:GetObjectVersionAcl", "s3:GetObjectVersionTagging"]
        Resource = "${aws_s3_bucket.data.arn}/*"
      },
      {
        Effect   = "Allow"
        Action   = ["s3:ReplicateObject", "s3:ReplicateTags"]
        Resource = "${aws_s3_bucket.replica.arn}/*"
      },
      {
        Effect   = "Allow"
        Action   = ["kms:Decrypt", "kms:GenerateDataKey"]
        Resource = [aws_kms_key.data.arn, aws_kms_replica_key.data.arn]
      }
    ]
  })
}

resource "aws_s3_bucket_replication_configuration" "data" {
  bucket = aws_s3_bucket.data.id
  role   = aws_iam_role.replication.arn
  depends_on = [
    aws_s3_bucket_versioning.data,
    aws_s3_bucket_versioning.replica,
  ]

  rule {
    id       = "financial-objects"
    status   = "Enabled"
    priority = 1
    filter { prefix = "" }

    delete_marker_replication { status = "Disabled" }

    source_selection_criteria {
      sse_kms_encrypted_objects { status = "Enabled" }
    }

    destination {
      bucket        = aws_s3_bucket.replica.arn
      storage_class = "STANDARD"

      encryption_configuration {
        replica_kms_key_id = aws_kms_replica_key.data.arn
      }

      replication_time {
        status = "Enabled"
        time { minutes = 15 }
      }

      metrics {
        status = "Enabled"
        event_threshold { minutes = 15 }
      }
    }
  }
}
```

DataSync 只先跑试点前缀。`verify_mode = "ONLY_FILES_TRANSFERRED"` 让每个已传输文件都做校验。代理通过专线注册，任务不经过公网。

```hcl
resource "aws_datasync_location_nfs" "onprem" {
  server_hostname = var.onprem_nfs_host
  subdirectory    = "/data/apex"

  on_prem_config {
    agent_arns = [var.datasync_agent_arn]
  }
}

resource "aws_datasync_location_s3" "landing" {
  s3_bucket_arn = aws_s3_bucket.data.arn
  subdirectory  = "/documents/pilot/"

  s3_config {
    bucket_access_role_arn = aws_iam_role.datasync.arn
  }
}

resource "aws_datasync_task" "pilot" {
  name                     = "apex-documents-pilot"
  source_location_arn      = aws_datasync_location_nfs.onprem.arn
  destination_location_arn = aws_datasync_location_s3.landing.arn

  options {
    verify_mode = "ONLY_FILES_TRANSFERRED"
    transfer_mode = "CHANGED"
    overwrite_mode = "ALWAYS"
    log_level      = "TRANSFER"
    posix_permissions = "NONE"
    uid               = "NONE"
    gid               = "NONE"
  }

  excludes {
    filter_type = "SIMPLE_PATTERN"
    value       = "*.tmp"
  }
}
```

试点执行后的核对命令。第一步看 DataSync 自己的校验结果，第二步用源端事先生成的 SHA-256 清单抽查 S3。清单在切走之前于本地只读生成，不在迁移窗口里重新计算已经变化的文件。

```bash
EXEC=$(aws datasync start-task-execution \
  --task-arn "$TASK_ARN" \
  --query TaskExecutionArn \
  --output text)

aws datasync describe-task-execution \
  --task-execution-arn "$EXEC" \
  --query '{Status:Status,Result:Result,Transferred:FilesTransferred}'

# pilot-sha256.txt 是切走前生成的抽样清单，每行 "<sha256>  <relative-path>"。
# 比较重新下载后的摘要。S3 返回的 ChecksumSHA256 是 Base64，而且 DataSync 不一定写入该字段。
while read -r sum path; do
  remote=$(aws s3 cp "s3://${DATA_BUCKET}/documents/pilot/${path}" - | sha256sum | awk '{print $1}')
  [ "$remote" = "$sum" ] || echo "MISMATCH ${path}"
done < pilot-sha256.txt
```

交易库用 DMS 做全量加载和持续复制。源端是本地 MySQL，目标是主区域的 RDS。口令变量标记为敏感，值从 Secrets Manager 取出后再传给 Terraform。

```hcl
resource "aws_dms_endpoint" "source" {
  endpoint_id   = "apex-onprem-mysql"
  endpoint_type = "source"
  engine_name   = "mysql"
  server_name   = var.onprem_mysql_host
  port          = 3306
  username      = var.onprem_mysql_user
  password      = var.onprem_mysql_password
  ssl_mode      = "verify-full"
}

resource "aws_dms_endpoint" "target" {
  endpoint_id   = "apex-rds-mysql"
  endpoint_type = "target"
  engine_name   = "mysql"
  server_name   = aws_db_instance.trade.address
  port          = 3306
  username      = var.rds_admin_user
  password      = var.rds_admin_password
  ssl_mode      = "verify-full"
}

resource "aws_dms_replication_task" "trade" {
  replication_task_id      = "apex-mysql-to-rds"
  migration_type           = "full-load-and-cdc"
  replication_instance_arn = aws_dms_replication_instance.main.replication_instance_arn
  source_endpoint_arn      = aws_dms_endpoint.source.endpoint_arn
  target_endpoint_arn      = aws_dms_endpoint.target.endpoint_arn
  table_mappings = jsonencode({
    rules = [{
      rule-type = "selection"
      rule-id   = "1"
      rule-name = "trade-schema"
      object-locator = {
        schema-name = "trade"
        table-name  = "%"
      }
      rule-action = "include"
    }]
  })
}
```

RDS 实例本身在数据子网，Multi-AZ，存储类型 `io2`，存储加密使用 `apex-pci` 密钥，备份保留期至少 35 天，以便和下面的连续备份对齐。跨区域只读副本在灾备区域创建，供阶段四提升。

备份按标签纳管。保管库锁定先给 7 天宽限期，宽限期内做一次恢复试验，再让锁定生效。最小保留 35 天，覆盖误删后的时间点恢复。

```hcl
resource "aws_backup_vault" "prod" {
  name        = "apex-prod"
  kms_key_arn = aws_kms_key.data.arn
  tags        = local.tags
}

resource "aws_backup_vault" "dr" {
  provider    = aws.dr
  name        = "apex-dr"
  kms_key_arn = aws_kms_replica_key.data.arn
  tags        = merge(local.tags, { Environment = "dr" })
}

resource "aws_backup_vault_lock_configuration" "prod" {
  backup_vault_name   = aws_backup_vault.prod.name
  changeable_for_days = 7
  min_retention_days  = 35
  max_retention_days  = 2555
}

resource "aws_backup_plan" "daily" {
  name = "apex-daily"

  rule {
    rule_name         = "daily-with-cross-region-copy"
    target_vault_name = aws_backup_vault.prod.name
    schedule          = "cron(0 8 * * ? *)"

    lifecycle { delete_after = 35 }

    copy_action {
      destination_vault_arn = aws_backup_vault.dr.arn
      lifecycle { delete_after = 90 }
    }
  }
}

resource "aws_backup_selection" "tagged" {
  name         = "apex-tagged-daily"
  iam_role_arn = aws_iam_role.backup.arn
  plan_id      = aws_backup_plan.daily.id

  selection_tag {
    type  = "STRINGEQUALS"
    key   = "Backup"
    value = "daily"
  }
}

resource "aws_iam_role" "backup" {
  name = "apex-backup"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "backup.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "backup" {
  role       = aws_iam_role.backup.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForBackup"
}
```

连续备份在 RDS 和 S3 上另加一条 `enable_continuous_backup = true` 的规则，恢复点窗口 35 天。每月长期副本写入备份账户的保管库，那只保管库使用合规模式锁定，生产账户管理员不能提前删除。

### 3.3 阶段三 · 安全集成

**目标。** 把第二部分的身份、加密和网络边界，以及第三部分的合规检查和告警链，落到可以评估的资源上。此阶段结束时，未加密、公共访问和缺少日志的配置会被 Config 标出，高严重度发现项会隔离涉事实例。

**入口。** 阶段二的试点桶、试点库和备份计划已经存在。日志账户里的审计桶已启用 Object Lock，保留期覆盖审计策略。

| 编号 | 任务 | 完成时的状态 |
| --- | --- | --- |
| 3.1 | 三把多区域密钥及灾备副本 | 自动轮换开启。复制角色只拥有解密和生成数据密钥的权限 |
| 3.2 | 支付应用角色 | 只能对 `apps/payments/*` 做 GetObject 和 PutObject，并且必须使用 `apex-pci` |
| 3.3 | 桶策略 | 拒绝非 TLS、拒绝不经 S3 端点的访问、拒绝未使用指定密钥的上传 |
| 3.4 | 数据层安全组 | 3306 只接受应用安全组。不写 `0.0.0.0/0` |
| 3.5 | 组织级 CloudTrail | 多区域、日志文件验证、写入审计桶并用 `apex-audit` 加密 |
| 3.6 | Config 托管规则 | 加密、公共访问、日志、安全组四类规则为启用 |
| 3.7 | GuardDuty 与隔离函数 | 严重度大于或等于 7 的实例发现项会替换安全组并通知 |

**出口。** 账户级阻止公共访问为开启。对生产桶的 HTTP 请求返回拒绝。CloudTrail 最新日志在审计桶中可见，且摘要验证通过。上述 Config 规则的状态为 `ACTIVE`。用一条测试发现项可以把测试实例移入隔离安全组，且不影响备份保管库。

密钥：

```hcl
resource "aws_kms_key" "data" {
  description             = "Apex general data"
  enable_key_rotation     = true
  deletion_window_in_days = 30
  multi_region            = true
  tags                    = merge(local.tags, { Name = "apex-data" })
}

resource "aws_kms_key" "pci" {
  description             = "Apex cardholder and trade data"
  enable_key_rotation     = true
  deletion_window_in_days = 30
  multi_region            = true
  tags                    = merge(local.tags, { Name = "apex-pci", Compliance = "pci" })
}

resource "aws_kms_key" "audit" {
  description             = "Apex audit logs"
  enable_key_rotation     = true
  deletion_window_in_days = 30
  multi_region            = true
  tags                    = merge(local.tags, { Name = "apex-audit" })
}

resource "aws_kms_replica_key" "data" {
  provider        = aws.dr
  description     = "Apex general data replica"
  primary_key_arn = aws_kms_key.data.arn
}

resource "aws_kms_replica_key" "pci" {
  provider        = aws.dr
  description     = "Apex PCI replica"
  primary_key_arn = aws_kms_key.pci.arn
}

resource "aws_kms_alias" "pci" {
  name          = "alias/apex-pci"
  target_key_id = aws_kms_key.pci.key_id
}
```

支付应用角色。人员权限集不在这份片段里授予 `s3:*`。分析师那条拒绝规则放在权限集中，资源形态与第二节的示意相同。

```hcl
resource "aws_iam_role" "payments" {
  name = "apex-app-payments"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "pods.eks.amazonaws.com" }
      Action    = ["sts:AssumeRole", "sts:TagSession"]
    }]
  })
}

resource "aws_iam_role_policy" "payments" {
  name = "apex-app-payments"
  role = aws_iam_role.payments.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid      = "ListOwnPrefix"
        Effect   = "Allow"
        Action   = ["s3:ListBucket"]
        Resource = aws_s3_bucket.data.arn
        Condition = {
          StringLike = { "s3:prefix" = ["apps/payments/*"] }
        }
      },
      {
        Sid      = "ObjectReadWrite"
        Effect   = "Allow"
        Action   = ["s3:GetObject", "s3:PutObject"]
        Resource = "${aws_s3_bucket.data.arn}/apps/payments/*"
      },
      {
        Sid      = "UsePciKey"
        Effect   = "Allow"
        Action   = ["kms:Decrypt", "kms:GenerateDataKey"]
        Resource = aws_kms_key.pci.arn
      }
    ]
  })
}
```

桶策略把 TLS、端点和密钥三件事写成拒绝。端点 ID 来自阶段一的网关端点。

```hcl
resource "aws_s3_bucket_policy" "data" {
  bucket = aws_s3_bucket.data.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "DenyInsecureTransport"
        Effect    = "Deny"
        Principal = "*"
        Action    = "s3:*"
        Resource  = [aws_s3_bucket.data.arn, "${aws_s3_bucket.data.arn}/*"]
        Condition = { Bool = { "aws:SecureTransport" = "false" } }
      },
      {
        Sid       = "DenyOutsideVpcEndpoint"
        Effect    = "Deny"
        Principal = "*"
        Action    = "s3:*"
        Resource  = [aws_s3_bucket.data.arn, "${aws_s3_bucket.data.arn}/*"]
        Condition = {
          StringNotEquals = {
            "aws:sourceVpce"   = aws_vpc_endpoint.s3.id
            "aws:PrincipalArn" = [
              aws_iam_role.replication.arn,
              aws_iam_role.backup.arn,
            ]
          }
        }
      },
      {
        Sid       = "DenyWrongEncryption"
        Effect    = "Deny"
        Principal = "*"
        Action    = "s3:PutObject"
        Resource  = "${aws_s3_bucket.data.arn}/*"
        Condition = {
          StringNotEquals = { "s3:x-amz-server-side-encryption" = "aws:kms" }
        }
      },
      {
        Sid       = "DenyUnapprovedKmsKey"
        Effect    = "Deny"
        Principal = "*"
        Action    = "s3:PutObject"
        Resource  = "${aws_s3_bucket.data.arn}/*"
        Condition = {
          StringNotEquals = {
            "s3:x-amz-server-side-encryption-aws-kms-key-id" = [
              aws_kms_key.data.arn,
              aws_kms_key.pci.arn,
            ]
          }
        }
      }
    ]
  })
}

resource "aws_security_group" "db" {
  name        = "apex-prod-db"
  description = "MySQL from the application security group only"
  vpc_id      = aws_vpc.prod.id

  ingress {
    description     = "MySQL from application pods"
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]
  }

  tags = merge(local.tags, { Name = "apex-prod-db", Tier = "data" })
}

resource "aws_security_group" "isolation" {
  name        = "apex-isolation"
  description = "Quarantine. Security operations subnet only"
  vpc_id      = aws_vpc.prod.id

  ingress {
    description = "SSM from the security operations prefix"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = [var.security_ops_cidr]
  }

  egress {
    description = "SSM interface endpoints inside the production VPC"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.20.0.0/16"]
  }

  tags = merge(local.tags, { Name = "apex-isolation" })
}
```

端点拒绝同时放过复制角色和备份角色，否则跨区域复制和 AWS Backup 读不到生产桶。其余主体必须来自阶段一的 S3 网关端点。DataSync 因此先写入迁移窗口专用桶，核对后再复制进生产桶。没有携带加密请求头的上传仍由桶的默认加密补上 `apex-data`。显式指定 SSE-S3，或指定这两把密钥以外的 KMS 密钥，会被拒绝。审计桶不套用这条端点拒绝，否则 CloudTrail 无法投递。

组织级跟踪和配置记录器创建在管理账户，日志落到日志账户的审计桶。审计桶在创建时就打开 Object Lock。

```hcl
resource "aws_cloudtrail" "org" {
  name                          = "apex-org"
  s3_bucket_name                = local.audit_bucket
  is_organization_trail         = true
  is_multi_region_trail         = true
  enable_log_file_validation    = true
  include_global_service_events = true
  kms_key_id                    = aws_kms_key.audit.arn
  enable_logging                = true

  event_selector {
    read_write_type           = "All"
    include_management_events = true
  }
}

resource "aws_config_configuration_recorder" "prod" {
  name     = "apex-prod"
  role_arn = aws_iam_role.config.arn

  recording_group {
    all_supported                 = true
    include_global_resource_types = true
  }
}

resource "aws_config_delivery_channel" "prod" {
  name           = "apex-prod"
  s3_bucket_name = local.audit_bucket
  depends_on     = [aws_config_configuration_recorder.prod]
}

resource "aws_config_configuration_recorder_status" "prod" {
  name       = aws_config_configuration_recorder.prod.name
  is_enabled = true
  depends_on = [aws_config_delivery_channel.prod]
}

locals {
  config_rules = {
    s3-encryption = "S3_BUCKET_SERVER_SIDE_ENCRYPTION_ENABLED"
    s3-public     = "S3_BUCKET_PUBLIC_READ_PROHIBITED"
    ebs-encryption = "ENCRYPTED_VOLUMES"
    rds-encryption = "RDS_STORAGE_ENCRYPTED"
    cloudtrail    = "MULTI_REGION_CLOUD_TRAIL_ENABLED"
    security-group = "VPC_SG_OPEN_ONLY_TO_AUTHORIZED_PORTS"
  }
}

resource "aws_config_config_rule" "managed" {
  for_each = local.config_rules
  name     = "apex-${each.key}"

  source {
    owner             = "AWS"
    source_identifier = each.value
  }

  depends_on = [aws_config_configuration_recorder_status.prod]
}
```

GuardDuty 在生产和灾备账户各启用一个检测器。隔离函数只替换实例的安全组，保留安全运维网段上的 443，便于事后连上去看，而不保留原来的业务入站规则。

```hcl
resource "aws_guardduty_detector" "prod" {
  enable = true
  tags   = local.tags
}

resource "aws_cloudwatch_event_rule" "guardduty_high" {
  name = "apex-guardduty-high"
  event_pattern = jsonencode({
    source        = ["aws.guardduty"]
    "detail-type" = ["GuardDuty Finding"]
    detail        = { severity = [{ numeric = [">=", 7] }] }
  })
}

resource "aws_cloudwatch_event_target" "isolate" {
  rule      = aws_cloudwatch_event_rule.guardduty_high.name
  target_id = "isolate"
  arn       = aws_lambda_function.isolate.arn
}

resource "aws_iam_role" "isolate" {
  name = "apex-isolate"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy" "isolate" {
  name = "apex-isolate"
  role = aws_iam_role.isolate.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid      = "QuarantineInstance"
        Effect   = "Allow"
        Action   = ["ec2:ModifyInstanceAttribute"]
        Resource = "*"
      },
      {
        Sid      = "Notify"
        Effect   = "Allow"
        Action   = ["sns:Publish"]
        Resource = var.security_alert_topic_arn
      }
    ]
  })
}

resource "aws_lambda_function" "isolate" {
  function_name    = "apex-isolate-instance"
  role             = aws_iam_role.isolate.arn
  runtime          = "python3.12"
  handler          = "isolate.handler"
  filename         = "isolate.zip"
  source_code_hash = filebase64sha256("isolate.zip")

  environment {
    variables = {
      ISOLATION_SG_ID = aws_security_group.isolation.id
      ALERT_TOPIC_ARN = var.security_alert_topic_arn
    }
  }
}

resource "aws_lambda_permission" "guardduty" {
  statement_id  = "AllowEventBridge"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.isolate.function_name
  principal     = "events.amazonaws.com"
  source_arn    = aws_cloudwatch_event_rule.guardduty_high.arn
}
```

`isolate.zip` 里只有下面这个处理函数。

```python
import os
import boto3

ec2 = boto3.client("ec2")
sns = boto3.client("sns")


def handler(event, _context):
    detail = event.get("detail", {})
    instance_id = (
        detail.get("resource", {})
        .get("instanceDetails", {})
        .get("instanceId")
    )
    if not instance_id:
        return {"action": "skipped", "reason": "finding has no instance"}

    ec2.modify_instance_attribute(
        InstanceId=instance_id,
        Groups=[os.environ["ISOLATION_SG_ID"]],
    )
    sns.publish(
        TopicArn=os.environ["ALERT_TOPIC_ARN"],
        Subject="Apex isolation",
        Message=f"isolated {instance_id} finding {detail.get('id', '')}",
    )
    return {"action": "isolated", "instance": instance_id}
```

函数的环境变量 `ISOLATION_SG_ID` 指向 `aws_security_group.isolation`。执行角色只有 `ec2:ModifyInstanceAttribute` 和向安全通知主题发布消息这两项权限。`ModifyInstanceAttribute` 不支持按实例标签收窄资源，所以函数只处理发现项里已经带有实例 ID 的事件。

### 3.4 阶段四 · 灾难恢复与测试

**目标。** 用一次可计时的演练确认区域切换能落在 RTO 和 RPO 之内，并留下数据库延迟、对象复制延迟和对象吞吐的基准方法。演练使用专用的演练副本，不提升承接生产流量的那只只读副本。

**入口。** 阶段三出口已满足。灾备区域已经有：与生产桶对应的复制桶、交易库的跨区域只读副本、一份专门用于演练的只读副本、ECR 复制过来的镜像，以及常驻最小节点数的 EKS 集群。Route 53 的 SECONDARY 记录已经指向灾备负载均衡器。

| 编号 | 任务 | 完成时的状态 |
| --- | --- | --- |
| 4.1 | 核对温备组件 | 复制延迟、副本滞后、灾备节点数都有当前值 |
| 4.2 | 部署切换运行手册 | 运行手册能提升指定副本、等待其可用、把灾备节点组扩到演练规模 |
| 4.3 | 桌面演练后的实切换计时 | 记录决定切换、副本可用、节点就绪、健康检查通过四个时刻 |
| 4.4 | DNS 演练 | 主区域健康检查失败后，解析落到 SECONDARY。生产副本不被提升 |
| 4.5 | 基准 | 只读延迟、S3 复制延迟、对象传输速率各有一次记录 |
| 4.6 | 回切条件 | 主区域健康、复制重新建立、演练副本已重建之后，才把 DNS 主记录恢复 |

**出口。** 演练记录表填完，RPO 和 RTO 两列都有观测值，并且观测值分别小于 15 分钟和 60 分钟。基准命令的输出附在同一次变更记录里。演练副本在演练后重建，生产只读副本的 `ReplicaLag` 回到个位数秒。

生产切换的顺序是：确认主区域确实不可用，提升灾备只读副本，等待实例可用，把灾备节点组从温备规模扩到承接流量的规模，确认 `/healthz` 通过。DNS 由阶段一的健康检查自动从 PRIMARY 落到 SECONDARY。健康检查没有跟上时，运行手册的最后一步才显式修改记录。演练时把 `DrDbInstanceId` 设为演练副本的标识，不设为生产副本的标识。

```hcl
resource "aws_ssm_document" "failover" {
  provider        = aws.dr
  name            = "Apex-Regional-Failover"
  document_type   = "Automation"
  document_format = "JSON"

  # 使用原文 JSON，整数参数 {{ DesiredSize }} 不加引号。jsonencode 会把它变成字符串，EKS 不接受。
  content = <<-JSON
    {
      "schemaVersion": "0.3",
      "description": "Promote a designated read replica and scale the warm EKS node group.",
      "assumeRole": "{{ AutomationAssumeRole }}",
      "parameters": {
        "AutomationAssumeRole": { "type": "String" },
        "DrDbInstanceId": { "type": "String", "description": "Drill or production replica identifier" },
        "ClusterName": { "type": "String" },
        "NodegroupName": { "type": "String" },
        "DesiredSize": { "type": "Integer", "default": 6 }
      },
      "mainSteps": [
        {
          "name": "PromoteReplica",
          "action": "aws:executeAwsApi",
          "nextStep": "WaitUntilAvailable",
          "inputs": {
            "Service": "rds",
            "Api": "PromoteReadReplica",
            "DBInstanceIdentifier": "{{ DrDbInstanceId }}"
          }
        },
        {
          "name": "WaitUntilAvailable",
          "action": "aws:waitForAwsResourceProperty",
          "nextStep": "ScaleNodegroup",
          "inputs": {
            "Service": "rds",
            "Api": "DescribeDBInstances",
            "DBInstanceIdentifier": "{{ DrDbInstanceId }}",
            "PropertySelector": "$.DBInstances[0].DBInstanceStatus",
            "DesiredValues": ["available"]
          }
        },
        {
          "name": "ScaleNodegroup",
          "action": "aws:executeAwsApi",
          "isEnd": true,
          "inputs": {
            "Service": "eks",
            "Api": "UpdateNodegroupConfig",
            "name": "{{ ClusterName }}",
            "nodegroupName": "{{ NodegroupName }}",
            "scalingConfig": { "desiredSize": {{ DesiredSize }} }
          }
        }
      ]
    }
  JSON
}
```

计时在启动运行手册的同一台运维主机上完成。四个时刻都取这台主机的时钟，避免用不同服务控制台的显示时间拼 RTO。

```bash
#!/usr/bin/env bash
set -euo pipefail

DRILL_DB="${DRILL_DB:?set the drill replica id}"
START=$(date -u +%Y-%m-%dT%H:%M:%SZ)
echo "decide ${START}"

EXEC_ID=$(aws ssm start-automation-execution \
  --region us-west-2 \
  --document-name Apex-Regional-Failover \
  --parameters "AutomationAssumeRole=${FAILOVER_ROLE},DrDbInstanceId=${DRILL_DB},ClusterName=apex-dr,NodegroupName=apps,DesiredSize=6" \
  --query AutomationExecutionId \
  --output text)

STATUS=InProgress
for _ in $(seq 1 60); do
  STATUS=$(aws ssm get-automation-execution \
    --region us-west-2 \
    --automation-execution-id "$EXEC_ID" \
    --query AutomationExecution.AutomationExecutionStatus \
    --output text)
  case "$STATUS" in
    Success|Failed|TimedOut|Cancelled) break ;;
  esac
  sleep 30
done
END=$(date -u +%Y-%m-%dT%H:%M:%SZ)
echo "runbook ${STATUS} finished ${END}"

curl --fail --silent --show-error --max-time 10 \
  "https://app.apex.example.com/healthz"
echo "health $(date -u +%Y-%m-%dT%H:%M:%SZ)"
```

RPO 不靠这次切换来“测出来”，而靠切换前已经持续记录的滞后。对象看 `ReplicationLatency`，数据库看 `ReplicaLag`。取切换决定时刻之前 15 分钟内的最大值。

```bash
END=$(python3 -c 'from datetime import datetime, timezone; print(datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"))')
START=$(python3 -c 'from datetime import datetime, timedelta, timezone; print((datetime.now(timezone.utc)-timedelta(minutes=15)).strftime("%Y-%m-%dT%H:%M:%SZ"))')

aws cloudwatch get-metric-statistics \
  --namespace AWS/S3 \
  --metric-name ReplicationLatency \
  --dimensions Name=SourceBucket,Value="$DATA_BUCKET" \
               Name=DestinationBucket,Value="$DR_BUCKET" \
               Name=RuleId,Value=financial-objects \
  --start-time "$START" --end-time "$END" \
  --period 60 --statistics Maximum

aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name ReplicaLag \
  --dimensions Name=DBInstanceIdentifier,Value="$PROD_REPLICA" \
  --start-time "$START" --end-time "$END" \
  --period 60 --statistics Maximum \
  --region us-west-2
```

吞吐和只读延迟在应用子网的基准主机上跑，使用基准库和基准桶，不写入交易前缀。只读测试打在灾备只读副本上，避免给主库增加额外写入。

```bash
sysbench oltp_read_only \
  --db-driver=mysql \
  --mysql-host="$PROD_REPLICA" \
  --mysql-user=bench \
  --mysql-db=bench \
  --tables=8 \
  --table-size=100000 \
  --threads=16 \
  --time=60 \
  run

dd if=/dev/urandom of=/tmp/bench-256mb.bin bs=1m count=256
aws s3 cp /tmp/bench-256mb.bin "s3://${BENCH_BUCKET}/bench-256mb.bin" \
  --region us-east-1
```

验收时把观测值填进下表。目标列来自架构设计，观测列在演练当时填写。本文不预填观测值。

| 指标 | 目标 | 观测 | 判定 |
| --- | --- | --- | --- |
| S3 `ReplicationLatency` 最大值 | < 15 分钟 |  | 通过或未通过 |
| 生产只读副本 `ReplicaLag` 最大值 | < 5 分钟 |  | 通过或未通过 |
| 从决定切换到 `/healthz` 成功 | < 60 分钟 |  | 通过或未通过 |
| 运行手册最终状态 | `Success` |  | 通过或未通过 |
| sysbench 只读平均延迟 | 记录，并与交易高峰的只读预算比较 |  | 记录在案 |
| 256 MB 对象上传速率 | 记录，并与迁移窗口的带宽预算比较 |  | 记录在案 |

DNS 演练与数据库演练分开做。DNS 演练只把主区域负载均衡器的健康检查打失败，确认解析变为灾备负载均衡器的地址，然后恢复健康检查。这一步不调用 `PromoteReadReplica`。数据库演练只提升演练副本。两次都做完，才算覆盖了“流量切换”和“数据提升”。

回切条件同时满足才执行：主区域负载均衡器连续健康；交易主库可写；灾备到主区域的复制已按回切方案重新初始化；演练副本已删除并重建；当次演练记录已经填写。回切是反向运行同一份时间记录，不在演练当天下午顺手做完。

## 4. 阶段依赖与回退

| 阶段 | 依赖 | 本阶段失败时怎么停 |
| --- | --- | --- |
| 一 | 账户和专线交付 | 不创建数据资源。VPN 未建立就不得撤掉本地出口 |
| 二 | 阶段一的端点和路由 | 校验不一致就保持本地为写入端。已传入的试点对象留在试点前缀，不对外提供服务 |
| 三 | 阶段二的桶和库 | 桶策略收紧前先确认 DataSync 已改走专用桶。Config 规则先用检测模式观察一天，再当成发布门禁 |
| 四 | 阶段三的日志和密钥副本 | 运行手册拒绝接受生产副本标识作为演练参数。演练中断时，DNS 主记录保持 PRIMARY，直到健康检查自己恢复 |

发布门禁是阶段三的 Config 规则：存在不合规资源时，不进入阶段四的实切换。检测链本身的失败，处理方式是暂停隔离函数，保留 GuardDuty 检测，避免误隔离把演练主机也圈进去。
