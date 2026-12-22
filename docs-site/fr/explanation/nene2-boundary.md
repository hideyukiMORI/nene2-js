# Lien avec NENE2

## Rôles

| Dépôt            | Responsabilité                                           |
| ---------------- | -------------------------------------------------------- |
| **NENE2**        | Runtime PHP, rédaction du contrat OpenAPI, catalogue MCP |
| **nene2-js**     | SDK TypeScript destiné aux applications consommatrices   |
| **nene2-python** | Portage de parité en Python                              |
| **nene-mcp**     | MCP stdio en PHP (distinct de ce client)                 |

## Flux du contrat

1. NENE2 modifie `docs/openapi/openapi.yaml`.
2. nene2-js synchronise `contracts/openapi.yaml` et régénère les types.
3. Les applications mettent à niveau `@hideyukimori/nene2-client` quand elles sont prêtes.

**OpenAPI fait foi** en cas de divergence entre le client et le serveur : si le serveur respecte le contrat, corrigez le client ; si le serveur s'en écarte, corrigez d'abord le serveur ou le contrat dans NENE2.

## Ce qu'il ne faut pas copier ici

- Le `src/` PHP, les migrations ou la configuration Compose de l'application PHP
- L'implémentation du serveur MCP stdio
- La logique métier des applications

Voir aussi [Écosystème](/fr/integrations/ecosystem).
