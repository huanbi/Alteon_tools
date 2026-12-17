---
name: get-alteon-slb-topology
display_name: get alteon slb topology
description: 以定稿的"关联宽表"格式查询并展示 Radware Alteon 设备当前 SLB 配置。当用户要求列出/抓取/获取/显示当前设备的 SLB 配置、以表格呈现 SLB、查询 VIP/虚拟服务/组/真实服务器/content rule/SSL 证书的关联关系时使用。基于 MCP 工具 get_slb_topology 的现采数据渲染，不含制图/写代码。
---

# get alteon slb topology — SLB 配置关联宽表（定稿格式）

> **定稿版本 v1.0（2026-12-17）**：25 列宽表格式经真机现采逐列确认通过，含备用组/备用RS、会话保持/过期时间；备用组只取 `BackupGroup` 一个，不采集次级备用组。此版本为正式格式，除非用户明确要求变更，不得增删列或改行规则。

## 何时使用（触发词）

当用户提到**列出 / 抓取 / 获取 / 显示 当前设备的 SLB 配置**时，调用本 skill 并套用下方定稿格式输出。典型说法：

- "列出/抓取/获取/显示当前设备的 SLB 配置"、"用表格列出 SLB 配置"
- "查一下当前 SLB"、"看看 VIP 下的业务"、"SLB 拓扑"
- "关联虚拟服务器、虚拟服务、组、真实服务器、content rule、SSL"
- 询问 VIP 下的业务、端口转发、后端成员、内容分流、SSL 证书等关联配置

## 数据来源（必须现采，禁止用旧快照）

真机配置会被反复修改，每次都要重新采集：

1. 通过 MCP 协议调用 `get_slb_topology`（默认第一台设备）。它一次并发读 17 张 SLB 表，返回 `{device, relations, defaults, counts, realServers, groups, virtualServers, contentRules, partial}`。
2. 先检查返回的 `partial`：**必须全为 false** 才可用于结论；若某项为 true，在表格末尾注明"该项读取不完整，结论可能不准"。
3. `get_slb_topology` 的字段已做枚举翻译（`meaning`）和地址选择（`IpVer`/`VirtServerIpVer`），直接用其语义值，不要再翻译原始值。
4. 若需要会话总数上限等辅助信息，可补调 `get_slb_sessions`；非必需。

`get_slb_topology` 关键返回字段与本表列的对应：

| 表列 | 来源字段 |
|---|---|
| 虚拟服务器 / VIP | `virtualServers[].index` / `.vip` |
| 虚拟服务端口 | `virtualServers[].services[].virtualPort` → `.realPort`（写 `80→80`） |
| 应用类型 / 协议 | `services[].applicationType.meaning` / `.protocol.meaning`（如 http / tcp） |
| 组名 / 组算法 | `services[].group` 或 content rule 的 `group`；`groups[]` 按 index 查 `.metric.meaning` |
| 健康检查 | `groups[]` 按 index 查 `.healthCheck.healthId`（只写名称，不写层） |
| 备用组 | 该行关联组 `groups[].backup.group`（文档 `BackupGroup`，备用真实服务器组，**只取这一个，不采集次级备用组**），按组 index 在 `groups[]` 查 `.name`/`.index` 显示组名；无则 `—`。**配了值时在本行之后额外加一行列出该备用组的成员**（见输出规则第 11 条） |
| 备用RS | 该行关联组 `groups[].backup.server`（文档 `BackupServer`，该组的备份真实服务器），显示 RS 名称/IP；无则 `—`。**配了值时把该 RS 追加进当前组"成员地址/配置状态/运行状态"三个单元格并标注"（备用）"**（见输出规则第 11 条） |
| 成员地址（含名称） | 同一组**所有成员写入同一个单元格**，成员之间换行（Markdown 用 `<br>`）；每行为 `name IP:realPort`（未被服务直接引用时端口按所属 content rule 的服务端口推断，需注明）。若该组配了备用RS（`backup.server`），把该 RS 追加为单元格最后一行并标注"（备用）" |
| 成员配置状态 / 运行状态 | 各自**只有一个单元格**，成员之间换行；单元格内**行序与"成员地址"完全一致**——第 N 行配置状态、第 N 行运行状态对应第 N 行地址。取自 `realServers[].configState.meaning` / `groups[].members[].runtime.meaning` |
| Rule ID / Content Class / Action | `services[].contentRules[]` 的 `.ruleId` / `.contentClass` / `.action.meaning` |
| Redirect 地址 | `services[].contentRules[].redirect`（action=appredir 时） |
| PBind | `services[].persistence.mode.meaning`（会话保持模式；`disabled` 表示该服务未启用会话保持） |
| 会话保持时间(min) | `services[].persistence.timeoutMinutes`（源 `SlbCurCfgEnhVirtServicesSeventhPartTable.PersistentTimeOut`，0=默认 10 分钟；当 `persistence.effective=false`（PBind=disabled）时写 `10（未生效）`，避免误读为实际在用。服务级字段，同一服务的 content rule 后续行留空继承） |
| 会话过期时间(min) | 该行关联组的**第一个成员**的 `realServers[].inactiveTimeoutMinutes`（源 `SlbCurCfgEnhRealServerTable.TimeOut`，文档定义 "the maximum number of minutes an inactive connection remains open"，非活动连接老化分钟数）。单值列：按行取组首个成员的值，无组（如 appredir）写 `—` |
| 代理IP | `services[].proxyIpAddress`（无则写"无（ingress）"） |
| SSL 策略 / 证书 / 过期 | `services[].ssl.policy` / `.certificate.ref` + `.commonName` / `.expiry` |

