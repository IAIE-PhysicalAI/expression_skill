# 来源与融合取舍

## 主干

以本机安装的 `chinese-expression` 与 `chinese-expression-review` 3.1.1 为主要依据，继承“想法驱动、信息支撑”、组织与支撑分开检查、修改后实际回读、保留条件和作者立场、默认单 agent 的原则。原许可声明保留在 `licenses/chinese-expression.LICENSE` 与 `licenses/chinese-expression-review.LICENSE`。

## 新加入技能的吸收方式

- [Humanizer](https://github.com/blader/humanizer)：识别假对比、重复收尾和借权威拔高；保留作者声音。编辑清单改写为中文语境下的上下文判断。
- [Humanizer-zh](https://github.com/op7418/Humanizer-zh)：保护事实与确定程度；正常文字可不改，中文句式不按命中次数替换。
- [Stop Slop](https://github.com/hardikpandya/stop-slop)：直接表达、具体动作、删除无内容铺垫。没有沿用“一律删副词”等绝对规则。
- [No AI Slop](https://github.com/petergyang/no-ai-slop)：最小有效修改、保留有个性的粗糙处，以及检查与编辑的边界。新写任务不继承索取初稿的前提。
- [Unslop](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md)：参考简洁、直接和机制清楚的方向。未复制该技能正文、编号或词表；没有将其未知许可内容作为 MIT 文件重新分发。
- [Avoid AI Writing](https://github.com/conorbronsdon/avoid-ai-writing)：区分只查、改稿及结构检查，保护原文内容，区分机械校验与语义判断。不引入英语检测器或其分数，不重复打包插件入口。
- [Writing Shape](https://github.com/mattpocock/skills/tree/main/skills/in-progress/writing-shape)：按读者理解顺序组织、概念先引入后依赖、每段具有具体作用。逐段协作改为用户需要时启用，不强制所有文章选择开头。
- [Sepia](https://github.com/Nanako0129/sepia)：按任务类型选择规则、先组织后表面修辞、中文校准、检查不修改和风格改后保真。不继承未经本项目验证的效果数字或模型检测结论。
- [说人话](https://github.com/MrGeDiao/shuorenhua)：最小编辑、保留责任主体和独立含义、引文及代码保护、只标问题不交替换全文。

## Writing DNA 的边界

[Writing DNA](https://github.com/larashero3-dotcom/writing-dna-skill) 下载版本采用 PolyForm Noncommercial 1.0.0。此仓库只说明对比后的设计取舍，不复制、改编或分发其正文、模板、脚本、子技能与具体流程。`voice.md` 独立描述一般的样本风格学习，允许有限样本支持有限调整，不宣称移植了该项目的完整蒸馏能力。

## 版本记录

`upstream-snapshots.json` 记录本次参考的下载提交与基础文件校验值。记录用于追溯，不代表上游认可本项目或本项目已经证明优于上游。参考内容的整合、改写和取舍由 LEE 的项目负责。


独立安装包的 LICENSE 文件附有相关许可全文；仓库根目录另保留分项来源声明。
