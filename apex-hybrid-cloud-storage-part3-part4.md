# Apex 金融分析公司 · 实施计划（第四部分）

实施计划把框架部署在 AWS 混合云架构上：主区域 us-east-1，灾备区域 us-west-2，温备，S3 与 RDS/EBS，Direct Connect 双链路加站点到站点 VPN。

## 2. 实施前提

**表 1** 账户


| 账户      | 放置的资源                                                   |
| ------- | ------------------------------------------------------- |
| 管理账户    | Organizations、IAM Identity Center、服务控制策略、组织级 CloudTrail |
| 生产账户    | 主区域和灾备区域的网络、S3、RDS、EKS、ECR、DataSync、DMS、主区域和灾备区域保管库     |
| 日志账户    | 审计桶，创建时启用 Object Lock                                   |
| 备份账户    | 每月长期保管库，合规模式锁定                                          |
| 开发与测试账户 | 开发人员的唯一工作位置，不含生产数据                                      |


服务控制策略在跟踪开始记录之后再挂上：生产账户只允许 us-east-1 和 us-west-2，并拒绝停止 CloudTrail、关闭存储加密、关闭备份。开发账户不能访问生产桶。

**表 2** 网络与标识参数


| 参数                         | 取值                                                         |
| -------------------------- | ---------------------------------------------------------- |
| 主区域 / 灾备区域                 | us-east-1 / us-west-2                                      |
| 生产 VPC / 检查 VPC / 灾备 VPC   | 10.20.0.0/16 / 10.30.0.0/16 / 10.40.0.0/16                 |
| 本地网段                       | 192.168.0.0/16，实施前做一次地址冲突检查                                |
| 生产子网                       | 每个可用区一组：公有 /24、Transit Gateway 附着 /28、应用 /22、数据 /24        |
| Transit Gateway ASN        | 主区域 64512，灾备区域 64513                                       |
| Direct Connect Gateway ASN | 64514                                                      |
| 本地 BGP ASN                 | 以交付单为准，且不同于上述三个 ASN                                        |
| 文档桶 / 支付桶                  | `apex-docs-<生产账户>`，`apex-pay-<生产账户>`；灾备区域各有一只同名副本桶         |
| 密钥                         | `apex-data`、`apex-pci`、`apex-audit`，均为多区域密钥，自动轮换，灾备区域有副本密钥 |


本地 ASN、专线 VLAN 和互联地址来自运营商交付单，不写进代码默认值。应用保持无状态，业务数据只进 RDS 和 S3。灾备 EKS 按生产节点组期望容量的 20% 常驻。

```mermaid
flowchart LR
  P1[阶段一 网络与基础设施] --> P2[阶段二 数据迁移]
  P2 --> P3[阶段三 安全集成]
  P3 --> P4[阶段四 灾难恢复与测试]
```



## 3. 阶段一 · 网络与基础设施

**目标。** 主区域和灾备区域的网络可以转发，本地有两条专线和一条 VPN 备份，数据子网没有互联网默认路由。加密密钥、审计桶和组织级跟踪先于任何业务数据存在。

**入口。** 五个账户已加入组织。两条不同接入点的 Direct Connect 已交付。本地网段、BGP ASN 和专线互联地址已确认，且与云侧 ASN 不冲突。

**表 3** 阶段一任务


