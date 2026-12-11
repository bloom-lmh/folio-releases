<div align="center">

<img src="./assets/app-icon.svg" width="76" height="76" alt="Folio · 墨页" />

# Folio · 墨页

**生而取代 Typora 的下一代本地 Markdown 写作空间**

*原生本地 `.md` · 桌面级美学 · 小墨 AI 深度协同 · Snipaste 风格图片标注 · 内置 Git 版本同步*

<p>
  <a href="https://github.com/bloom-lmh/folio-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/bloom-lmh/folio-releases?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=789772&style=for-the-badge" alt="Latest Release" />
  </a>
  <a href="https://github.com/bloom-lmh/folio-releases/releases/latest">
    <img src="https://img.shields.io/badge/Windows-NSIS%20%2F%20%E4%BE%BF%E6%90%BA%E7%89%88-2f6f9f?style=for-the-badge&logo=windows" alt="Windows" />
  </a>
  <a href="https://github.com/bloom-lmh/folio-releases/releases/latest">
    <img src="https://img.shields.io/badge/macOS-Apple%20Silicon%20%2F%20Intel-3a3f47?style=for-the-badge&logo=apple" alt="macOS" />
  </a>
  <img src="https://img.shields.io/badge/Local--First-100%25%20%E6%A0%87%E5%87%86%20Markdown-789772?style=for-the-badge" alt="Local First" />
</p>

<p>
  <a href="https://github.com/bloom-lmh/folio-releases/releases/latest"><strong>立即下载体验</strong></a> ·
  <a href="#-为什么选择-folio-替代-typora">对比 Typora</a> ·
  <a href="#-核心功能一览">核心功能</a> ·
  <a href="#-安装与自动更新">安装说明</a> ·
  <a href="https://github.com/bloom-lmh/folio-releases/issues">问题与建议</a>
</p>

<br />

<img src="./assets/01-hero-workspace.png" alt="Folio 墨页 · 夜航暗色主界面与青花瓷全景头图" width="100%" />

</div>

---

## ✨ 为什么选择 Folio 替代 Typora？

我们喜欢 Typora 的纯净与实时预览，但今天的写作早已不只是“打开一个单文件敲字”——你需要**真正属于自己的本地文件夹与知识库**，需要**写图配注不用来回切软件**，需要**懂整篇文章的 AI 搭档**，需要**一键 Git 备份**，更希望每天面对的写作界面**像一件打磨过的桌面艺术品**。

**Folio · 墨页** 基于 **Tauri 2 + ElfUI + Tiptap** 原生构建，安装包小巧轻盈、冷启动极快，彻底坚持 **Local-First（本地优先）**：你的每一篇文章都是标准的 `.md` 文件，绝不锁死数据格式。

| 体验维度 | Typora | **Folio · 墨页** |
| :--- | :--- | :--- |
| **文档组织方式** | 单文件窗口为主，缺少现代多标签与分栏 | **原生本地文件夹树 + 多标签页 + 多栏分屏 + 双向同步块** |
| **写作界面美学** | 基础静态 CSS 主题 | **4 套高定主题 + 全景标题头图 + 藏书票插画页脚 + 标题自动编号** |
| **编辑与源码切换** | 实时预览 / 源码模式 | **现代块式编辑 + 表格悬浮边框快捷增删行列 + 一键源码互切** |
| **AI 写作协同** | 需第三方外挂折腾 | **内置「小墨 AI」**：多会话归档、创作模式流式落笔、划词改写、CLI 接管 |
| **图片处理与图床** | 依赖外部 PicGo，无标注能力 | **内置 Snipaste × WPS 风格图片标注器 + 腾讯云 COS 等多图床直传** |
| **版本控制** | 无内置支持 | **内置精致居中双栏 Git 面板 + 侧栏未提交徽章 + AI 自动写 Commit** |
| **扩展与自动化** | 仅支持有限样式注入 | **离线插件内核 + 主题包 + 文章组件库 + 66 条命令 Folio CLI** |
| **升级与跨平台** | 付费授权 | **免费使用 · Windows & macOS 双端内置签名自动更新** |

