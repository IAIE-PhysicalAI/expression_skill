# LEE的skill：语言表达增量增强版

以 chinese-expression 3.1.1 为基础，保留原版基础结构、写作入口 chinese-expression 和验收入口 chinese-expression-review。扩展版本为 1.2.0；原版 metadata.version 保留 3.1.1。

原版七阶段、大纲与同一工作稿、默认单 agent／严格校验模式、组织和逐句支撑验收、回退与复验均继续执行。原参考文件不重写，写作 SKILL.md 仅在原文后追加模块读取规则。

## references 新增模块

- [交互式准备.md](skills/chinese-expression/references/交互式准备.md) 在动笔前展示简纲或原稿调整建议，合并收集结构与分节要求。续修时沿用答复，遇到新的关键取舍再问。[改动对照与试用方法](README_LEE.md#主动拟纲改了什么)
- 自然表达增强.md：补充第五步的铺垫、假对比、重复收尾和机械节奏检查。
- 段落推进与概念引入.md：补充原有大纲、段落作用和读者理解顺序要求。
- 作者声音与样本.md：补充第七步的样本学习、适用边界与作者声音保护。
- 增强规则复核.md：随原验收和修改后复验检查新增规则的实际影响。
- 融合来源.md：记录来源与许可边界。

这些模块位于 skills/chinese-expression/references，按本轮阶段加载。宿主有交互式提问工具时呈现选项和自由回答栏，否则在聊天询问。已回答的内容不重复问，用户明确要求直接写可跳过相关交互；技能不能保证宿主提供弹窗。

## 安装与调用

配套安装 skills/chinese-expression 和 skills/chinese-expression-review，保留各自 references/shared 与 LICENSE，以及写作目录的 THIRD_PARTY_NOTICES.md。先备份已有安装的定制内容。

```text
使用 $chinese-expression 完成这次写作或润色。
```

```text
使用 $chinese-expression-review 只检查稿件，不改正文。
```

## 验证与协作

baseline-manifest.json 记录原版文件的校验值。原文件及写作入口前缀保持检查已在 LEE 项目运行；本分支保留 baseline-manifest.json 供核对。尚未完成独立模型效果评测。

来源见 [融合来源](skills/chinese-expression/references/融合来源.md)，许可见 [配套许可](skills/chinese-expression/THIRD_PARTY_NOTICES.md)。Writing DNA 的非商业许可正文、模板和流程没有复制进本项目。

后续改动维护在自己的 lee/add-expression 分支，向 IAIE-PhysicalAI/expression_skill 提 PR 时目标选 li_fengchi。
