# Alteon tools

Radware Alteon ADC 的配置查询与呈现工具集。

当前仓库包含一个 WorkBuddy Skill：

- **`get-alteon-slb-topology/`**（定稿版本 v1.0，2026-12-17）：以**定稿的 25 列关联宽表**查询并展示 Alteon 设备当前 SLB（服务器负载均衡）配置。安装与使用详见 [`get-alteon-slb-topology/README.md`](get-alteon-slb-topology/README.md)。

> 配套的 **Radware Alteon 监控 MCP Server**（数据层，提供 `get_slb_topology` 等 21 个只读工具）将单独发布到另一个仓库；本仓库只包含呈现层的 skill，不含服务端源码与设备凭证。

---

## 目录结构

```
.
├── README.md                         本说明
└── get-alteon-slb-topology/          SLB 配置表格 skill
    ├── SKILL.md                      skill 主体：触发词、数据来源、字段映射、输出规则、示例
    └── README.md                     skill 的详细说明：功能、调用、安装
```

---

## 一、功能介绍

### 它解决什么问题

Alteon 的 SLB 配置分散在 17 张配置表里：虚拟服务器、虚拟服务、服务器组、真实服务器、content rule、SSL 策略与证书之间靠 index 互相关联，直接看 API 返回值很难对应成业务视角。

本 skill 把 `get_slb_topology` 现采的关联数据，渲染成**一张 25 列的关联宽表**，一行对应一条业务路径，可一眼看清"哪个 VIP 的哪个端口，经什么策略转发到哪个组、哪些后端成员，SSL 用哪张证书、何时过期"。

### 输出内容（25 列定稿表头）

| 虚拟服务器/index | VIP 地址 | 虚拟服务端口 | 应用类型 | 协议 | 组名 | 组算法 | 备用组 | 备用RS | 健康检查 | 成员地址 | 成员配置状态 | 成员运行状态 | Rule ID | Content Class | Action | Redirect 地址 | PBind | 会话保持时间(min) | 会话过期时间(min) | 代理 IP | SSL 策略 | 证书名称 | 证书 CN | 证书过期时间 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

呈现规则要点：

- **一行 = 一条业务路径**：每个虚拟服务一行；其下每条 content rule 各占一行，归入所属虚拟服务。
- **同组成员合并进同一单元格**：成员地址 / 配置状态 / 运行状态三列，同组所有成员在同一单元格内用 `<br>` 换行、行序一一对应（第 N 行状态对应第 N 行地址）。
- **备用组 / 备用RS**：备用 RS 追加进当前组三个成员单元格末尾并标"（备用）"；备用组在该业务路径后**单独加一行**列出其成员（组名列标"（备用组）"）。
- **会话保持 / 过期时间**：会话保持取服务级 `PersistentTimeOut`；会话过期取关联组第一个成员的 `TimeOut`（非活动连接老化分钟数）。
- **只留枚举语义**：写 `running` / `enabled` / `leastConnections`，不写 `2→running` 之类原始值对照。
- **证书拆两列**：证书名称与证书 CN 分列，过期时间单独一列。

完整规则（含字段映射、关联键、备用关系排版、示例）见 [`get-alteon-slb-topology/SKILL.md`](get-alteon-slb-topology/SKILL.md)。

### 触发方式

提到以下任一说法即自动加载本 skill：

- 列出 / 抓取 / 获取 / 显示 **当前设备的 SLB 配置**
- "用表格列出 SLB 配置"、"查一下当前 SLB"、"SLB 拓扑"
- "关联虚拟服务器、虚拟服务、组、真实服务器、content rule、SSL"

---

## 二、安装方法

### 环境要求

- WorkBuddy（或兼容 Skill 的客户端）
- 已连接配套的 **Radware Alteon 监控 MCP Server**（提供 `get_slb_topology` 等工具；源码仓库将另行发布）
- 设备可达、凭证已在 MCP 的 `devices.yaml` 中配置

### 方式 A：项目级安装（推荐，随项目共享）

```bash
# 在项目根目录执行
git clone --depth 1 https://github.com/huanbi/Alteon_tools.git /tmp/alteon_tools
cp -r /tmp/alteon_tools/get-alteon-slb-topology .workbuddy/skills/
```

或手动把仓库里的 `get-alteon-slb-topology/` 文件夹整个复制到 `<你的项目>/.workbuddy/skills/` 下。

### 方式 B：用户级安装（所有项目可用）

```bash
git clone --depth 1 https://github.com/huanbi/Alteon_tools.git /tmp/alteon_tools
cp -r /tmp/alteon_tools/get-alteon-slb-topology ~/.workbuddy/skills/
```

Windows（Git Bash）路径示例：

```bash
git clone --depth 1 https://github.com/huanbi/Alteon_tools.git /tmp/alteon_tools
cp -r /tmp/alteon_tools/get-alteon-slb-topology "/c/Users/<你的用户名>/.workbuddy/skills/"
```

### 方式 C：手动复制文件

把 `get-alteon-slb-topology/` 下的 `SKILL.md` 和 `README.md` 复制到 `<你的项目>/.workbuddy/skills/get-alteon-slb-topology/`（或用户级 `~/.workbuddy/skills/get-alteon-slb-topology/`）。

### 验证安装

重启 WorkBuddy 会话后输入：

```
列出当前设备的 SLB 配置
```

若按定稿 25 列表格输出，即安装成功。

---

## 三、调用方法

安装后**无需手动调用工具或记住命令**，直接用自然语言提问即可，例如：

```
列出当前设备的 SLB 配置
```

```
抓取当前设备的 SLB 配置，按表格显示
```

```
显示当前 SLB 拓扑，把虚拟服务器、服务、组和 content rule 关联起来
```

WorkBuddy 会依据触发词自动加载本 skill，调用 MCP 工具 `get_slb_topology` 现采数据，再按定稿格式输出。

### 底层数据调用（skill 内部）

| MCP 工具 | 说明 |
|---|---|
| `get_slb_topology`（必需） | 一次并发读 17 张 SLB 表，返回关联树 + `partial` 完整性标记 |
| `get_slb_sessions`（可选） | 补采会话上限等辅助信息 |

### 前置条件

- 配套 MCP Server 已连接，且为最新版本（旧进程需重启才能返回完整字段）；
- 设备可达、凭证已配置。

若 MCP 未连接或字段缺失，skill 会提示先连接/重启 MCP 进程，而不会编造数据。

---

## 四、与 MCP Server 的分层关系

```
用户提问
   ↓
Skill（呈现层）：get-alteon-slb-topology  → 25 列表头 / 字段映射 / 行合并规则
   ↓
MCP Server（数据层）：get_slb_topology     → 17 张表关联树 + partial 校验
   ↓
Alteon 设备 REST API 现采
```

**为什么用 skill 承载格式，而不是写进 MCP 代码？**

1. 呈现格式迭代频繁，放 skill 改 Markdown 即生效，放代码需改 TS → 编译 → 重启。
2. MCP 工具返回结构化 JSON 供程序消费；把固定 Markdown 排版嵌进返回值是反模式。
3. `get_slb_topology` 已提供全部原料，skill 只定义"如何呈现"，职责清晰、耦合低。

---

## 五、注意事项

- 本 skill 仅包含呈现规范，**不含设备凭证、不修改设备配置**。
- 输出示例中的数值为某一时点真机快照，仅用于格式对齐；实际输出以当次现采数据为准。
- 定稿版本 v1.0 的 25 列表头与行规则经真机现采逐列确认，除非明确要求变更，不要增删列或改行规则。
