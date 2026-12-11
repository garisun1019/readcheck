# ReadCheck

康奈尔精读纠偏工作台：导入英文文章，边读边记康奈尔笔记，划词翻译与长难句语法拆解，再用 AI 对理解偏差做诊断和追问。

在线使用：https://garisun1019.github.io/readcheck/

## 特点

- 单文件应用，纯前端运行，无需后端
- 阅读、笔记、语法标注、纠偏诊断集中在一个工作台
- 支持 DeepSeek、Gemini、OpenAI、Kimi、通义千问、智谱 GLM、硅基流动、OpenRouter、Ollama 等模型
- 文章、笔记、设置只保存在浏览器 localStorage

## 隐私说明

- 仓库内不包含任何 API Key。
- AI 功能需要你在页面「设置 → AI 模型与 API」里填入自己的 Key，Key 仅保存在当前浏览器的 localStorage，不会上传到本项目的服务器（本项目没有服务器）。
- 调用 AI 时，你选中的文本会直接发送给你所配置的模型服务商；抓取文章链接时会经过 r.jina.ai / allorigins.win 公共代理。
- 清除浏览器数据会同时清除本地文章、笔记和 Key。

## 本地运行

直接双击打开 `index.html`，或使用任意静态文件服务器。
