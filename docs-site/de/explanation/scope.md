# Umfang und Zielsetzung

**nene2-js** macht NENE2-JSON-APIs in TypeScript komfortabel und typsicher nutzbar, ohne zu einer zweiten Framework-Laufzeit zu werden.

## Im Umfang enthalten

| Bereich          | Beispiele                                           |
| ---------------- | --------------------------------------------------- |
| HTTP-Client      | `createNene2Client`, Auth-Header, `fetch`-Injektion |
| OpenAPI-Abgleich | Gepinnter Vertrag, Codegen, Drift-Prüfungen         |
| Problem Details  | RFC-9457-Parsing + Validierungs-Hilfsfunktionen     |
| npm-Pakete       | `@hideyukimori/nene2-client`                        |

## Nicht im Umfang enthalten

| Bereich                         | Zuständig                                                |
| ------------------------------- | -------------------------------------------------------- |
| PHP-HTTP-Laufzeit                | [NENE2](https://github.com/hideyukiMORI/NENE2)           |
| stdio-MCP-Server                | [nene-mcp](https://github.com/hideyukiMORI/nene-mcp)     |
| Node-Portierung des Frameworks  | [nene2-node](https://github.com/hideyukiMORI/nene2-node) |
| Direkter DB-Zugriff aus dem SDK | Nicht erlaubt – nur über die API-Grenze                  |

Vollständige Matrix: [docs/scope.md](https://github.com/hideyukiMORI/nene2-js/blob/main/docs/scope.md) im Repository.

## Versionierung

Stabile npm-Versionslinie: **`@hideyukimori/nene2-client` 1.x**. Semver gilt für die öffentliche Client-Schnittstelle; siehe [CHANGELOG](https://github.com/hideyukiMORI/nene2-js/blob/main/CHANGELOG.md) und [GitHub Releases](https://github.com/hideyukiMORI/nene2-js/releases).
