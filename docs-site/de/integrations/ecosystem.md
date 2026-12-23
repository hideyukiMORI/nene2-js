# Ökosystem

```text
  [NENE2 PHP]  ──OpenAPI──►  openapi.yaml
        ▲                         │
        │ HTTP                    ▼
  [Your TS app]  ◄──uses──  [@hideyukimori/nene2-client]
        │
        └── optional ──► [nene-mcp] (stdio, PHP)
```

## Dokumentations-Websites

| Projekt      | Dokumentation                                |
| ------------ | -------------------------------------------- |
| NENE2 (PHP)  | https://hideyukimori.github.io/NENE2/        |
| nene2-python | https://hideyukimori.github.io/nene2-python/ |
| **nene2-js** | diese Website                                |

## Repositorys

- [nene2-js](https://github.com/hideyukiMORI/nene2-js) – TypeScript-Client (Sie sind hier)
- [NENE2](https://github.com/hideyukiMORI/NENE2) – Vertragsquelle + PHP-Laufzeit
- [nene-mcp](https://github.com/hideyukiMORI/nene-mcp) – MCP-stdio-Server
- [nene2-python](https://github.com/hideyukiMORI/nene2-python) – Funktionsgleiche Python-Portierung
- [nene2-node](https://github.com/hideyukiMORI/nene2-node) – Node-Portierung des Frameworks

## Dokumentation für Mitwirkende

Issue-Workflow, ADRs und Field-Trial-Berichte liegen im Git-Repository unter `docs/` (nicht alle Seiten sind auf dieser Website gespiegelt).
