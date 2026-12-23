# Bezug zu NENE2

## Rollen

| Repository       | Zuständigkeit                                 |
| ---------------- | --------------------------------------------- |
| **NENE2**        | PHP-Laufzeit, OpenAPI-Erstellung, MCP-Katalog |
| **nene2-js**     | TypeScript-Consumer-SDK                       |
| **nene2-python** | Funktionsgleiche Python-Portierung            |
| **nene-mcp**     | PHP-stdio-MCP (unabhängig von diesem Client)  |

## Ablauf bei Vertragsänderungen

1. NENE2 ändert `docs/openapi/openapi.yaml`.
2. nene2-js synchronisiert `contracts/openapi.yaml` und generiert die Typen neu.
3. Apps aktualisieren `@hideyukimori/nene2-client`, sobald sie bereit sind.

Weichen Client und Server voneinander ab, ist **OpenAPI maßgeblich**: Entspricht der Server dem Vertrag, korrigieren Sie den Client; weicht der Server davon ab, korrigieren Sie zuerst den Server oder den Vertrag in NENE2.

## Was nicht hierher kopiert werden soll

- PHP-`src/`, Migrationen oder das Compose-Setup der PHP-App
- Implementierung des MCP-stdio-Servers
- Domänenlogik der Anwendung

Siehe auch [Ökosystem](/de/integrations/ecosystem).
