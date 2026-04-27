# Hermes 适配层

这个目录不是上游 `ai-collab-playbook` 的原样镜像，而是面向 **Hermes Agent** 的吸收层。

目标：
- 跟踪上游 playbook 的可复用思想
- 把可迁移内容拆成 **policy / skill / prompt / workflow** 四层
- 明确哪些内容适合直接迁移，哪些只适合参考
- 形成一套可以持续新增、持续裁剪、持续同步的本地治理结构

> 说明：当前已落地的是 `policy-deltas/`、`skills-candidates/`、`prompt-library/` 三层；`workflow` 仍先记录在候选文档与 adoption log 中，暂未独立建目录。

## 目录说明

- `policy-deltas/`
  - 记录上游 `AGENTS.md` / `CLAUDE.md` 中值得吸收的差异规则
- `skills-candidates/`
  - 记录候选 skill 的 Hermes 化改造稿，不直接假设原 skill 可照搬
- `prompt-library/`
  - 保存可复用 prompt 模板及其 Hermes 使用注意事项
- `prompt-library/README.md`
  - prompt 总索引：按场景、交互方式、是否适合直接执行来导航
- `adoption-log.md`
  - 记录每一轮吸收、判断、保留、放弃的理由

## 当前已有资产

### policy
- `policy-deltas/agents-delta.md`

### skills / workflow 候选
- `skills-candidates/proactive-explorer-hermes.md`
- `skills-candidates/proactive-explorer-hermes-skill.md`
- `skills-candidates/prompt-polisher-hermes.md`
- `skills-candidates/skill-governance-loop-hermes.md`
- `skills-candidates/find-skills-hermes.md`

### prompts
- `prompt-library/提示词优化器-hermes.md`
- `prompt-library/论文精读-hermes.md`
- `prompt-library/概念解释器-hermes.md`
- `prompt-library/视频时间戳总结-hermes.md`

## 使用原则

1. 不整仓照搬，只做分层吸收。
2. 优先迁移高复用、低生态绑定内容。
3. 对强平台绑定内容，只迁移思想，不迁移实现。
4. 每次上游更新，先进入 `adoption-log.md` 做判断，再决定是否改代码/改 skill。

## 当前首批对象

1. `proactive-explorer`
2. `prompt-polisher`
3. `skill-governance-loop`
4. `find-skills`
5. `AGENTS.md` 中的“一路畅行模式 / 尝试上限 / 结果验证 / 主动探索”
