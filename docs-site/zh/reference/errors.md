# 错误与校验

## Nene2ClientError

| 属性        | 说明                                                            |
| ----------- | --------------------------------------------------------------- |
| `status`    | HTTP 状态码（`0` = 网络错误/请求中止/超时）                     |
| `url`       | 请求 URL                                                        |
| `problem`   | 解析后的 Problem Details（当响应正文是 Problem Details 文档时） |
| `rateLimit` | `Retry-After` / `X-RateLimit-*`（存在时）                       |

`isNene2ClientError(error)` 是类型守卫；请用它判断**所有**客户端错误，包括 DNS 错误和连接错误。

### 速率限制退避（429）

服务器发送速率限制响应头时，相应的值会出现在 `error.rateLimit` 中：

```ts
catch (error) {
  if (isNene2ClientError(error) && error.status === 429 && error.rateLimit?.retryAfterSeconds) {
    await sleep(error.rateLimit.retryAfterSeconds * 1000);
  }
}
```

`parseRateLimitHeaders(headers)` 也已导出，可用于自定义 `fetch` 包装器。

## 辅助函数

| 导出项                                 | 用途                                        |
| -------------------------------------- | ------------------------------------------- |
| `validationErrorsFromClientError`      | 从客户端错误中取出 `errors[]`               |
| `validationErrorsByField`              | 字段 → 消息的映射                           |
| `isNene2ValidationFailedProblem`       | 将 Problem Details 文档的类型收窄为校验失败 |
| `NENE2_PROBLEM_TYPE_VALIDATION_FAILED` | validation-failed 类型 URI 的常量           |

## 独立使用 Problem Details

无需客户端即可使用：`parseProblemDetails`、`isProblemDetails`、`isValidationProblemDetails`、`problemDetailsExtensions` 等。

适用于使用方应用中的中间件或自定义 `fetch` 包装器。
