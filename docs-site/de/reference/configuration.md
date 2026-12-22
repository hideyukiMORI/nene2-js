# Konfiguration

| Feld        | Beschreibung                                            |
| ----------- | ------------------------------------------------------- |
| `baseUrl`   | API-Origin; abschließende Schrägstriche werden entfernt |
| `apiKey`    | Wird als `X-NENE2-API-Key` gesendet                     |
| `bearer`    | Wird als `Authorization: Bearer …` gesendet             |
| `fetch`     | Test-Double oder Polyfill                               |
| `signal`    | Wird an jede Anfrage weitergereicht                     |
| `timeoutMs` | Timeout pro Anfrage (`AbortSignal.timeout`)             |

Das SDK leitet Zugangsdaten nur **weiter** und liest keine `.env`-Dateien. Übergeben Sie Secrets nur über Umgebungsvariablen der App und committen Sie sie niemals.