| 编号  | 任务                                                | 完成时的状态                                                                               |
| --- | ------------------------------------------------- | ------------------------------------------------------------------------------------ |
| 1.1 | 审计桶、三把多区域密钥及其灾备副本                                 | 审计桶在创建时已启用 Object Lock 和版本控制，默认加密为 `apex-audit`。`apex-audit` 的密钥策略允许 CloudTrail 加密日志 |
| 1.2 | 组织级 CloudTrail，随后挂上区域和加密相关的服务控制策略                 | 跟踪为多区域、开启日志文件校验。审计桶策略允许 CloudTrail 写入。策略拒绝停止跟踪和在两个批准区域之外创建资源                         |
| 1.3 | 生产、检查、灾备三套 VPC，公有、附着、应用、数据四层子网                    | 数据子网路由表只有本地路由、到本地网段的 Transit Gateway 路由，以及 S3 网关端点                                   |
| 1.4 | 检查 VPC 中的 Network Firewall，Transit Gateway 开启设备模式 | 应用子网的 `0.0.0.0/0` 进入检查 VPC。防火墙先放行迁移所需的 443、DNS 和 DMS 到本地数据库的流量，并记录全部流日志              |
| 1.5 | Direct Connect Gateway、两条传输虚拟接口、站点到站点 VPN         | 两条专线的 BGP 均为已建立。VPN 使用 IKEv2 和 AES256，宣告团体属性 `7224:7100`；专线宣告 `7224:7300`            |
| 1.6 | 两个区域的应用负载均衡、WAF、公有托管区                             | 监听使用同时支持 TLS 1.2 和 TLS 1.3 的策略。托管区已创建，故障转移记录尚未启用                                     |
| 1.7 | KMS、S3、ECR、SSM、CloudWatch Logs 的接口端点或网关端点         | 数据子网访问 S3 和 KMS 不经过 NAT                                                              |


对外监听同时接受 TLS 1.2 和 TLS 1.3。PCI DSS 接受 TLS 1.2 及以上，合作方和旧客户端仍会协商 TLS 1.2。桶策略和数据库参数拒绝不加密的连接。

专线与 VPN 的优先级在本地路由器上设置。发往 AWS 的路由里，专线带团体属性 `7224:7300`，VPN 带 `7224:7100`，专线恢复后回程流量回到专线。两台 Transit Gateway 都关联到同一个 Direct Connect Gateway，本地因此能到达主区域和灾备区域。区域之间的对象、数据库和镜像复制走服务自己的骨干网。

管理入口不经过公网负载均衡，只从本地网段经专线进入。公网负载均衡只承接应用流量，并套用 WAF 托管规则。

数据子网是这一阶段的路由样例。这张路由表故意没有 `0.0.0.0/0`。

```hcl
resource "aws_route_table" "data" {
  vpc_id = aws_vpc.prod.id
  tags   = { Name = "apex-prod-data", Tier = "data" }
}

resource "aws_route" "data_to_onprem" {
  route_table_id         = aws_route_table.data.id
  destination_cidr_block = var.onprem_cidr
  transit_gateway_id     = aws_ec2_transit_gateway.prod.id
}

resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.prod.id
  service_name      = "com.amazonaws.us-east-1.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = [aws_route_table.data.id, aws_route_table.app.id]
}
```

**出口。** 从应用子网发起的外网连接出现在防火墙日志中；从数据子网发起的外网连接超时，而访问 S3 成功。两条专线和 VPN 的 BGP 会话均为已建立。抽掉其中一条专线后，本地前缀仍从另一条专线到达；两条专线都撤回后，改从 VPN 到达。审计桶里能看到本次变更的 CloudTrail 记录。

此阶段不创建业务桶、数据库和故障转移记录。VPN 未建立时，不拆除本地原有出口。

## 4. 阶段二 · 数据迁移

**目标。** 试点数据完成校验之前，生产读写仍留在本地。校验通过后，非结构化数据进入 S3，交易库进入 RDS，遗留服务器由弹性灾难恢复持续复制，备份计划开始覆盖已打标签的资源。

**入口。** 阶段一出口已满足。DataSync 代理已部署在本地，并经专线注册到迁移用的 VPC 端点。源端已分成文档、支付和其他前缀。MySQL 版本在 DMS 支持列表内，binlog 格式为 `ROW`，需要持续复制的表都有主键。

**表 4** 阶段二任务


