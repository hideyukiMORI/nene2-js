# 错误与校验

## Nene2ClientError

`status`（HTTP 状态码；**`0`** 表示网络错误、请求中止或超时）、`url`、`problem`、`rateLimit`（`Retry-After`、`X-RateLimit-*`）。

请使用类型守卫 `isNene2ClientError` 判断**所有**客户端错误（包括 DNS 错误和连接错误）。

## 辅助函数

`validationErrorsFromClientError`、`validationErrorsByField`，以及无需客户端即可使用的 Problem Details 解析函数。
