# get alteon slb topology

一个 WorkBuddy Skill：以**定稿的关联宽表格式**查询并展示 Radware Alteon 设备当前 SLB（服务器负载均衡）配置。当你要求"列出 / 抓取 / 获取 / 显示当前设备的 SLB 配置"时，它会被调用，把 MCP 工具采集到的数据套用成一张统一、可读的关联表。

> **定稿版本 v1.0（2026-12-17）**：25 列宽表格式经真机现采逐列确认通过，含备用组/备用RS、会话保持/过期时间；备用组只取 `BackupGroup` 一个，不采集次级备用组。除非用户明确要求变更，不得增删列或改行规则。

---

## 1. 它能做什么

### 定位：呈现层，不是数据层

这个 skill **不采集数据、不修改设备、不写代码**。它定义的是"拿到数据后如何呈现"：

- **数据层** = MCP Server（`get_slb_topology` 工具）：从设备现采 17 张 SLB 表，按关联键组装成结构化 JSON（RS / 组 / 虚拟服务器 / 虚拟服务 / content rule / SSL 证书），并完成枚举翻译和 IPv4/IPv6 地址选择。
- **呈现层** = 本 skill：规定把这些 JSON 数据渲染成一张 25 列关联宽表的**列顺序、行组织、合并规则、枚举只留语义**等格式。

两者分工：MCP 提供稳定、可复用的数据能力；skill 承载高频变化的呈现格式。这样改格式只需改一个 Markdown 文件，无需改代码、编译或重启进程。

### 触发词

提到以下任一说法即触发本 skill：

- 列出 / 抓取 / 获取 / 显示 **当前设备的 SLB 配置**
- "用表格列出 SLB 配置"、"查一下当前 SLB"、"SLB 拓扑"
- "关联虚拟服务器、虚拟服务、组、真实服务器、content rule、SSL"
- 询问 VIP 下有哪些业务、端口转发、后端成员、内容分流、SSL 证书等关联配置

### 输出内容（25 列定稿表头）

| 虚拟服务器/index | VIP 地址 | 虚拟服务端口 | 应用类型 | 协议 | 组名 | 组算法 | 备用组 | 备用RS | 健康检查 | 成员地址 | 成员配置状态 | 成员运行状态 | Rule ID | Content Class | Action | Redirect 地址 | PBind | 会话保持时间(min) | 会话过期时间(min) | 代理 IP | SSL 策略 | 证书名称 | 证书 CN | 证书过期时间 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

关键呈现规则（完整规则见 `SKILL.md`）：

- **一行 = 一条业务路径**：每个虚拟服务一行；其下每条 content rule 各占一行，归入所属虚拟服务。
- **同组成员合并进同一单元格**：只有 3 个成员列（地址[含名称] / 配置状态 / 运行状态）；同组所有成员写进各自单元格、成员间用 `<br>` 换行，三个单元格行序一一对应（第 N 行状态对应第 N 行地址）。不横向拆列、不按成员拆行，列数固定。
- **会话保持时间(min)**：服务级列，取 `persistence.timeoutMinutes`（0=默认 10 分钟）；PBind=disabled 写 `10（未生效）`，同一服务后续 content rule 行留空继承。
- **会话过期时间(min)**：业务路径单值列，取该行关联组第一个成员的 `inactiveTimeoutMinutes`（RS 表 TimeOut，非活动连接老化分钟数）；无组写 `—`。
- **备用组 / 备用RS**：取组表 `BackupGroup`（**只取一个备用组，不采集次级备用组 SecBackupGroup**）与 `BackupServer`。备用RS 写进当前组三个成员单元格末尾并标"（备用）"；备用组则在该业务路径后**单独加一行**列出其成员（组名列标"（备用组）"，服务级列留空继承）。两者都无时填 `—`，不臆造。
- **行合并**：同一虚拟服务的后续行，虚拟服务器/VIP/端口/应用/协议等列留空表示继承上层（Markdown 无法真正合并单元格，留空即定稿约定）。
- **只留枚举语义**：写 `running` / `enabled` / `leastConnections`，不写 `2→running` 之类原始值对照。
- **证书拆两列**：证书名称（ID）与证书 CN 分开；过期时间单独一列。
- **无 Rule Group 列**：content rule 的目标组并入"组名"列。
- **现采 + partial 校验**：输出前必须现采，且 `get_slb_topology` 的 `partial` 全为 false，否则注明数据可能不完整。

---

## 2. 调用方法

### 在 WorkBuddy 中（正常使用）

不需要手动调用工具或记住命令。安装本 skill 后，直接用自然语言提问即可，例如：

```
列出当前设备的 SLB 配置
```

```
抓取当前设备的 SLB 配置，按表格显示
```

