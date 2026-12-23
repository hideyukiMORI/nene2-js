# Erreurs & validation

## Nene2ClientError

| Propriété   | Description                                                                        |
| ----------- | ---------------------------------------------------------------------------------- |
| `status`    | Statut HTTP (`0` = erreur réseau, annulation ou délai d'expiration dépassé)           |
| `url`       | URL de la requête                                                                  |
| `problem`   | Problem Details analysé, si le corps de la réponse est un document Problem Details |
| `rateLimit` | `Retry-After` / `X-RateLimit-*` s'ils sont présents                                |

`isNene2ClientError(error)` est une garde de type ; utilisez-la pour **toutes** les erreurs client, y compris les erreurs DNS et de connexion.

### Attente en cas de limitation de débit (429)

Lorsque le serveur envoie des en-têtes de limitation de débit, ils sont disponibles dans `error.rateLimit` :

```ts
catch (error) {
  if (isNene2ClientError(error) && error.status === 429 && error.rateLimit?.retryAfterSeconds) {
    await sleep(error.rateLimit.retryAfterSeconds * 1000);
  }
}
```

`parseRateLimitHeaders(headers)` est exporté pour les wrappers `fetch` personnalisés.

## Helpers

| Export                                 | Utilisation                                                         |
| -------------------------------------- | ------------------------------------------------------------------- |
| `validationErrorsFromClientError`      | `errors[]` à partir d'une erreur client                             |
| `validationErrorsByField`              | Table champ → premier message                                       |
| `isNene2ValidationFailedProblem`       | Affine le type d'un document Problem Details en échec de validation |
| `NENE2_PROBLEM_TYPE_VALIDATION_FAILED` | Constante de l'URI de type validation-failed                        |

## Problem Details sans le client

Utilisables sans le client : `parseProblemDetails`, `isProblemDetails`, `isValidationProblemDetails`, `problemDetailsExtensions`, etc.

Utile pour un middleware ou des wrappers `fetch` personnalisés dans les applications consommatrices.
