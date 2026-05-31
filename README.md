# LRWiki

LRWiki 是一个给 Codex 使用的研究知识库模板。

你不需要先懂代码。最简单的用法是：把这个仓库下载到本地，用 Codex 打开文件夹，然后用自然语言说你想调研什么。

## 你可以用它做什么

- 联网调研一个主题
- 保存网页资料、来源和证据
- 把有价值的信息沉淀成知识库
- 生成 Markdown 报告、示意图、海报、PPT、数据集或展示网页
- 后续调研时复用之前积累的知识
- 定期整理过时、冲突或重复的信息

## 最简单开始

### 方式一：下载 ZIP

1. 打开 GitHub 页面。
2. 点击 `Code`。
3. 选择 `Download ZIP`。
4. 解压到本地。
5. 用 Codex 打开这个文件夹。

### 方式二：用 Git

```bash
git clone https://github.com/lonelyreader/lrwiki.git
cd lrwiki
```

然后用 Codex 打开 `lrwiki` 文件夹。

## 第一条 Prompt

打开 Codex 后，直接输入：

```txt
请读取 AGENTS.md、README.md、FIRST-PROMPT.md 和 docs/START-HERE.md。

我要调研一个主题：<写你的主题>。

请创建 work package，制定计划，联网调研，保存来源和证据，把稳定知识落入知识库，并按需要生成 Markdown、示意图、海报、PPT、数据集或展示网页。
```

把 `<写你的主题>` 换成你自己的需求。

例如：

```txt
我要调研中国新一线城市的核心数据，并做一个展示城市潜力的网页。
```

## Codex 会怎么整理文件

你只需要描述目标。Codex 会负责分类：

```txt
work/          每次任务的计划、过程、QA 和交付记录
inbox/         临时抓取和等待整理的资料
knowledge/     已整理、可复用的知识
sources/       来源登记
entities/      人物、公司、城市、概念等实体
data/          原始数据、清洗数据、派生数据、网页数据包
content/       知识库页面和事实条目
deliverables/  报告、PPT、海报、图表、网页等交付物
maintenance/   过时信息、冲突信息和重复内容的整理记录
```

## 重要提醒

这个公开仓库是模板，不应该直接提交你的真实调研资料。

如果你要长期使用，建议复制一份作为自己的私人仓库。真实数据、调研记录和交付物放在私人仓库里；这个公开仓库只保留通用框架。

## 示例

`examples/city-potential-demo/` 里有一个小示例，用来展示主题、数据、页面和可视化规格可以怎么组织。

## 下一步

从 `FIRST-PROMPT.md` 开始。你只要告诉 Codex 你想研究什么。
