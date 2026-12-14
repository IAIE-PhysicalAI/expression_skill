# LEE 增强版改动说明

本次贡献在语言表达 3.1.1 的结构上增加交互与表达规则。阅读改动建议从写作入口文末的“LEE 增强模块”开始，再按阶段查看新增参考文件。[写作入口](skills/chinese-expression/SKILL.md)

基础包包含 chinese-expression 写作入口与 chinese-expression-review 验收入口。原七阶段、组织与支撑检查、默认单 agent 及严格校验模式继续作为执行框架。扩展版本为 1.2.0，两个入口的基础版本字段仍为 3.1.1。

## 具体改在哪里

- [写作 SKILL.md](skills/chinese-expression/SKILL.md) 在原文末尾追加“LEE 增强模块”一节，说明各阶段加载哪些新增规则。
- [交互式准备.md](skills/chinese-expression/references/交互式准备.md) 接入准备第一至三步，收集写作方式、大纲调整和分节内容要求。
- [段落推进与概念引入.md](skills/chinese-expression/references/段落推进与概念引入.md) 补充准备及第五步，要求先交代理解前提，再展开依赖它的内容。
- [自然表达增强.md](skills/chinese-expression/references/自然表达增强.md) 补充第五步，对铺垫、假对比、重复收尾和机械节奏作上下文判断。
- [增强规则复核.md](skills/chinese-expression/references/增强规则复核.md) 随第六步和修改后复验，核对交互选择是否落实，以及编辑对原意的影响。
- [作者声音与样本.md](skills/chinese-expression/references/作者声音与样本.md) 补充第七步，通过实际样本学习语气和节奏，约束样本事实与经历的使用。
- [融合来源.md](skills/chinese-expression/references/融合来源.md) 说明参考项目、吸收方式和许可边界。

## 使用时新增的三步交互

1. 读取用户消息、附件及已有稿件，判断有无初稿，明确基于初稿润色还是由 agent 新写。意图已明确时沿用。
2. 展示现有或拟定的大纲，询问是否调整，并接收用户填写的调整内容。
3. 按当前大纲编号，询问各部分是否加入指定实例、材料或观点，支持在回答栏一次填写多个部分。

宿主提供可用的交互式提问工具时，呈现选项及自由文本回答栏。缺少该工具时，在聊天中收集相同信息。依赖回复的后续步骤等待用户提交。用户明确要求直接写时可以跳过相应询问。仅检查、解释文意或修改技能规则时直接处理该请求。

这些交互落实到原有准备阶段的大纲与有效用户需求，后续继续执行补充信息、内容编辑、验收、风格调整及复验。

## 本次提交包含的基础恢复

此前贡献加入了独立的 lee-expression 入口。本次修正移除该入口，恢复 3.1.1 的写作与验收配套文件。目标分支原有写作文件来自较早版本，因此文件差异也包含基础文件恢复。

[baseline-manifest.json](baseline-manifest.json) 记录 20 个基础文件及校验方式。以该基础包为参照，写作 SKILL.md 保留原文前缀并追加内容，其余原文件按原文保留。

## 安装与调用

将 skills/chinese-expression 和 skills/chinese-expression-review 两个完整目录配套安装到技能目录的同一层级，带上 references/shared、LICENSE 及写作目录的 THIRD_PARTY_NOTICES.md。

```text
使用 $chinese-expression 润色这份初稿，保留我的立场和数据。
```

```text
使用 $chinese-expression 根据材料写一篇介绍，先确认大纲与分节内容。
```

```text
使用 $chinese-expression-review 只检查稿件的逻辑与依据。
```

## 验证范围

已在 LEE 项目完成 20 个基础文件或原文前缀的保持检查、两个入口的格式校验和本地引用完整性检查。行为案例仍需实际模型执行，当前未完成系统性的写作效果对照实验。

第三方许可全文随写作目录的 [THIRD_PARTY_NOTICES.md](skills/chinese-expression/THIRD_PARTY_NOTICES.md) 提供。

## 贡献分支与 PR

后续修改维护在 LTLXltlx/expression_skill 的 lee/add-expression 分支。向 IAIE-PhysicalAI/expression_skill 发起 PR 时，base 选择 li_fengchi。[本次 PR #4](https://github.com/IAIE-PhysicalAI/expression_skill/pull/4)
