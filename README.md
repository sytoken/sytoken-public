# sytoken-public

用于记录 [sytoken.org](https://sytoken.org) 中转站相关 issue。

请在 Issues 中提交、跟进和归档问题。不要在公开内容中写入真实 token 或其他敏感信息。

## 已处理问题

### 2026-06-03：Codex 读取较大 Markdown 时返回 413

- 关联 issue：[#4](https://github.com/sytoken/sytoken-public/issues/4)
- 现象：Codex 读取较大 Markdown 文档后，请求通过 relay 时可能返回 `413 Payload Too Large`。
- 处理：已将 relay 入口请求体上限调整为 `50MiB`。
- 说明：如果仍遇到类似错误，请在 issue 中补充请求时间、客户端类型和可公开的文件大小信息，不要粘贴 token、API key、Cookie 或私有文档内容。
