# Erreurs & validation

## Nene2ClientError

`status` (statut HTTP ; **`0`** = erreur réseau, annulation ou délai d'attente dépassé), `url`, `problem`, `rateLimit` (`Retry-After`, `X-RateLimit-*`).

Utilisez `isNene2ClientError` pour **toutes** les erreurs client, y compris les erreurs DNS et de connexion.

## Helpers

`validationErrorsFromClientError`, `validationErrorsByField` et parseurs Problem Details utilisables sans le client.