## 关联键（组装逻辑）

- 虚拟服务器 → 虚拟服务：`VirtServerIndex == ServIndex`
- 虚拟服务 → content rule：`(ServIndex, Index)` → ContRule `(VirtServIndex, VirtServiceIndex)`
- content rule → 组：`ContRule.group == Group.Index`（action=group 时）
- 虚拟服务 → 组：SeventhPart `RealGroup == Group.Index`（默认组）
- 组 → 真实服务器：`Group.Index == members[].realServerIndex`
- 组 → 备用RS：`groups[].backup.server` → `realServers[]`（按 index）；组 → 备用组：`groups[].backup.group`（**只取一个备用组，不采集次级备用组**）→ `groups[]`（按 index），备用组的成员仍按"组 → 真实服务器"取

## 输出规则（严格遵守）

1. **一行 = 一条业务路径**。每个虚拟服务占一行；该服务下每条 content rule 各占一行，归入所属虚拟服务。
2. **行合并归属**：同一虚拟服务的后续行（content rule 行），"虚拟服务器/index、VIP地址、虚拟服务端口、应用类型、协议、PBind、代理IP、SSL策略、证书名称、证书CN、证书过期时间"这些列**留空**，表示继承上一行所属服务。标准 Markdown 表格无法真正合并单元格，留空即定稿约定。
3. **不显示虚拟服务 svc index**，只显示虚拟服务端口和应用类型。
4. **只保留枚举语义**，不显示 `原始值→语义` 对照（写 `running` 不写 `2→running`）。状态可用 ✅（正常）/ ⚠️（故障）标注。
5. **证书列拆两列**：证书名称（ID，如 `WebManagementCert`）、证书CN（如 `Default_Generated_Alteon_BBI_Cert`）；过期时间单独一列。
6. **不设 Rule Group 列**（与"组名"列重复，已删除）——content rule 的目标组填在"组名"列。
7. 健康检查只写关联的检查名称（如 `tcp`），不写 L2/L3。
8. **同组成员合并进同一个单元格**：只有 3 个成员列——"成员地址 / 成员配置状态 / 成员运行状态"。同一组的所有成员写进各自的**同一个单元格**，成员之间用 `<br>` 换行；地址、配置状态、运行状态三个单元格**行序完全对齐**——第 N 行状态对应第 N 行地址，例如地址单元格第 1 行是 `web2 192.168.5.174:80`，则配置状态第 1 行、运行状态第 1 行就是该成员的状态。**不横向拆列、不按成员拆行**，列数固定，不再有"成员1/成员2"列组，也不需要 `—` 补位。
9. content rule 的 rule id / content class / action / redirect 与所属行同排；redirect 类（action=appredir）不经过组，"组名"等组相关列留空。
10. **会话保持时间是服务级列**：PBind 之后放"会话保持时间(min)"（服务级 `persistence.timeoutMinutes`，同一服务后续 content rule 行留空继承；PBind=disabled 时写 `10（未生效）`）。紧跟着"会话过期时间(min)"是**业务路径单值列**：取该行关联组第一个成员的 `inactiveTimeoutMinutes`，无组写 `—`。两列单位均为分钟，只写数值不写换算。
11. **备用组与备用RS**（新增两列，位置见定稿表头）：
    - **备用RS**列：取该行关联组的 `backup.server`，写 RS 名称/IP；**同时把该 RS 追加进当前组"成员地址/配置状态/运行状态"三个单元格的最后一行**并标注"（备用）"，三列行序仍对齐。无备用RS 则此列 `—`、成员单元格不追加。
    - **备用组**列：取该行关联组的 `backup.group`（**只显示这一个备用组，不采集/不显示次级备用组 SecBackupGroup**），写组名。**若配了备用组，在该业务路径行之后单独加一行列出备用组的成员**：组名列写备用组名并标注"（备用组）"，成员地址/配置状态/运行状态三个单元格按规则 8 列出该备用组的全部成员（行序对齐），Rule ID/Content Class/Action/Redirect 填 `—`，服务级列（虚拟服务器/VIP/端口/应用/协议/会话保持/PBind/代理IP/SSL/证书）留空继承。无备用组则此列 `—`、不加行。
    - 两列都无时（如当前真机）填 `—`，不追加成员、不加行；不得臆造备用关系。