---

## 🎯 核心功能一览

### 1. 所见即所得的东方美学：夜航与宣纸双境切换

告别千篇一律的“AI 塑料感”工具界面。Folio 内置 **宣纸、夜航、石墨、冷灰** 四套克制耐看的主题预设，搭配自定义 **顶部全景头图（青花瓷 / 青龙山川 / 青绿长卷等）** 与 **藏书票插画页脚**，并支持全自动多级标题编号、实时右侧大纲、专注模式与多文档分栏对照写作。

- **夜间沉浸（夜航 + 青花瓷全景头图）**：深松烟石板暗色，对比度柔和，长时间夜写不刺眼（见顶部主图）。
- **日间静读（宣纸 + 青龙山川头图）**：低反光米灰纸面与雅致排版，宛如摊开一卷真正的好纸：

<img src="./assets/02-paper-theme.png" alt="Folio 宣纸浅色主题与青龙山川全景头图" width="100%" />

---

### 2. 小墨 AI：不止是聊天框，而是直接帮你写文章的搭档

Folio 内置 **小墨 AI**，原生接入 DeepSeek、OpenAI、Anthropic、通义千问、智谱、Kimi 以及本机 **Ollama**，密钥加密保存在本地：

- **三态协同模式**：
  - **问答模式**：基于当前文章或整个工作区精准问答，支持一键复制标准 Markdown 或插入正文；
  - **创作模式**：带钢笔光标直接在文章中**逐字流式落笔**，支持改写/插入/删除指定章节，且支持 `Ctrl+Z` **按块撤销**；
  - **管家模式**：联动内部 CLI，直接帮你检索、新建、整理工作区文件。
- **高效上下文与归档**：按文章独立维护 IndexedDB 多会话归档库与对话刻度索引；选中任意段落还能唤起**划词局部改写**，一键润色、纠错、翻译、扩写并 Diff 对比替换。
- **独立悬浮精灵窗**：支持将小墨 AI 弹出为独立浮窗，边查资料边创作。

<img src="./assets/03-xiaomo-ai.png" alt="小墨 AI 创作模式与代码配图实时编辑" width="100%" />

---

### 3. Snipaste × WPS 风格内置图片编辑器 + 多云图床

写技术文档和博客最烦来回切换截图工具和图床客户端。在 Folio 中，粘贴或拖入图片后鼠标悬停即可直接**就地标注、裁剪、打码、压缩并上传图床**：

- **极简画布优先 + 底部双层悬浮毛玻璃工具条**：不遮挡画面，选中工具时二级属性条就地浮现；
- **对齐 Snipaste / WPS 的高频手感**：
  - 矩形 / 椭圆支持 **空心描边 / 实心半透明填充** 一键切换；
  - **三档圆点粗细预设** + 8 色高频色盘 + 彩虹取色轮；
  - **马赛克像素块 / 真高斯模糊** 双模式保护隐私；
  - 画布上直接**滚动鼠标滚轮或按 `[` / `]`** 实时调节画笔粗细、马赛克强度与橡皮大小（顶部同步弹出 HUD 数值）。
- **内置图床与 OCR**：原生支持本地目录存储与腾讯云 COS 等云端图床自动重命名、压缩上传，支持图片文字识别（OCR）。

<img src="./assets/04-image-editor.png" alt="Snipaste × WPS 风格内置图片标注编辑器" width="100%" />

---

### 4. 内置 Git 版本同步面板：像写代码一样守护每一篇文字

对于已经初始化 Git 的本地笔记目录，Folio 会在侧边栏文件树自动打上 **`M` / `U` / `A` / `D`** 未提交徽章，点击侧栏「Git」或底栏分支按钮即可唤出精致居中双栏面板：

