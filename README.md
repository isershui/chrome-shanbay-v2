# chrome-shanbay-v2

> shanbay chrome 网页查单词插件（基于 [maicss/chrome-shanbay-v2](https://github.com/maicss/chrome-shanbay-v2) `v2.2.0` 的 Edge / YouTube / 离线加载修复版）

---

## 本仓库调整说明

相比上游 `maicss/chrome-shanbay-v2`（`v2.2.0`），本仓库进行了以下 4 项修复与增强：

### 1. 修复离线/开发者模式加载时弹窗静默崩溃（`js/main.mjs`、`js/const.mjs`）
- **原因**：以开发者模式离线加载时（`manifest.json` 无 `update_url`），插件会自动启用 `devMode = true`。原代码在 `js/main.mjs` 的 `calculatePopoverPosition()` 中误将日志写成了 `debugLogger("rect", rect)`（缺少首个日志级别参数 `"log"`），导致调用 `console["rect"]()` 抛出 `TypeError: console[level] is not a function`，弹窗停留在 `opacity: 0` 隐身状态。
- **调整**：
  - 将 `js/main.mjs` 中的 `debugLogger("rect", rect)` 修正为 `debugLogger("log", "rect", rect)`；
  - 加固 `js/const.mjs` 中的 `debugLogger`，若传入的 `level` 不是有效的 `console` 方法，自动降级为 `console.log`。

### 2. 修复 YouTube 等开启 `TrustedHTML`（Trusted Types CSP）站点拦截弹窗（`js/main.mjs`）
- **原因**：原代码使用 `insertAdjacentHTML` 与多处 `innerHTML` 渲染查词弹窗、报错提示及例句，在 YouTube 等强制启用 `require-trusted-types-for 'script'` 的站点会触发 CSP 拦截报错，导致弹窗无法渲染。
- **调整**：
  - 新增纯 DOM 节点构建函数 `createEl` 与 `<vocab>` 例句高亮解析函数 `buildExampleNodes`；
  - 将 `js/main.mjs` 中全部 `insertAdjacentHTML` / `innerHTML` 替换为原生 `document.createElement` + `textContent` + `replaceChildren`，实现 0 HTML 字符串注入点，完整兼容 YouTube、GitHub、X 等站点。

### 3. 修复「查询中 / 未登录 / 查词报错」时弹窗隐身不显示（`js/main.mjs`）
- **原因**：`#__shanbay-popover` 初始带有 `.invisible`（`width: 0; opacity: 0`），原代码仅在查词成功分支调用 `calculatePopoverPosition()` 移除 `.invisible`，导致未登录（「去登录」按钮）或查询中时弹窗不可见。
- **调整**：在 `res.loading` 与 `res.data.msg` 分支均补齐 `calculatePopoverPosition()` 调用，确保加载与登录提示正常显示。

### 4. 增强 Shadow DOM 与弹窗关闭时的空值健壮性（`js/main.mjs`）
- `selectionParentBody` 增加 `|| document.body` 兜底，防止在 Shadow DOM 中获取 `.body` 为 `undefined`；
- `hidePopover()` 与消息回调（`addOrForget` / `getWordExample`）补充节点存在性判断，避免快速切换选区时抛出空引用异常。

### 离线安装与与沉浸式翻译共存建议（Microsoft Edge）
1. 下载或 `git clone` 本仓库到本地固定目录；
2. 打开 `edge://extensions`，开启 **开发人员模式** → 点击 **加载解压缩的扩展** → 选择仓库根目录；
3. 点击右上角插件图标登录扇贝网页版（`web.shanbay.com`），即可在任意网页双击英文单词查词并一键添加到扇贝单词本；
4. 若同时使用 **沉浸式翻译**：建议关闭沉浸式翻译自带的「划词翻译」，并在 Edge 文本选择迷你菜单中点「隐藏菜单 → 始终隐藏菜单」，实现沉浸式翻译负责整页/悬停双语、本插件负责双击收生词的零冲突配合。

---

Chrome 商店地址（上游原版）：https://chrome.google.com/webstore/detail/%E6%89%87%E8%B4%9D%E5%8A%A9%E6%89%8Bv2/pkibohmmnmpgbnaoappgndlfncanookc


## 提供的功能
- 单词双击选中自动弹出释义
- 选中之后右键菜单查词
- 可供选择中英文释义
- 角标上显示今天还有多少单词需要背，这个是在扇贝网设置的
- 有定时提醒，默认3小时一次，提醒你非常丑，该背单词了😂
- 如果查询的是新词，会有一个添加的按钮，用来添加到单词本里。如果已经在你的单词本里，会有一个按钮叫我忘了，点击一下相当于把单词的熟悉度重置里，以后还得背的意思
- 登录之后点击插件图标，显示的背单词和批量添加生词的两个按钮，顾名思义咯。这功能是扇贝做的，按钮就是一扇贝网的链接。
- 由于内核相同，这个插件也可以在360极速浏览器、QQ浏览器上使用。~~由于某些不可描述的原因，你可以去[这里](https://github.com/maicss/chrome-shanbay-v2/releases)下载crx包，然后拖到扩展管理界面就行了。2010年开始，Chrome加强了限制，只能在开发模式这样使用插件，不推荐下载crx包，而且也不会更新crx包了~~。**2023年更新：推荐使用 Edge 浏览器，可以无障碍打开 Chrome 商店安装插件。**



## 已知的问题

- 有些词语的释义渲染的很差。这个锅主要由扇贝的API来背……
- 网页中嵌套iframe的时候，不能正确触发事件。这个不打算处理。
- 在input和textarea里面双击的时候，能查询单词，但是弹出框的定位是在页面的左上角。这个也不打算处理。



## 更新记录：
- 2018年之前，使用的是扇贝开放API。~~虽然没有官方自己用的库全，API更好用~~
- 2020.10 扇贝关闭了原来的2.0API，使用了新的3.0API，插件改成直接调官方未开放的API。
- 2021.6 扇贝修改查不到单词的API，导致未找到单词没有正确渲染结果，修改了一点样式。
- 2023.2 更新到 Chrome manifest v3，修改一个小 BUG。
- 2023.8 重写了播放音频的功能；增加了用户自定义屏蔽双击弹窗的域名；shanbay把*今日复习*接口重写为返回一个加密字符串（越来越封闭）,扒了源码做出来了；未登录提示由通知改为弹窗上提示了，因为用户如果禁用了浏览器通知，导致什么提示也看不到，基本功能都无法使用
- 2025.11 自适应弹窗位置; 增加对textarea 内文本的支持
