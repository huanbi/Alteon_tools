# Alteon tools

Radware Alteon 监控与配置展示相关的工具与规范集合。

## 内容

- [`get-alteon-slb-topology/`](get-alteon-slb-topology/) — WorkBuddy Skill：以**定稿的 25 列关联宽表格式**查询并展示 Alteon 设备当前 SLB 配置。基于 MCP 工具 `get_slb_topology` 的现采数据渲染，覆盖虚拟服务器 / 虚拟服务 / 组 / 真实服务器 / content rule / SSL 证书的关联，以及备用组、备用 RS、会话保持与过期时间。
  - 定稿版本 v1.0（2026-12-17），经真机现采逐列确认。
  - 安装与使用方法见该目录下的 `README.md`。

## 依赖

需要配套的 Radware Alteon 监控 MCP Server（提供 `get_slb_topology` 等工具）并配置好设备凭证。skill 本身只定义呈现格式，不采集数据、不修改设备。