| 编号  | 任务                 | 完成时的状态                                                                                         |
| --- | ------------------ | ---------------------------------------------------------------------------------------------- |
| 2.1 | 文档桶、支付桶及两只灾备副本桶    | 创建时启用版本控制和 Object Lock，阻止公共访问。文档桶默认密钥为 `apex-data`，支付桶默认密钥为 `apex-pci`。默认保留期先不设置               |
| 2.2 | 生命周期，源桶和副本桶各一份     | 业务对象写入 `documents/`。文档按 30 天、90 天、365 天转换存储类，7 年到期删除；非当前版本 90 天删除。日志账户里的审计对象在 90 天内保持 Standard |
| 2.3 | 跨区域复制和 15 分钟复制时间控制 | 复制 KMS 对象，删除标记不复制。复制角色只有源桶读取、目标桶复制、源密钥 `kms:Decrypt`、副本密钥 `kms:Encrypt`                        |
| 2.4 | 落地桶和 DataSync 试点   | 任务校验模式为只校验已传输文件。落地桶允许 DataSync 写入，生产桶不直接接收代理流量                                                 |
| 2.5 | 完整性核对              | DataSync 执行结果为成功且失败文件数为 0；试点清单中的抽样 SHA-256 一致                                                  |
| 2.6 | DMS 全量加载和持续复制      | 端点从 Secrets Manager 取口令，TLS 模式为 `verify-full`。复制延迟进入秒级后才安排停写窗口                                 |
| 2.7 | RDS 交易库            | 数据子网、Multi-AZ、io2、加密密钥 `apex-pci`、不公开、自动备份保留 35 天。IOPS 按迁前测得的高峰写入，不使用默认值                       |
| 2.8 | EKS、ECR 复制、弹性灾难恢复  | 两个区域都有集群；灾备节点组约为生产期望容量的 20%。镜像推送后复制到灾备区域。遗留服务器持续复制到灾备区域的暂存卷                                    |
| 2.9 | 备份计划和保管库策略         | 带 `Backup=daily` 的资源进入计划。备份账户的保管库策略允许生产账户复制进来。锁定仍处在 7 天宽限期                                     |


文档桶的生命周期和复制规则是这一阶段的核心配置。支付桶使用同一时间表和 `apex-pci` 的副本密钥。副本桶必须带上相同的生命周期，否则灾备副本会一直留在 Standard。