12. 表格末尾附 1-3 句判读小结（链路、故障点、SSL 位置），并说明数据来源为现采、`partial` 全 false。

## 定稿表头（25 列，顺序固定）

| 虚拟服务器/index | VIP地址 | 虚拟服务端口 | 应用类型 | 协议 | 组名 | 组算法 | 备用组 | 备用RS | 健康检查 | 成员地址 | 成员配置状态 | 成员运行状态 | Rule ID | Content Class | Action | Redirect地址 | PBind | 会话保持时间(min) | 会话过期时间(min) | 代理IP | SSL策略 | 证书名称 | 证书CN | 证书过期时间 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

## 输出示例（真实定稿样例，供对齐格式）

| 虚拟服务器/index | VIP地址 | 虚拟服务端口 | 应用类型 | 协议 | 组名 | 组算法 | 备用组 | 备用RS | 健康检查 | 成员地址 | 成员配置状态 | 成员运行状态 | Rule ID | Content Class | Action | Redirect地址 | PBind | 会话保持时间(min) | 会话过期时间(min) | 代理IP | SSL策略 | 证书名称 | 证书CN | 证书过期时间 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| web | 192.168.5.42 | 80→80 | http | tcp | web | leastConnections | — | — | tcp | web1 192.168.5.1:80 | enabled | running ✅ | — | — | — | — | disabled | 10（未生效） | 10 | 192.168.5.42 | — | — | — | — |
|  |  |  |  |  | path_a | leastConnections | — | — | tcp | web2 192.168.5.174:80<br>web3 192.168.5.166:80 | enabled<br>enabled | failed ⚠️<br>running ✅ | 3 | path-a | group | — |  |  | 10 |  |  |  |  |  |
|  |  |  |  |  | — | — | — | — | — | — | — | — | 5 | path_b | appredir | https://www.baidu.com |  |  | — |  |  |  |  |  |
| web | 192.168.5.42 | 443→80 | https | tcp | web | leastConnections | — | — | tcp | web1 192.168.5.1:80 | enabled | running ✅ | — | — | — | — | disabled | 10（未生效） | 10 | 无（ingress） | Outbound_FE_SSL_Inspection | WebManagementCert | Default_Generated_Alteon_BBI_Cert | Tue Nov 16 02:11:03 2027 |

> 注：示例数据为某一时点真机快照，仅用于格式对齐。实际输出必须现采，数值以当次 `get_slb_topology` 结果为准。

### 备用关系呈现示例（格式演示，非当前真机数据）

（此前真机快照里 `web` / `path_a` / `web_backup` 三组均无备用关系，`BackupServer`/`BackupGroup` 全为 null、`Backup=None`，故彼时主表示例两列为 `—`。）以下仅演示**当设备配置了备用关系时**的排版（数值为假设；实际以现采为准）：

- **备用RS**（写进当前组单元格、标"（备用）"）：若 `web` 组 `backup.server=web_backup_rs`（192.168.5.9，enabled/running），则"成员地址"单元格为 `web1 192.168.5.1:80<br>web_backup_rs 192.168.5.9:80（备用）`，配置状态 `enabled<br>enabled`，运行状态 `running ✅<br>running ✅`（三列行序对应）；"备用RS"列填 `web_backup_rs 192.168.5.9`。
- **备用组**（单独加一行列其成员）：若 `web` 组 `backup.group=web_backup`（成员 web4 192.168.5.10 failed、web5 192.168.5.11 failed），则在 web 服务行**之后加一行**：组名列 `web_backup（备用组）`，"备用组"列填 `web_backup`，成员地址 `web4 192.168.5.10:80<br>web5 192.168.5.11:80`，配置状态 `enabled<br>enabled`，运行状态 `failed ⚠️<br>failed ⚠️`，Rule ID/Content Class/Action/Redirect 填 `—`，服务级列留空继承。

## 注意事项

- 若 `get_slb_topology` 的 MCP 进程是旧的，需重启才会返回最新重构后的结构；发现字段缺失先提示用户重启 MCP 进程。
- 本 skill 只定义"如何呈现"，不修改 MCP server 代码、不编译。若用户明确要求"所有 MCP 客户端都要拿到这张表"，才建议在 MCP 里新增 `get_slb_config_report` tool。