- **左栏**：一键暂存 / 取消暂存 / 放弃更改、填写提交说明，或点击 ✨ **由 AI 自动总结变更生成规范 Commit Message**；
- **右栏**：可视化提交树时间线、文件行级彩色 Diff 对比、一键拉取（Pull）与推送（Push），PAT 令牌本地加密存储。

<img src="./assets/05-git-sync.png" alt="Folio 内置精致居中双栏 Git 版本同步面板" width="100%" />

---

### 5. 高度可定制的外观与排版工坊

所有视觉细节集中收纳在无缝衔接的 6 分区外观工作台（**应用界面 / 顶部头图 / 正文排版 / 标题编号 / 文章顶部 / 页脚插画**），支持开启「实时预览」边调边看：

- 自由调节正文字体、字号、行高、阅读幅宽、自定义上传全景头图与透明度/模糊度；
- 独立 **标题自动编号规则引擎**（H1–H6 自由模板、多方案切换与保存，导出/大纲全局同步）。

<img src="./assets/06-appearance-themes.png" alt="外观与排版设置：主题预设与全景头图定制" width="100%" />

---

### 6. Folio CLI 悬浮命令台、文章组件库与离线插件生态

面向重度效率用户与创作者，Folio 在极简外表下隐藏了一套强大的生产力引擎：

- **Folio CLI 悬浮命令台（`Ctrl+\``）**：独立浮层不挤压正文视野，内置 66 条标准命令（`ws` / `file` / `doc` / `block` / `search` / `git` / `tx`），支持 Tab 自动补全、`--dry-run` 预演与事务级一键回滚；
- **丰富的可拖拽文章组件**：29 种内置 Markdown 块组件（提示块、多列分栏、双向同步块、LaTeX 公式、脚注、网址书签、可交互嵌入网页等），支持离线安装自定义组件包与主题合集插件。

<img src="./assets/07-cli-and-components.png" alt="Folio CLI 悬浮命令台与右侧文章组件库" width="100%" />

---

## 📦 安装与自动更新

前往 **[Releases 发布页](https://github.com/bloom-lmh/folio-releases/releases/latest)** 下载对应系统版本：

### Windows（x64）
- **推荐下载安装包**：`Folio_*_x64-setup.exe`（自动创建快捷方式，**内置 Ed25519 签名自动更新**，未来发版一键静默升级、不丢本地数据）
- **便携免安装版**：`Folio-windows-x64-portable.exe`（单文件绿色版，双击即用）
- *提示：首次运行如遇 Windows SmartScreen 拦截提示，点击「更多信息 → 仍要运行」即可。*

### macOS（Apple Silicon & Intel）
- **M1 / M2 / M3 / M4 芯片**：下载 `Folio_*_aarch64.dmg`
- **Intel 芯片**：下载 `Folio_*_x64.dmg`
- 将 `Folio.app` 拖入「应用程序」文件夹即可使用，同样内置自动检查更新。
- *提示：由于个人项目暂未购买 Apple 付费公证签名，如首次打开提示“已损坏”或“无法验证开发者”，在终端执行一次以下命令即可正常启动：*
  ```bash
  xattr -cr /Applications/Folio.app
  ```

---

## 🗺️ 后续演进方向

- **可视化 VitePress 一键建站**：通过拖拽动态组合本地文章目录，无需手写配置与本机 Node 环境，一键将知识库发布为精美静态博客/文档站；
- 更多精品离线主题合集与社区组件包生态；
- 更强的跨设备协作与文档导出格式支持。

---

<div align="center">

如果 **Folio · 墨页** 让你的写作更愉悦，欢迎点一颗 ⭐ **Star**，或在 [Issues](https://github.com/bloom-lmh/folio-releases/issues) 提交你的想法与建议！

*Folio · 墨页 — 让想法，自然成篇。*

</div>
