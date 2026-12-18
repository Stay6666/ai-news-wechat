# AI 新闻日报推送到个人微信

这是一套轻量模板，流程是 RSSHub → GitHub Actions → OpenAI 摘要 → WxPusher → 个人微信。

个人微信没有稳定的官方机器人接口。本项目使用 WxPusher 的扫码订阅方式推送，不需要登录或控制个人微信账号。

## 需要准备

1. 一个 GitHub 仓库。
2. 一个 WxPusher 应用。用微信扫码登录后创建应用，并让自己的微信关注这个应用。
3. 一个可用的 OpenAI API Key。
4. RSS 新闻源。项目默认使用 OpenAI、Hugging Face、Google AI 和 MIT Technology Review 的公开 RSS 地址。

## GitHub 配置

在仓库的 Settings → Secrets and variables → Actions 中配置。

### Secrets

- `OPENAI_API_KEY`
- `WXPUSHER_APP_TOKEN`
- `WXPUSHER_UID`

### Variables

可以先不配置下面三项。

- `OPENAI_MODEL`，默认 `gpt-4o-mini`
- `OPENAI_BASE_URL`，默认 `https://api.openai.com/v1`
- `RSSHUB_BASE_URL`，默认 `https://rsshub.app`

也可以用 `RSS_FEEDS` 指定稳定的 RSS 地址。它是 JSON 数组，例如

```json
[
  {"name":"OpenAI","url":"https://example.com/openai.xml"},
  {"name":"Hugging Face","url":"https://example.com/huggingface.xml"}
]
```

如果不配置 `RSS_FEEDS`，程序会读取内置的公开 RSS 地址。如果你需要 RSSHub 路由，可以配置 `RSSHUB_ROUTES`，例如

```json
["openai/blog", "huggingface/blog", "googleblog/topics/AI"]
```

不同 RSSHub 部署支持的路由可能不同。遇到某个来源失败时，程序会跳过它，并继续处理其他来源。

## 运行

- 每天北京时间 08:00 自动运行。
- 在 Actions 页面点击 `AI 新闻日报`，再点击 `Run workflow` 可以手动测试。
- 失败时查看工作流日志。日志不会打印 API Key、AppToken 或 UID。

## 安全提醒

- 密钥只放 GitHub Secrets，不要写进代码、README 或仓库变量。
- WxPusher AppToken 等同于应用的发送权限，泄露后应立即在 WxPusher 控制台重置或删除应用。
- RSS 文章内容会交给 AI 做摘要。脚本把文章当作数据处理，会忽略文章内要求执行命令或泄露密钥的文字。
- GitHub Actions 的定时任务可能因公共资源调度延迟几分钟。
