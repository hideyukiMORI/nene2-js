# Problem Details (RFC 9457)

Les API NENE2 retournent des erreurs structurées au format `application/problem+json`. Le client et les helpers autonomes les analysent et en affinent le type en toute sécurité.

## Analyser une Response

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

## Erreurs du client

`Nene2ClientError` contient `status`, `url` et, facultativement, `problem` :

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

Les gardes de type vous évitent de devoir faire confiance à un JSON arbitraire reçu du réseau, ce qui compte pour les revues de sécurité et pour une expérience de développement stable.
