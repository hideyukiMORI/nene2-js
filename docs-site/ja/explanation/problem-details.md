# Problem Details (RFC 9457)

NENE2 API は、構造化されたエラーを `application/problem+json` として返します。クライアントと単体で使えるヘルパーは、これを安全にパースし、型を絞り込みます。

## Response からパースする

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

## クライアントのエラー

`Nene2ClientError` は `status` と `url` に加え、レスポンスが Problem Details の場合は `problem` を保持します:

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

型ガードがあるので、ネットワーク経由で受け取った任意の JSON を無検証で信用せずに済みます。これは、セキュリティレビューと安定した開発体験の両方にとって重要です。
