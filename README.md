# Academic Writing

面向英文科研论文的写作与编辑技能，支持润色、精简、学术翻译、分章节修改和诊断反馈。编辑时保留原文的技术术语、实验数据与论断强度，区分相关性与因果关系。

## 下载

打开 [academic-writing-plugin-v1.0.2.zip](./academic-writing-plugin-v1.0.2.zip)，在 GitHub 文件页点击 **Download raw file** 下载原包。

## 安装

### ChatGPT 网页版

1. 在支持上传插件的工作区中，打开 **Admin console → Plugins → Add → Upload plugin**。
2. 选择下载好的 ZIP 原包。上传成功且插件可用后，在对话中通过 `@Academic Writing` 选择插件。

上传入口取决于工作区和账号权限。详见 [ChatGPT 插件上传说明](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)。

### Codex 本地技能

1. 解压 ZIP，将 `skills/academic-writing/` 整个目录复制到项目的 `.agents/skills/`，或复制到用户目录下的 `~/.agents/skills/` 以便在多个项目中使用。
2. 确认目标目录中存在 `academic-writing/SKILL.md` 和 `academic-writing/references/`。在 Codex 中可通过 `$academic-writing` 指定该技能。

目录位置见 [OpenAI 开发者文档](https://developers.openai.com/api/reference/cli)。

## 功能与使用示例

使用时附上原文，并按需说明论文章节、目标会议或期刊、字数限制以及要保留的术语。

| 模式 | 示例请求 |
| --- | --- |
| 英文润色 | 轻度润色这段 Methods，只改语法、标点和时态。 |
| 精简与拆句 | 按 CVPR 论文风格将这段摘要缩到 120 词以内，保留 `vision-language-action model` 和所有实验数据。 |
| 学术翻译 | 将这段中文实验设置译成英文，保持变量名、单位和术语一致。 |
| 章节修改 | 调整 Introduction 的段落顺序，使研究背景、现有方法的局限和本文贡献更清楚。 |
| 写作诊断 | 请只给修改建议，指出这段 Discussion 的逻辑跳跃和证据不足之处。 |

润色、精简、翻译和章节修改通常返回修订稿及关键修改说明。要求压缩篇幅时，可同时查看修改前后的词数与压缩比例。诊断模式提供逐项反馈和修改方向。

## 包内文件

| 路径 | 用途 |
| --- | --- |
| `.codex-plugin/plugin.json` | 插件元数据和技能目录配置 |
| `skills/academic-writing/SKILL.md` | 模式选择、编辑流程和输出格式 |
| `skills/academic-writing/references/` | 时态与语态、论文章节结构、语言精简和编辑检查清单 |
| `assets/academic-writing.svg` | 插件图标 |

写作方法参考华中科技大学博士生学术英语写作课程，涵盖论文叙事结构、引言的 CARS 模型和句间衔接。
