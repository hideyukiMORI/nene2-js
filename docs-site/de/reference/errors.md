# Fehler & Validierung

## Nene2ClientError

| Eigenschaft | Beschreibung                                                                        |
| ----------- | ----------------------------------------------------------------------------------- |
| `status`    | HTTP-Status (`0` = Netzwerkfehler, Abbruch oder Timeout)                            |
| `url`       | URL der Anfrage                                                                     |
| `problem`   | Geparste Problem Details, sofern der Response-Body ein Problem-Details-Dokument ist |
| `rateLimit` | `Retry-After` / `X-RateLimit-*`, sofern vorhanden                                   |

`isNene2ClientError(error)` ist ein Type-Guard; verwenden Sie ihn für **alle** Client-Fehler, auch bei DNS- und Verbindungsfehlern.

### Wartezeit bei Rate-Limits (429)

Sendet der Server Rate-Limit-Header, stehen sie unter `error.rateLimit`:

```ts
catch (error) {
  if (isNene2ClientError(error) && error.status === 429 && error.rateLimit?.retryAfterSeconds) {
    await sleep(error.rateLimit.retryAfterSeconds * 1000);
  }
}
```

`parseRateLimitHeaders(headers)` wird für eigene `fetch`-Wrapper exportiert.

## Hilfsfunktionen

| Export                                 | Verwendung                                                           |
| -------------------------------------- | -------------------------------------------------------------------- |
| `validationErrorsFromClientError`      | `errors[]` aus einem Client-Fehler                                   |
| `validationErrorsByField`              | Zuordnung Feld → erste Meldung                                       |
| `isNene2ValidationFailedProblem`       | Grenzt ein Problem-Details-Dokument auf einen Validierungsfehler ein |
| `NENE2_PROBLEM_TYPE_VALIDATION_FAILED` | Konstante für die Typ-URI von validation-failed                      |

## Eigenständige Problem Details

Ohne den Client verwendbar: `parseProblemDetails`, `isProblemDetails`, `isValidationProblemDetails`, `problemDetailsExtensions` usw.

Nützlich für Middleware oder eigene `fetch`-Wrapper in Consumer-Apps.
