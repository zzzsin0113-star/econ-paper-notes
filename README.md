# 经济学文献阅读笔记

在浏览器里读经济学论文（PDF、Word）、做摘录和笔记，并可以用 AI 帮你填写笔记、写文献综述。

## 在线使用

打开 https://zzzsin0113-star.github.io/econ-paper-notes/ 即可使用，推荐 Chrome、Edge 或 Safari。

- 第一次打开大约下载 0.6 MB。
- 打开文献要用的 PDF、Word 组件（约 1 MB）在页面打开后的空闲时间自动下载，或在第一次用到时下载。
- 扫描版 PDF 的文字识别组件（约 8 MB）只在你点“识别本页文字”时才下载。

## 离线使用

下载 `download/econ-paper-notes-offline.html`（约 20 MB），双击用 Chrome、Edge 或 Safari 打开。这个文件包含全部功能，文字识别也在里面，断网也能用。

## 数据保存在哪里

- 你的主题、文献、摘录、笔记和原文文件只保存在你自己的浏览器里，不会上传到 GitHub 或其他地方。
- 在线网页和离线文件各存一份，互不相通；换浏览器、换电脑或清除浏览器数据后就看不到了。请定期在“设置 → 备份与恢复”里点“备份全部数据”。

## AI 功能

- AI 功能使用你自己在豆包（火山方舟）、DeepSeek、Kimi 或通义千问申请的密钥。
- 密钥只保存在本机浏览器里。
- 使用 AI 时，相关的论文文字会发送给你选择的服务商。

## 仓库里的文件

| 文件 | 说明 |
|---|---|
| `index.html` | 在线网页 |
| `vendor/` | 在线网页用到时才下载的组件（PDF、Word、Excel、文字识别、拼音） |
| `download/econ-paper-notes-offline.html` | 离线单文件版 |
| `licenses/` | 第三方组件的许可证全文 |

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

在线网页从 `vendor/` 文件夹载入这些组件。其中 CMap、文字识别组件和两个语言包是把下载的原件转成 base64 后包装成脚本，内容没有改动；其余组件是下载的原件。离线单文件版把同样的代码合并进一个 HTML 文件，为了能嵌入网页，把其中的 `<!--` 和 `</script` 字样加了反斜杠转义，含义不变。
