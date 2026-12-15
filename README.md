# CX Lite · 学习通精简助手

[![最新版本](https://img.shields.io/github/v/release/njxzctcs/chaoxing-ai-assistant?label=Release&color=2563eb)](https://github.com/njxzctcs/chaoxing-ai-assistant/releases/latest)
[![脚本类型](https://img.shields.io/badge/Userscript-Tampermonkey-334155)](https://www.tampermonkey.net/)
[![问题反馈](https://img.shields.io/github/issues/njxzctcs/chaoxing-ai-assistant?label=Issues)](https://github.com/njxzctcs/chaoxing-ai-assistant/issues)

适用于超星学习通网页端的单文件油猴脚本。支持视频静音播放、章节切换和 AI 图文答题，可连接本地模型或兼容 OpenAI 的在线服务。

**[安装最新稳定版](https://github.com/njxzctcs/chaoxing-ai-assistant/releases/latest/download/cx-lite.user.js)** · [查看发布记录](https://github.com/njxzctcs/chaoxing-ai-assistant/releases) · [更新日志](CHANGELOG.md) · [反馈问题](https://github.com/njxzctcs/chaoxing-ai-assistant/issues/new)

> [!WARNING]
> v1.3.2 在识别到整页题目均已填入且通过页面状态检查后，会尝试自动提交，无需二次确认。检查只能确认填写状态，不能判断答案正误。请仅在允许使用辅助工具的场景中启用，并先用非计分练习验证。

## 快速开始

1. 安装 [Tampermonkey](https://www.tampermonkey.net/)，打开上方安装链接。如果浏览器直接下载文件，可将文件拖入油猴管理面板安装。
2. 停用同类脚本，刷新学习通课程页面。仅使用视频功能无需配置 AI。
3. 点击右侧 **⚙ 学习通助手**，选择服务并填写接口地址和实际模型名。服务无需认证时可留空 API Key。
4. 点击 **测试连接**。测试会发出一次文本请求，可能产生费用。预期答案为 `["A"]`，不会保存设置。
5. 点击 **保存并刷新**。刷新前请保存当前页面上未提交的内容。

## 接口配置

| 服务 | 完整接口地址示例 |
| --- | --- |
| Ollama 原生 | `http://127.0.0.1:11434/api/chat` |
| Ollama 兼容模式 | `http://127.0.0.1:11434/v1/chat/completions` |
| LM Studio | `http://127.0.0.1:1234/v1/chat/completions` |
| vLLM | `http://127.0.0.1:8000/v1/chat/completions` |
| 在线兼容服务 | `https://api.example.com/v1/chat/completions` |

请将示例域名和端口替换为实际服务地址。`127.0.0.1` 指运行浏览器的电脑。脚本支持 Ollama Chat 和 OpenAI Chat Completions，暂不支持 Anthropic Messages。图片题需要模型和接口都支持图像输入。

## 使用边界

- **视频**　尝试静音播放，结束后根据目录定位下一章。页面仍有习题时可能暂停跳转。浏览器拦截自动播放时，请手动点击页面。
- **习题**　尝试识别章节测验、作业和考试中的选择、判断及普通文本输入框。分页、富文本编辑器、复杂题型和页面改版可能影响识别。提交结果以平台记录为准。
- **隐私**　配置保存在油猴脚本存储中。题干、选项和题图会发送至所选服务。脚本声明 `@connect *` 以支持自定义地址和跨域题图。请核对目标地址，局域网 HTTP 会明文传输数据。更换接口地址后需重新填写密钥。

## 常见问题

| 现象 | 建议 |
| --- | --- |
| HTTP 401 / 403 | 核对密钥、模型权限及服务端渠道状态。不要在反馈中附上密钥。 |
| 已连接但答案不符 | 查看测试返回值，确认模型能按要求输出 JSON 字符串数组。 |
| 文本正常，图片失败 | 检查视觉能力、图片可访问性和请求大小限制。 |
| 找不到悬浮按钮 | 确认当前为 HTTPS 学习通页面，检查脚本管理器的站点访问权限，也可从油猴菜单打开设置。 |

反馈时请附脚本版本、浏览器、页面类型、接口协议和脱敏后的错误信息。请勿上传密钥、Cookie、学号或真实试题。

## 参考项目

感谢 [OCS](https://github.com/ocsjs/ocsjs) 和 [Xuexitong-LLM-Assistant](https://github.com/March-OwO/Xuexitong-LLM-Assistant) 提供的参考。CX Lite 为独立项目，与超星官方无隶属关系。
