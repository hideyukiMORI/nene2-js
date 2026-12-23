# Écosystème

```text
  [NENE2 PHP]  ──OpenAPI──►  openapi.yaml
        ▲                         │
        │ HTTP                    ▼
  [Your TS app]  ◄──uses──  [@hideyukimori/nene2-client]
        │
        └── optional ──► [nene-mcp] (stdio, PHP)
```

## Sites de documentation

| Projet       | Documentation                                |
| ------------ | -------------------------------------------- |
| NENE2 (PHP)  | https://hideyukimori.github.io/NENE2/        |
| nene2-python | https://hideyukimori.github.io/nene2-python/ |
| **nene2-js** | ce site                                      |

## Dépôts

- [nene2-js](https://github.com/hideyukiMORI/nene2-js) — client TypeScript (vous êtes ici)
- [NENE2](https://github.com/hideyukiMORI/NENE2) — source du contrat + runtime PHP
- [nene-mcp](https://github.com/hideyukiMORI/nene-mcp) — serveur MCP stdio
- [nene2-python](https://github.com/hideyukiMORI/nene2-python) — portage Python à parité fonctionnelle
- [nene2-node](https://github.com/hideyukiMORI/nene2-node) — portage Node du framework

## Documentation pour les contributeurs

Le workflow des Issues, les ADR et les rapports d'essais sur le terrain se trouvent dans le dépôt Git, sous `docs/` (toutes les pages ne sont pas reprises sur ce site).