```hcl
resource "aws_s3_bucket_lifecycle_configuration" "docs" {
  bucket = aws_s3_bucket.docs.id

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
}

resource "aws_s3_bucket_replication_configuration" "docs" {
  bucket = aws_s3_bucket.docs.id
  role   = aws_iam_role.replication.arn

  rule {
    id     = "financial-objects"
    status = "Enabled"
    filter { prefix = "" }

    delete_marker_replication { status = "Disabled" }

    source_selection_criteria {
      sse_kms_encrypted_objects { status = "Enabled" }
    }

    destination {
      bucket        = aws_s3_bucket.docs_replica.arn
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

30 天、90 天、365 天的间隔满足各存储类的最短计费天数，Deep Archive 只存放不参与 1 小时恢复的历史对象。删除标记不复制，灾备桶不会跟着源桶做删除；误删靠版本控制和备份恢复。

DataSync 的 `verify_mode` 取 `ONLY_FILES_TRANSFERRED`。试点核对使用切走前在本地生成的清单，抽样不超过 100 个文件，不在迁移窗口重算已经变化的文件，也不把整个前缀重新下载一遍。试点前缀从落地桶复制到生产桶之后，生产读写仍不切换。

交易库的切换顺序固定为：停止应用写入，等待 CDC 延迟到 0，核对行数和关键表校验值，把应用指向 RDS，停止 DMS 任务。切走后的一周内本地库保持只读，应用配置可以指回本地。跨区域只读副本在 DMS 停止、RDS 自动备份确认开启之后创建。应用正式使用 RDS 后改为 IAM 数据库认证；迁移期间 DMS 继续使用 Secrets Manager，因为本地 MySQL 不支持这套认证。

备份在这一阶段开始，但保管库锁定要等恢复试验。计划分三条：


| 规则   | 资源          | 去向                     |
| ---- | ----------- | ---------------------- |
| 连续备份 | RDS、S3      | 主区域保管库，35 天内可恢复到任意时间点  |
| 每日备份 | EBS、RDS、EKS | 复制到灾备区域保管库             |
| 每月备份 | 全部受保护资源     | 复制到备份账户，保留期与 7 年文档期限对齐 |


每日规则关联 `AWSBackupServiceRolePolicyForBackup`，S3 另加 `AWSBackupServiceRolePolicyForS3Backup`。跨账户复制除了角色权限，还要在目标保管库上允许生产账户 `backup:CopyIntoBackupVault`。宽限期内用试点库做一次时间点恢复，确认可恢复之后再让 7 天倒计时结束。最大保留天数与文档 7 年期限一致，避免锁定天数和生命周期天数互相冲突。

Object Lock 在创建桶时启用，默认保留期在试点核对通过后写入。试点期间对象还没有保留期，错误数据可以删除。核对通过后，审计桶使用合规模式；文档桶和支付桶使用治理模式，绕过权限只给备份账户中的紧急角色。

**出口。** 试点执行状态为 `SUCCESS`，抽样校验一致，复制时间控制规则为 `Enabled`。带标签的试点库和试点卷已被备份计划选中，并在宽限期内完成一次恢复。全量数据尚未切换写入端。此阶段结束只说明试点完整，RPO 和 RTO 的达标判定留到阶段四。

试点校验不一致时，写入端保持在本地。落地桶中的对象不对外提供服务。

带宽也是出口条件的一部分。试点任务要记录实际传输速率，再用全量数据体积估算专线占用时间。估算超过变更窗口时，先缩小批次或提高专线带宽，再排期切走。

## 5. 阶段三 · 安全集成

**目标。** 把第二部分的身份、最小权限和网络边界落到可以检查的配置上。未加密、公共访问和过宽安全组会被 Config 标出。高严重度发现项能通知到人；只有明确允许隔离的实例才会被自动改组。

**入口。** 阶段二的试点桶、试点库和备份计划已经存在。审计桶的 CloudTrail 记录连续、摘要校验通过。

**表 5** 阶段三任务


| 编号  | 任务                         | 完成时的状态                                                                                         |
| --- | -------------------------- | ---------------------------------------------------------------------------------------------- |
| 3.1 | Identity Center 权限集        | 平台管理员、数据库管理员、安全审计员、备份操作员、开发人员五类角色与第二部分的权限范围一致。全员 MFA；平台管理员和数据库管理员使用 FIDO2。不创建长期访问密钥            |
| 3.2 | 应用角色                       | 每个应用一个 EKS Pod Identity 角色。支付角色只能对支付桶执行 `GetObject` 和 `PutObject`，密钥权限只有 `apex-pci` 的解密和生成数据密钥 |
| 3.3 | 生产桶策略                      | 拒绝非 TLS；拒绝缺少 VPC 端点的访问；拒绝端点不匹配的访问。复制角色和备份角色为例外。部署流水线从应用子网经 S3 端点执行后续变更                         |
| 3.4 | 数据层安全组和防火墙收紧               | 3306 只接受应用安全组。阶段一为迁移临时放行的本地数据库规则，在 DMS 停止后删除                                                   |
| 3.5 | Config 托管规则                | 加密、公共访问、多区域跟踪、安全组四类规则为启用。安全组规则的授权 TCP 端口包含 443                                                 |
| 3.6 | GuardDuty、Security Hub 和告警 | 两个区域都有检测器。严重度大于或等于 7 的发现项发到安全通知主题                                                              |
| 3.7 | 隔离                         | 函数只处理带 `Quarantine=allowed` 标签的实例。EKS 节点、RDS、防火墙和 Transit Gateway 附着只告警                        |


支付桶的传输加密是桶策略里最核心的一条。端点限制不放进同一段条件：请求没有 `aws:SourceVpce` 时，单独的 `StringNotEquals` 不会成立，拒绝语句不会执行。因此端点控制分成两条拒绝，一条处理条件键缺失，一条处理端点 ID 错误，再把复制角色和备份角色排除在外。第一份桶策略可以在 VPC 之外创建，之后的修改从应用子网的构建节点发起，避免部署角色被自己的策略锁在桶外。

```hcl
resource "aws_kms_key" "pci" {
  description             = "Apex cardholder and trade data"
  enable_key_rotation     = true
  deletion_window_in_days = 30
  multi_region            = true
  tags                    = { Name = "apex-pci", Compliance = "pci" }
}

