# Hermes 吸收日志

## 状态标签

- `candidate`：已识别，尚未改造
- `adapted`：已产出 Hermes 化文档
- `active`：已进入正式长期使用层
- `deferred`：暂缓推进
- `dropped`：明确放弃直接迁移

## 2026-04-27 第一轮初始化

### 已建立
- fork: `cjzhang2010/ai-collab-playbook`
- 本地仓库: `/home/jack/ai-collab-playbook`
- remotes:
  - `origin` -> 个人 fork
  - `upstream` -> 上游原仓
- 工作分支:
  - `main`：同步上游主线
  - `hermes-adapt`：做 Hermes 化吸收与新增
- 定时监控：`ai-collab-playbook-upstream-watch`

### 首批吸收判断

#### 1. proactive-explorer
- 结论：**高优先级吸收**
- 状态：`adapted`
- 原因：与 Hermes 的“行动优先、能查就查、少问用户”高度一致
- Hermes 化方向：改写为“工具优先级 + 何时允许 clarify + 如何结合 session_search / memory / browser / search”
- 已落地：
  - `hermes/skills-candidates/proactive-explorer-hermes.md`
  - `hermes/skills-candidates/proactive-explorer-hermes-skill.md`
- 备注：暂不视为最终正式 skill；更像“全局规则候选 + skill 草稿”，后续还要决定哪些内容应上收到 Hermes 总规则层

#### 2. prompt-polisher
- 结论：**高优先级吸收，但要改成交付导向版**
- 状态：`adapted`
- 原因：原版适合做 prompt 打磨中间层
- 风险：原版默认“先 preview 再执行”，与 Hermes 的“明显可执行时直接做”并不总一致
- Hermes 化方向：保留“清洗输入 / 提炼意图 / 找缺口”的前处理；把“必须等批准”改成“只有在执行范围会变化时才停”
- 已落地：
  - `hermes/skills-candidates/prompt-polisher-hermes.md`
  - `hermes/prompt-library/提示词优化器-hermes.md`

#### 3. skill-governance-loop
- 结论：**高优先级吸收**
- 状态：`adapted`
- 原因：你后续明显会持续扩技能、删技能、合并技能
- Hermes 化方向：作为治理 playbook，而不是直接强绑定某个 skills 生态
- 已落地：
  - `hermes/skills-candidates/skill-governance-loop-hermes.md`

#### 4. find-skills
- 结论：**中高优先级吸收**
- 状态：`adapted`
- 原因：适合作为“外部技能发现”工作流
- 风险：原版围绕 `npx skills` 生态，Hermes 不一定主用该 CLI
- Hermes 化方向：扩成“先本地已有能力，再外部 registry / GitHub 搜索”的双层发现流程
- 已落地：
  - `hermes/skills-candidates/find-skills-hermes.md`
- 备注：Hermes 版已故意改为“本地已有能力优先，再外部发现”；后续要继续补充理由和接口命名约定

#### 5. 一路畅行模式
- 结论：**值得作为 Hermes 协议约定单独保留**
- 状态：`candidate`
- 原因：非常契合你“不要反复问我，能持续干就持续干”的协作风格
- Hermes 化方向：固化为显式口令和执行边界说明

### 当前暂不直接迁移

#### session-recovery-codex
- 结论：**只借鉴思路，不直接迁移实现**
- 状态：`dropped`
- 原因：对 Codex session 目录与工具链绑定过强

### 下一轮建议
- 把 `proactive-explorer` 里应当“默认总是生效”的部分上收到 Hermes 总规则层
- 给 `prompt-library/` 增加索引和统一元数据头
- 继续从上游 `prompts/` 中抽取可复用模板进入 `prompt-library/`
- 统一 Hermes 能力/工具命名，避免候选稿中出现多套叫法
