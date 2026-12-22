# Konfiguration

## Nene2ClientConfig

| Feld        | Typ             | Beschreibung                                                                                 |
| ----------- | --------------- | -------------------------------------------------------------------------------------------- |
| `baseUrl`   | `string`        | API-Origin; abschließende Schrägstriche werden entfernt                                      |
| `apiKey`    | `string?`       | Wird als `X-NENE2-API-Key` gesendet                                                          |
| `bearer`    | `string?`       | Wird als `Authorization: Bearer …` gesendet, standardmäßig nach `X-Authorization` gespiegelt |
| `fetch`     | `typeof fetch?` | Test-Double oder Polyfill                                                                    |
| `signal`    | `AbortSignal?`  | Wird an jede Anfrage weitergereicht                                                          |
| `timeoutMs` | `number?`       | Timeout pro Anfrage (`AbortSignal.timeout`)                                                  |

## Umgebungsvariablen (Apps)

| Variable                 | Zweck                                                                                      |
| ------------------------ | ------------------------------------------------------------------------------------------ |
| `NENE2_JS_API_BASE_URL`  | Basis-URL für Live-Smoke-Tests und lokale Entwicklung                                      |
| `NENE2_JS_OPENAPI_PATH`  | Überschreibt den von `contracts:sync` verwendeten Pfad zur OpenAPI-Datei                   |
| `NENE2_MACHINE_API_KEY`  | API-Schlüssel für Machine-Routen (siehe NENE2-Dokumentation)                               |
| `NENE2_LOCAL_JWT_SECRET` | JWT-Secret zum Ausstellen von Entwicklungs-Tokens; muss mit dem des Servers übereinstimmen |

Das SDK leitet Zugangsdaten nur **weiter** und liest keine `.env`-Dateien. Committen Sie niemals Secrets.

## Sicherheitshinweise

- Behandeln Sie `baseUrl` als vertrauenswürdige Konfiguration (SSRF-Risiko, wenn Endbenutzer den Wert kontrollieren).
- Protokollieren Sie `Nene2ClientError` mit Bedacht – `problem.detail` kann Servermeldungen enthalten.
- Pfad-IDs werden mit `String(id)` eingesetzt; verwenden Sie bevorzugt numerische IDs oder bereinigte Strings aus Ihrer Domänenschicht.