resource "aws_kms_replica_key" "pci" {
  provider        = aws.dr
  description     = "Apex PCI replica"
  primary_key_arn = aws_kms_key.pci.arn
}

resource "aws_s3_bucket_policy" "pay" {
  bucket = aws_s3_bucket.pay.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Sid       = "DenyInsecureTransport"
      Effect    = "Deny"
      Principal = "*"
      Action    = "s3:*"
      Resource  = [aws_s3_bucket.pay.arn, "${aws_s3_bucket.pay.arn}/*"]
      Condition = { Bool = { "aws:SecureTransport" = "false" } }
    }]
  })
}
```

数据库安全组只引用应用安全组，不写 `0.0.0.0/0`。隔离安全组只保留到 SSM 端点的 443，供事后查看，不保留原来的业务端口。

Config 先以检测模式运行不少于 5 个工作日，覆盖一个完整业务周，再作为阶段四的发布门禁。一天的观察窗口看不到周切批处理带来的合规波动。

**出口。** 账户级阻止公共访问为开启。对生产桶的 HTTP 请求被拒绝。CloudTrail 最新日志在审计桶中可见，摘要校验通过。表中的 Config 规则状态为 `ACTIVE`，负载均衡器的 443 不被安全组规则误报。用一台带 `Quarantine=allowed` 标签的测试实例可以触发隔离，EKS 节点的安全组保持不变。

框架中的合规检查落到这些控制上：GDPR 的最小权限和到期删除对应权限集、分桶和 7 年生命周期；PCI 的持卡人数据边界对应 `apex-pci`、数据子网和无公网数据库；HIPAA 与金融审计要求对应审计桶的合规锁定、CloudTrail 校验和 7 年保留。

## 6. 阶段四 · 灾难恢复与测试

**目标。** 用一次可计时的演练确认区域切换落在 RTO 1 小时和 RPO 15 分钟之内。演练提升专用副本，不提升承接生产复制的那只只读副本。

**入口。** 阶段三出口已满足，Config 没有未关闭的不合规项。灾备区域已经有：文档桶和支付桶的副本、交易库的跨区域只读副本、一只只用于演练的只读副本、ECR 镜像，以及按 20% 容量运行的 EKS 集群。Route 53 的 PRIMARY 和 SECONDARY 记录此时才创建，分别指向两个区域的负载均衡器，并开启目标健康检查。

**表 6** 阶段四任务


| 编号  | 任务       | 完成时的状态                                                       |
| --- | -------- | ------------------------------------------------------------ |
| 4.1 | 核对温备     | 复制延迟、副本滞后和灾备节点数都有当前值，并记入变更单                                  |
| 4.2 | 切换运行手册   | 运行手册接收演练副本标识，提升该副本，等待状态变为 `available`，再把灾备节点组扩到变更单里记录的生产期望容量 |
| 4.3 | 数据库演练计时  | 记录决定切换、副本可用、节点就绪、灾备负载均衡器 `/healthz` 返回 200 四个时刻              |
| 4.4 | DNS 演练   | 主区域健康检查失败后，解析落到 SECONDARY。此步骤不调用 `PromoteReadReplica`        |
| 4.5 | 基准       | 在演练副本上测只读延迟，在基准桶上测单流对象传输。生产只读副本不承接基准流量                       |
| 4.6 | 弹性灾难恢复演练 | 与数据库演练分开窗口，确认遗留服务器可以从暂存卷启动                                   |
| 4.7 | 回切条件     | 主区域健康、复制重新建立、演练副本已重建之后，才恢复 DNS 主记录                           |


RPO 取切换决定时刻之前 15 分钟内的最大复制延迟：对象看 `ReplicationLatency`，数据库看灾备区域只读副本的 `ReplicaLag`。切换动作本身不产生这个数值。

运行手册拒绝生产副本标识。演练脚本在调用前先做一次比对，避免把生产复制链路提升掉。

```bash
if [ "$DRILL_DB" = "$PROD_REPLICA" ]; then
  echo "refusing to promote the production replica" >&2
  exit 1
