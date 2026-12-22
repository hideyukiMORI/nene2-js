# Problem Details (RFC 9457)

NENE2 API 以 `application/problem+json` 返回结构化错误。客户端和独立的辅助函数可以安全地解析这些错误并收窄其类型。

## 从 Response 解析

```ts
import {
  parseProblemDetailsResponse,
  isNene2ValidationFailedProblem,
} from '@hideyukimori/nene2-client';

const problem = await parseProblemDetailsResponse(response);
if (problem && isNene2ValidationFailedProblem(problem)) {
  for (const err of problem.errors) {
    console.log(err.field, err.message);
  }
}
```

## 客户端错误

`Nene2ClientError` 包含 `status`、`url` 和可选的 `problem`：

```ts
import { Nene2ClientError, validationErrorsFromClientError } from '@hideyukimori/nene2-client';

try {
  await client.createNote({ title: '' });
} catch (e) {
  if (e instanceof Nene2ClientError) {
    const fields = validationErrorsFromClientError(e);
  }
}
```

有了类型守卫，就不必信任网络传来的任意 JSON，这对安全审查和稳定的开发体验都很重要。
