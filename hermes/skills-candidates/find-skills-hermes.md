# find-skills → Hermes 改造草稿

## 原 skill 定位
帮助用户发现外部技能生态中的现成 skill。

## 为什么值得吸收
- 适合把“外部现成资产”纳入你的 Hermes 工作流
- 对后续扩展研究、文档、图谱、自动化能力有帮助

## 原版不足
- 把 `npx skills` registry 放在绝对中心
- 对 Hermes 自带 skills 体系覆盖不足

## 设计取舍说明
- 这里是 **有意** 改成“本地优先，再外部发现”
- 理由：Hermes 自己已经有持续积累的 skills、session history、memory 与项目内工作流，很多问题先复用本地资产更省上下文、更贴近当前环境
- 因此它不是对上游原版的否定，而是面向 Hermes 的特化分支

## Hermes 版建议流程
1. **先查本地已有 skill**
   - 本地技能目录/索引能力
   - 单个 skill 查看能力
2. **再查会话历史**
   - 会话历史检索能力：看以前是否已经解决过同类问题
3. **再查外部生态**
   - skills registry / GitHub / MCP / 专用仓库
4. **最后做决策**
   - 直接用现有 skill
   - 安装外部 skill
   - 改造外部 skill
   - 自建新 skill

## 适合你的实际场景
- 查有没有成熟的 OEM 调研 skill
- 查有没有现成的浏览器 QA / 图谱清洗 / 供应商研究 workflow
- 从外部仓库吸收单点能力，再二次改造成你自己的 Hermes 资产
