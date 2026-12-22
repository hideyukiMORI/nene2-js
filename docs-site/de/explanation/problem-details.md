# Problem Details (RFC 9457)

NENE2-APIs liefern strukturierte Fehler als `application/problem+json`. Der Client und die eigenständigen Hilfsfunktionen parsen sie und grenzen ihre Typen sicher ein.

## Aus einer Response parsen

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

## Client-Fehler

`Nene2ClientError` enthält `status`, `url` und optional `problem`:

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

Dank der Type-Guards müssen Sie beliebigem JSON aus dem Netzwerk nicht vertrauen – das ist wichtig für Sicherheitsprüfungen und eine stabile Developer Experience.
