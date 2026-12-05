# visualization-innovation

<!-- techdou-show:begin -->

[English](README.en.md)

![Visualization Innovation 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

围绕科研分析问题重设计图表，提出新视图、交互或联动方案。每个方案都要说清读者怎么读、从图中多获得了什么，以及怎么验证这项变化。

先对照原图或常规做法，记录保留的内容、改动、收益和代价。区分读取已有查询结果、模拟和真正重新计算。讨论新颖性时写清适用范围，引用前回查一手来源。

## 触发场景

- 以一张参考图表为起点，记录保留的设计、改动、分析收益和代价。
- 提出新视图或新图表类型，明确视觉编码和读图规则，并列出对照方案。
- 从熟悉形式的扩展、已有机制的重组和探索性方案三个方向提出候选。
- 设计交互与联动视图，写明需要测试的跨视图映射。
- 组织多面板布局，明确每个面板承担的证据角色和依赖。
- 核查已有工作，给出范围明确的发表新颖性判断。

加载 [SKILL.md](SKILL.md) 后，可直接交给 Agent 一项具体任务。

## 目录结构

```
SKILL.md                  # 入口：路由表 + 执行流程 + 护栏
references/               # 按任务加载的方法论文档（反模式、评估量表、先例检索等）
assets/                   # 候选卡 / 设计简报 / 联动契约模板
scripts/                  # 见下
agents/openai.yaml        # agent 平台元信息
```

## 脚本

脚本使用 Python 3。运行结构校验脚本 `validate_skill.py` 时还需要 PyYAML。

```bash
python scripts/scaffold_innovation_brief.py --help   # 拷贝设计简报模板
python scripts/score_candidates.py --help            # 候选方案诊断分流（gate 制，不做自动排名）
python scripts/validate_skill.py <skill_dir>         # skill 结构校验
python scripts/package_skill.py --help               # 打包导出
```

## 安装

```bash
git clone https://github.com/techdou-cli/visualization-innovation.git ~/.agents/skills/visualization-innovation
```

也可将发布的 ZIP 解压到 `~/.agents/skills/`。安装后重启 Agent 会话。

## 配套技能

与 [research-visual-analytics](https://github.com/techdou-cli/research-visual-analytics) 配合时，本技能负责提出新机制，对方负责编码正确性与证据审查。两者可独立使用，也可用同一套联动契约交接。

## 文档与模板

- [设计流程与约束](SKILL.md)
- [先例检索与新颖性判断](references/prior-art-and-novelty.md)
- [候选方案评估](references/candidate-evaluation-rubric.md)
- [设计简报模板](assets/innovation-brief-template.md)
- [候选方案卡片](assets/candidate-card-template.md)
- [视觉叙事模板](assets/story-board-template.md)
- [联动契约模板](assets/coordination-contract-template.json)

## 许可证

[MIT](LICENSE.txt)。
