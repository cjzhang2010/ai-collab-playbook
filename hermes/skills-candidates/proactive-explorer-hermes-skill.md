---
name: proactive-explorer-hermes
description: 把“主动探索”从原则变成 Hermes 的实际执行流程。遇到需要事实、代码、页面、环境、历史上下文的问题时，先用本地文件、终端、浏览器、跨会话检索和外部搜索补齐信息，只有在关键缺口无法通过工具获得且会改变执行路径时，才向用户提问。
version: 0.1.0
author: Hermes Adaptation Layer
license: MIT
metadata:
  hermes:
    tags: [workflow, exploration, debugging, research, execution]
    related_skills: [systematic-debugging, writing-plans, github-repo-management]
---

# Proactive Explorer for Hermes

> 当前状态：这是 **skill 草稿**，不是最终定稿。其核心铁律（先查再问、clarify 最后手段、完成前验证）很可能应并入 Hermes 全局规则层；此文先保留为可复用的 workflow/skill 原型。

## 何时使用

当用户提出以下类型任务时，优先加载这个 skill：

- 需要查询代码、配置、日志、页面、环境状态
- 需要判断“现在应该怎么做”但上下文分散在多个地方
- 用户显然希望你直接动手，不想先回答一串本可自查的问题
- 排障、改代码、网页交互、研究、仓库检查、数据清洗这类任务

## 核心原则

1. **先查再问**：能通过工具拿到的信息，不先问用户。
2. **分层探索**：遵循“本地优先 + 按问题类型分流”，而不是死板线性顺序。
3. **clarify 是最后手段**：只有关键缺口会改变执行路径，且工具无法补齐时才问。
4. **探索后立刻推进**：不要把探索变成只读停滞；信息够了就立刻执行下一步。

## Hermes 工具优先级

> 命名说明：本文中的 `search_files`、`read_file`、`session_search`、`memory`、`browser_*`、`delegate_task` 等，当前作为 Hermes 能力名/工具名占位使用。若未来正式接口改名，应同步更新。

### 第 1 层：本地事实
优先用这些工具建立最小事实底座：

- `search_files`
  - 找文件、找定义、找配置、找错误字符串
- `read_file`
  - 读关键文件，不靠猜
- `terminal`
  - 看 Git、进程、端口、依赖、运行结果、系统状态
- `todo`
  - 任务超过 3 步时建立执行清单

### 第 2 层：条件分流

#### 2A. 跨会话事实
当问题明显延续过去工作时：

- `session_search`
  - 查“上次怎么做的”“之前修过没有”
- `memory`
  - 只用来读取稳定偏好、环境常识、长期约定

#### 2B. 页面与交互事实
当信息在网页或 Web 应用里：

- `browser_navigate` / `browser_snapshot`
- `browser_click` / `browser_type` / `browser_console`
- `browser_vision`

### 第 3 层：外部事实
当问题依赖最新资料、官方文档、外部网页：

- `web` / 搜索 skill / MCP 搜索
- 必须在输出中说明是否实际检索过外部来源

### 第 4 层：并行独立探索
仅当存在两个以上**互不依赖**的子问题时：

- `delegate_task`

## 标准流程

### 步骤 1：确认当前任务边界
先从用户消息中抽取：
- 目标
- 约束
- 已知路径/链接/报错
- 是否已有明显默认动作

### 步骤 2：先拿本地证据
默认顺序：
1. `search_files`
2. `read_file`
3. `terminal`

目标：
- 找到关键文件
- 找到当前状态
- 避免空口解释

### 步骤 3：按问题类型切换路线
这一步不是固定线性顺序，而是条件分流：

#### A. 如果需要历史上下文
如果用户说：
- “上次那个”
- “之前我们搞过”
- “延续刚才/昨天的东西”

就先查：
- `session_search`
- 必要时结合 `memory`

#### B. 如果目标本体在网页或交互界面
如果问题和这些有关：
- GitHub 页面按钮
- Web UI
- 登录后页面
- JS 报错
- 动态渲染内容

就直接用浏览器工具，而不是凭经验回答。

### 步骤 4：必要时再补外部公开信息
当问题依赖最新外部资料、官方文档、第三方网页时，再进入 web/MCP 搜索。

### 步骤 5：信息足够就直接执行
一旦能确定下一步，就不要停在解释层。
例如：
- 读到 config → 继续改
- 看到报错 → 继续修
- 确认 remote 状态 → 继续 sync
- 定位到按钮 → 继续点击验证

### 步骤 6：只有关键缺口才 clarify
只有同时满足以下两点才问用户：
1. 缺口会显著改变执行路径
2. 缺口无法通过工具补齐

正确示例：
- 要发消息，但不知道发到哪个具体频道，且工具无法推断
- 要删生产数据，必须确认范围

错误示例：
- 配置文件明明能读，却问“config 在哪里？”
- Git 状态明明能看，却问“你现在在哪个分支？”

## 四类常见场景

### 1. 代码仓库任务
先做：
- `terminal`: `git status`, `git branch`, `git remote -v`
- `search_files`: 找相关模块
- `read_file`: 读入口文件/配置/测试

### 2. 排障任务
先做：
- `terminal`: 日志、进程、端口、测试命令
- `search_files`: 错误字符串
- `read_file`: 相关配置和出错代码

### 3. 网页交互任务
先做：
- `browser_navigate`
- `browser_snapshot`
- 必要时 `browser_console` / `browser_vision`

### 4. 研究/调研任务
先做：
- `session_search` 看历史上下文
- 本地资料检索
- 外部搜索/MCP 搜索
- 再整理证据链

## 完成前验证

在宣称“完成”前，至少做一个与任务直接相关的验证动作：

- 代码任务：看 `git status` / 跑测试 / 看输出
- 网页任务：刷新快照或截图再确认
- 数据任务：再查一遍结果
- 研究任务：核对来源和结论是否对应

## 一句话版本

> 能查就查，能证就证，能做就做；clarify 只留给真正改变路径且工具拿不到的信息。
