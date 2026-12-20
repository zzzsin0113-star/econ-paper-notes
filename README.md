# 经济学文献阅读笔记

在浏览器里读经济学论文（PDF、Word）、做摘录和笔记，并可以用 AI 帮你填写笔记、写文献综述。

## 使用方法

- **直接打开**：下载本仓库的 `index.html`，用 Chrome 或 Edge 打开（双击文件即可）。
- **用网址打开**：在仓库的 Settings → Pages 中，Source 选 “Deploy from a branch”，Branch 选 `main`、目录选 `/ (root)`，保存。几分钟后访问 `https://你的用户名.github.io/仓库名/`。

整个应用只有 `index.html` 这一个文件，约 20 MB。扫描版 PDF 的文字识别组件和拼音组件都已经包含在里面，断网也能用。

## 数据保存在哪里

- 你的主题、文献、摘录、笔记和原文文件只保存在你自己的浏览器里，不会上传到 GitHub。
- 双击打开的文件和用网址打开的页面各存一份，互不相通；换浏览器、换电脑或清除浏览器数据后就看不到了。请定期在“设置 → 备份与恢复”里点“备份全部数据”。

## AI 功能

- AI 功能使用你自己在豆包（火山方舟）、DeepSeek、Kimi 或通义千问申请的密钥。
- 密钥只保存在本机浏览器里。
- 使用 AI 时，相关的论文文字会发送给你选择的服务商；不用 AI 时，应用不联网。

## 第三方组件及许可证

许可证全文在 `licenses/` 文件夹中。

| 组件 | 用途 | 许可证 | 许可证文件 |
|---|---|---|---|
| pdf.js 3.11.174（Mozilla） | 显示 PDF | Apache-2.0 | `licenses/pdfjs-LICENSE.txt` |
| pdf.js 中文字符集映射（CMap，Adobe） | 正确显示中文 PDF | Adobe 的 BSD 式许可证（3 条款） | `licenses/pdfjs-cmaps-LICENSE.txt` |
| mammoth.js 1.13.0 | 读取 Word（.docx） | BSD-2-Clause | `licenses/mammoth-LICENSE.txt` |
| SheetJS 社区版 0.20.3 | 导入、导出 Excel | Apache-2.0 | `licenses/sheetjs-LICENSE.txt` |
| tesseract.js-core 5.1.1 | 扫描件文字识别 | Apache-2.0 | `licenses/tesseract.js-core-LICENSE.txt` |
| tessdata 语言包（简体中文、英文，4.0.0_best_int） | 扫描件文字识别 | Apache-2.0（来自 tesseract-ocr/tessdata_best） | 与 tesseract.js-core 相同的 Apache-2.0 全文 |
| pinyin-pro（zh-lx） | 参考文献按拼音排序 | MIT | `licenses/pinyin-pro-LICENSE.txt` |

以上组件的代码原样合并进 `index.html`，只是为了能嵌入网页，把其中的 `<!--` 和 `</script` 字样加了反斜杠转义，含义不变。