```
显示当前 SLB 拓扑，把虚拟服务器、服务、组和 content rule 关联起来
```

WorkBuddy 会依据 skill 的触发词自动加载它，调用 MCP 工具 `get_slb_topology` 现采数据，再按定稿格式输出。

### 底层数据调用（skill 内部）

skill 内部依赖 MCP Server 的以下工具（由 skill 指导 agent 调用，你无需手动执行）：

| 工具 | 用途 |
|---|---|
| `get_slb_topology`（必需） | 一次并发读 17 张 SLB 表，返回关联树 + `partial` 完整性标记 |
| `get_slb_sessions`（可选） | 补采会话上限等辅助信息 |

`get_slb_topology` 返回的关键字段与表格列的映射，写在 `SKILL.md` 的"数据来源"一节。

### 前置条件

- 已连接本 Skill 配套的 **Radware Alteon 监控 MCP Server**（提供 `get_slb_topology` 等 21 个工具）。
- MCP 进程为最新版本（旧进程需重启才能返回重构后的拓扑结构）。
- 设备可达、凭证已在 MCP 的 `devices.yaml` 中配置。

若 MCP 未连接或字段缺失，skill 会提示先连接/重启 MCP 进程，而不会编造数据。

---

## 3. 安装方法

本 skill 就是一个符合 WorkBuddy 规范的文件夹，核心是 `SKILL.md`。安装 = 把文件夹放到 skill 目录。

### 方式 A：项目级安装（推荐，随项目共享）

放到**当前工作项目**的 `.workbuddy/skills/` 下：

```bash
# 在项目中执行
git clone --depth 1 https://github.com/huanbi/Alteon_tools.git /tmp/alteon_tools
cp -r /tmp/alteon_tools/get-alteon-slb-topology .workbuddy/skills/
```

或手动：把本仓库的 `get-alteon-slb-topology/` 文件夹整个复制到 `<你的项目>/.workbuddy/skills/` 下。

项目级 skill 只在打开该项目时可用，适合跟随项目团队共享这份输出规范。

### 方式 B：用户级安装（所有项目可用）

放到用户主目录的 `~/.workbuddy/skills/` 下：

```bash
git clone --depth 1 https://github.com/huanbi/Alteon_tools.git /tmp/alteon_tools
cp -r /tmp/alteon_tools/get-alteon-slb-topology ~/.workbuddy/skills/
```

Windows（Git Bash）路径示例：

```bash
git clone --depth 1 https://github.com/huanbi/Alteon_tools.git /tmp/alteon_tools
cp -r /tmp/alteon_tools/get-alteon-slb-topology "/c/Users/<你的用户名>/.workbuddy/skills/"
```

用户级 skill 在所有项目中都可用，适合个人长期使用。

### 方式 C：直接复制文件

把本仓库 `get-alteon-slb-topology/` 目录下的 `SKILL.md` 和 `README.md` 两个文件，手动复制到 `<你的项目>/.workbuddy/skills/get-alteon-slb-topology/`（或用户级 `~/.workbuddy/skills/get-alteon-slb-topology/`）即可。

### 验证安装

安装后重启 WorkBuddy 会话，在对话中输入：

```
列出当前设备的 SLB 配置
```

若能按定稿 25 列表格输出，即安装成功。

### 目录结构

```
get-alteon-slb-topology/
├── SKILL.md      # skill 主体：触发词、数据来源、字段映射、输出规则、示例
└── README.md     # 本说明：功能、调用、安装
```

---

## 4. 与 MCP Server 的关系

```
用户提问
   ↓
Skill（呈现层）：get alteon slb topology  → 定稿表头 / 字段映射 / 关联键
   ↓
MCP Server（数据层）：get_slb_topology     → 17 张表关联树
   ↓
Alteon 设备：192.168.56.10 现采 · partial 校验
```

**为什么用 skill 承载格式，而不是写进 MCP 代码？**

1. 呈现格式迭代频繁（已多轮调整列拆分/合并/去枚举），放 skill 改 Markdown 即生效，放代码需改 TS→编译→重启。
2. MCP 工具返回结构化 JSON 供程序消费；把固定 Markdown 排版嵌进返回值是反模式，其他客户端无法利用。
3. `get_slb_topology` 已提供全部原料，skill 只定义"如何呈现"，职责清晰、耦合低。

只有当你需要**非 WorkBuddy 客户端**（自研脚本、其他 AI 平台、监控大盘）也拿到这张表时，才建议在 MCP 中新增 `get_slb_config_report` 工具——届时本 skill 可作为该工具的输出格式规范。

---

## 5. 许可与说明

- 本 skill 仅含呈现规范，不含设备凭证、不修改设备配置。
- 输出示例中的数值为某一时点真机快照，仅用于格式对齐；实际输出以当次现采数据为准。
