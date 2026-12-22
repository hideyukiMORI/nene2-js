# Fehler & Validierung

## Nene2ClientError

`status` (HTTP; **`0`** = Netzwerkfehler, Abbruch oder Timeout), `url`, `problem`, `rateLimit` (`Retry-After`, `X-RateLimit-*`).

Verwenden Sie den Type-Guard `isNene2ClientError` für **alle** Client-Fehler, auch bei DNS- und Verbindungsfehlern.

## Hilfsfunktionen

`validationErrorsFromClientError`, `validationErrorsByField`, eigenständige Problem-Details-Parser (`parseProblemDetails`, …).
