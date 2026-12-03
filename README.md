# AI Learning Step by Step｜AI 实战学习路线

从使用 AI 编程工具，到理解智能体、选择产品方向，再到用 GitHub 管理自己的项目。这里是可按需阅读的 HTML 课程和 Markdown 指南，不是需要安装的应用。

[English guide](#english)

## 从哪里开始

| 你想做什么 | 先打开 | 延伸阅读 |
| --- | --- | --- |
| 第一次用 Claude Code | [交互课程](01-claude-code/index.html) | [使用指南](01-claude-code/Claude_Code使用指南.md)、[功能更新笔记](01-claude-code/Claude最新功能.md) |
| 学习智能体与工作流 | [AI Agents 课程](02-ai-agents/index.html) | [Hermes Agent 指南](02-ai-agents/hermes-agent-guide.html)、[Managed Agents 教程](02-ai-agents/managed-agents-tutorial.html) |
| 评估一人 AI 产品方向 | [创业机会与产品地图](03-ai-startup/solo-ai-startup-opportunities.html) | [AI 工程实践指南](03-ai-startup/AI_Platforms_Complete_Guide.html) |
| 从想法做出项目 | [Vibe Coding 新手工具桌面](04-vibe-coding/vibe-coding-tools.html) | [GitHub 学习作战地图](04-vibe-coding/GitHub学习作战地图.html) |

Markdown 可在 GitHub 上直接阅读。HTML 链接用于定位文件；要使用交互功能，请用 GitHub 的 **Code → Download ZIP** 下载并解压整个仓库，或克隆后用浏览器打开对应的 HTML。阅读不需要构建或启动后端；部分页面加载外部资源，因此不保证完全离线。教程里实际安装工具、调用服务或执行命令是另一步，先核对当前版本和权限再操作，不要在示例中填真实凭证。

如果本地浏览器限制页面资源，从解压后的仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，访问 [第一课本地预览](http://127.0.0.1:8000/01-claude-code/)。用完按 `Ctrl+C` 停止。

## 目录结构

```text
.
├── 01-claude-code/   # Claude Code 交互课程（index.html）与两份 Markdown 指南
├── 02-ai-agents/     # AI Agents 交互课程、Hermes Agent 指南、Managed Agents 教程
├── 03-ai-startup/    # 一人 AI 创业机会地图、AI 工程实践指南（单文件 HTML）
├── 04-vibe-coding/   # Vibe Coding 工具桌面、GitHub 学习作战地图（单文件 HTML）
├── .github/          # Issue / PR 模板和 Repository Hygiene 工作流
├── SECURITY.md
└── LICENSE           # MIT
```

`01-claude-code/` 和 `02-ai-agents/` 里的 `index.html` 是已经组装好的成品，`styles.css` 和 `main.js` 是它们引用的样式和脚本。同目录的 `_base.html`、`_footer.html`、`build.sh` 是早期的组装工具。

## 外部资源与数据

页面不使用 localStorage、sessionStorage 或 fetch，不保存你的阅读数据。以下页面会联网加载资源：

| 页面 | 外部资源 | 断网时 |
| --- | --- | --- |
| `01-claude-code/index.html`、`02-ai-agents/index.html` | Google Fonts | 改用系统字体 |
| `02-ai-agents/hermes-agent-guide.html` | jsDelivr 上的 Mermaid 11.4.1 | 流程图不显示 |
| `02-ai-agents/managed-agents-tutorial.html` | Google Fonts、cdnjs 上的 highlight.js 11.9.0 | 代码没有语法高亮 |

`03-ai-startup/` 和 `04-vibe-coding/` 的四个页面不加载外部脚本、样式或字体。

## 维护

`build.sh` 目前不能用：它要读的 `modules/` 源码目录不在仓库里，运行后会用缺内容的页面覆盖现有的 `index.html`。不要运行它，请直接编辑 `index.html`。

更新课程时，在浏览器打开改过的页面，检查章节导航、相对链接和手机宽度下的显示。仓库的 Hygiene 工作流是基础检查，不能替代课程实测。问题或改进建议可通过 GitHub Issues 提交；安全问题见[安全政策](SECURITY.md)。许可证见 [MIT](LICENSE)。

## 已知限制

- 仓库没有自动化测试。Hygiene 工作流只检查 README、SECURITY.md、许可证是否存在，以及有没有误提交 `.env`、私钥等文件。
- 课程内容写于特定时间点，工具版本、命令和价格可能已经变化，按官方文档核对后再操作。
- 部分页面依赖上表的 CDN，完全离线时显示不完整。

## English

This is a collection of HTML courses and Markdown guides, not an app to install. The entry points below organize the material by goal; language coverage varies by resource.

- **Use an AI coding tool:** start with the [Claude Code course](01-claude-code/index.html) or its [Markdown reference](01-claude-code/Claude_Code使用指南.md).
- **Learn agents and workflows:** open the [AI Agents course](02-ai-agents/index.html), then explore [Hermes](02-ai-agents/hermes-agent-guide.html) or [Managed Agents](02-ai-agents/managed-agents-tutorial.html).
- **Choose a product direction:** read the [solo AI product map](03-ai-startup/solo-ai-startup-opportunities.html) and [AI engineering guide](03-ai-startup/AI_Platforms_Complete_Guide.html).
- **Start building:** try the [vibe coding tool guide](04-vibe-coding/vibe-coding-tools.html) and follow the [GitHub learning map](04-vibe-coding/GitHub学习作战地图.html).

Read Markdown on GitHub. To use an HTML page interactively, download and extract the repository from **Code → Download ZIP**, or clone it and open the file in your browser. Reading needs no build or backend; some pages fetch external assets. If your browser blocks local resources, run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository root and preview at `http://127.0.0.1:8000/01-claude-code/`. Stop the server with `Ctrl+C`. Check current versions and permissions before running tutorial commands, and keep credentials out of examples.

External assets: the two course `index.html` pages load Google Fonts, `hermes-agent-guide.html` loads Mermaid from jsDelivr, and `managed-agents-tutorial.html` loads Google Fonts and highlight.js from cdnjs. No page uses localStorage, sessionStorage or fetch. Do not run the `build.sh` scripts: the `modules/` source folder is not in the repository, so they overwrite the built `index.html` with an incomplete page. Edit `index.html` directly. There are no automated tests; the Hygiene workflow only checks for required files and committed secrets. Licensed under [MIT](LICENSE).
