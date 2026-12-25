# LEE 增强版改动说明

这次调整集中在写作前的提问和写作后的复核。先看[改动对照](#主动拟纲改了什么)，再查[写作入口末尾的 LEE 增强模块](skills/chinese-expression/SKILL.md)、[交互式准备](skills/chinese-expression/references/交互式准备.md)和[增强规则复核](skills/chinese-expression/references/增强规则复核.md)。

基础包包含 chinese-expression 写作入口与 chinese-expression-review 验收入口。原七阶段、组织与支撑检查、默认单 agent 及严格校验模式继续作为执行框架。扩展版本为 1.2.0，两个入口的基础版本字段仍为 3.1.1。

## 具体改在哪里

- [写作 SKILL.md](skills/chinese-expression/SKILL.md) 在原文末尾追加“LEE 增强模块”一节，说明各阶段加载哪些新增规则。
- [交互式准备.md](skills/chinese-expression/references/交互式准备.md) 接入准备第一至三步，收集写作方式、大纲调整和分节内容要求。
- [段落推进与概念引入.md](skills/chinese-expression/references/段落推进与概念引入.md) 补充准备及第五步，要求先交代理解前提，再展开依赖它的内容。
- [自然表达增强.md](skills/chinese-expression/references/自然表达增强.md) 补充第五步，对铺垫、假对比、重复收尾和机械节奏作上下文判断。
- [增强规则复核.md](skills/chinese-expression/references/增强规则复核.md) 随第六步和修改后复验，核对交互选择是否落实，以及编辑对原意的影响。
- [作者声音与样本.md](skills/chinese-expression/references/作者声音与样本.md) 补充第七步，通过实际样本学习语气和节奏，约束样本事实与经历的使用。
- [融合来源.md](skills/chinese-expression/references/融合来源.md) 说明参考项目、吸收方式和许可边界。

## 主动拟纲改了什么

| 场景 | 原有做法 | 本次调整 |
| --- | --- | --- |
| 新写或根据资料成稿 | 确认大纲后再收集分节内容 | 主动展示编号简纲，方向明确时同一轮收集顺序、详略和指定内容 |
| 首次整篇润色 | 提取原稿结构，请作者判断是否调整 | 同时列出建议改动、原因和保留项，作者可选“按建议改”或“保留结构，只润色表达” |
| 写前澄清 | 主要区分初稿和新写 | 读者、用途、材料边界会改变方向时先澄清，配图偏好随这轮或简纲一起问 |
| 调整章节 | 按更新后的编号收集实例 | 先按展示时的编号和主题归属材料，再调序，验收时核对正文落点 |
| 续修和补证 | 沿用已答事项 | 只追问新的关键取舍，如缺少指定实测记录、字数与必留内容冲突 |

例如，作者看到“01 工单场景、02 接口示例、03 方案比较”，可以一次回复“把 02 提到开头，02 用退款审核举例，03 保留原表”。改完后，退款审核示例应随接口说明一起出现在开头。后续只改措辞时沿用这些安排。

宿主支持交互式提问时使用选项和自由回答栏，其他环境在聊天里按编号回复。直接说“按此写”即可采用已展示的安排。只选“我来调整”但未填写时，助手会追问具体改法。取消、超时和未提交都保留待答状态。

### 如何试用

配套安装后用同一模型、原稿和材料，分别在新会话试用本次提交和修改前的 `a024193`。记录首次展示、提问轮数、重复问题、内容落点和返工次数。

| 试用请求或操作 | 观察结果 |
| --- | --- |
| “给新同事写一篇工单分流教程，纯文字，依据以下材料。” | 直接展示简纲，已给出的读者、用途和配图偏好无需再填。 |
| “润色这篇初稿。”并附全文 | 先看原稿结构和建议，选择保留结构后检查实际改稿。 |
| 同时调序和指定案例，再要求删除该案例 | 核对原编号对应的主题、大纲末尾需求与最新正文是否同步。 |
| 限定资料只含假设场景，却要求加入真实测试结果 | 助手说明缺口，验收时区分假设示例与实际记录。 |
| “直接写”“只改第二段”“只检查逻辑”“先给大纲” | 分别直接成稿、局部修改、只读检查、停在大纲。 |
| 只选调整、取消提问、切换到无表单环境 | 分别检查针对性追问、等待答复和聊天回退。 |

## 历史改动与基础文件

此前 [PR #4](https://github.com/IAIE-PhysicalAI/expression_skill/pull/4) 恢复了 3.1.1 的写作与验收配套文件，并将 LEE 规则接入原有阶段。

[baseline-manifest.json](baseline-manifest.json) 记录 20 个基础文件及校验方式。以该基础包为参照，写作 SKILL.md 保留原文前缀并追加内容，其余原文件按原文保留。

## 安装与调用

将 skills/chinese-expression 和 skills/chinese-expression-review 两个完整目录配套安装到技能目录的同一层级，带上 references/shared、LICENSE 及写作目录的 THIRD_PARTY_NOTICES.md。

```text
使用 $chinese-expression 润色这份初稿，保留我的立场和数据。
```

```text
使用 $chinese-expression 根据这些材料给新同事写一篇产品介绍。
```

```text
使用 $chinese-expression-review 只检查稿件的逻辑与依据。
```

## 验证范围

已在 LEE 项目完成 20 个基础文件或原文前缀的保持检查、两个入口的格式校验和本地引用完整性检查。行为案例仍需实际模型执行，当前未完成系统性的写作效果对照实验。

第三方许可全文随写作目录的 [THIRD_PARTY_NOTICES.md](skills/chinese-expression/THIRD_PARTY_NOTICES.md) 提供。

## 贡献分支与 PR

后续修改维护在 LTLXltlx/expression_skill 的 lee/add-expression 分支。向 IAIE-PhysicalAI/expression_skill 发起 PR 时，base 选择 li_fengchi。