fi
```

数据库演练的健康检查直接请求灾备负载均衡器的地址。生产域名 `app.apex.example.com` 在 DNS 演练之外仍指向主区域，用它判断灾备是否恢复会得到错误的通过。

只读基准使用 sysbench 的只读场景，库名 `bench`，打在演练副本上。对象基准向基准桶上传一个 256 MB 对象，记录单流速率，并与阶段二试点测得的专线速率比较。这个测试表示迁移窗口的单流带宽，不表示 S3 按前缀扩展后的上限。Deep Archive 中的历史对象不参与本次恢复计时。

**表 7** 验收


| 指标                          | 目标                 | 观测  | 判定     |
| --------------------------- | ------------------ | --- | ------ |
| S3 `ReplicationLatency` 最大值 | < 15 分钟            | /   | 通过或未通过 |
| 生产只读副本 `ReplicaLag` 最大值     | < 5 分钟             | /   | 通过或未通过 |
| 决定切换到灾备 `/healthz` 返回 200   | < 60 分钟            | /   | 通过或未通过 |
| DNS 从 PRIMARY 切到 SECONDARY  | 健康检查失败后解析变为灾备负载均衡器 | /   | 通过或未通过 |
| 运行手册最终状态                    | `Success`          | /   | 通过或未通过 |
| sysbench 只读平均延迟             | 与交易高峰的只读预算比较       | /   | 记录     |
| 256 MB 对象上传速率               | 与迁移窗口的带宽预算比较       | /   | 记录     |


观测列在演练时填写，计划里不预填数字。弹性灾难恢复的启动时间单独记录，目标与第二部分一致，为 45 分钟以内，不和数据库演练挤在同一个窗口。

回切要同时满足：主区域负载均衡器连续健康，交易主库可写，灾备到主区域的复制已重新初始化，演练副本已删除并重建，当次记录已填写。回切使用同一张时间记录表，另选变更窗口，不在演练当天完成。

**出口。** 表 7 的 RPO 和 RTO 行都有观测值，并且分别小于 15 分钟和 60 分钟。演练副本已重建，生产只读副本的 `ReplicaLag` 回到个位数秒。

## 7. 阶段依赖与回退

**表 8** 依赖与停止条件


| 阶段  | 依赖                     | 失败时如何停止                                                                 |
| --- | ---------------------- | ----------------------------------------------------------------------- |
| 一   | 账户、两条专线、地址和 ASN 不冲突    | 不创建业务数据。VPN 未建立时不拆除本地出口。应用子网出网测试失败时不进入阶段二                               |
| 二   | 阶段一的端点、防火墙放行和密钥        | 校验不一致时写入端保持在本地。DMS 延迟未进入秒级时不安排停写。专线速率撑不满变更窗口时不排全量切走                     |
| 三   | 阶段二的桶、库和已停止的 DMS       | 先让 DataSync 改走落地桶，再给生产桶加上端点拒绝。Config 观察满一个业务周之前，不把它当作阶段四的门禁             |
| 四   | 阶段三无未关闭的不合规项，灾备副本和镜像已在 | 演练参数与生产副本标识相同则拒绝执行。演练中断时 DNS 主记录保持 PRIMARY。检测链异常时暂停隔离函数，保留 GuardDuty 告警 |


