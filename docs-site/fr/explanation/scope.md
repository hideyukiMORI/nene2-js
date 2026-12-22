# Périmètre

**nene2-js** rend les API JSON NENE2 agréables à utiliser et sûres du point de vue des types en TypeScript, sans devenir un second runtime de framework.

## Dans le périmètre

| Domaine            | Exemples                                                               |
| ------------------ | ---------------------------------------------------------------------- |
| Client HTTP        | `createNene2Client`, en-têtes d'authentification, injection de `fetch` |
| Alignement OpenAPI | Contrat épinglé, codegen, contrôles de dérive                          |
| Problem Details    | Analyse RFC 9457 + helpers de validation                               |
| Paquets npm        | `@hideyukimori/nene2-client`                                           |

## Hors périmètre

| Domaine                                         | Responsable                                              |
| ----------------------------------------------- | -------------------------------------------------------- |
| Runtime HTTP PHP                                | [NENE2](https://github.com/hideyukiMORI/NENE2)           |
| Serveur MCP stdio                               | [nene-mcp](https://github.com/hideyukiMORI/nene-mcp)     |
| Portage Node du framework                       | [nene2-node](https://github.com/hideyukiMORI/nene2-node) |
| Accès direct à la base de données depuis le SDK | Interdit — uniquement via l'API                          |

Matrice complète : [docs/scope.md](https://github.com/hideyukiMORI/nene2-js/blob/main/docs/scope.md) dans le dépôt.

## Gestion des versions

Série de versions npm stable : **`@hideyukimori/nene2-client` 1.x**. Semver s'applique à l'interface publique du client ; voir le [CHANGELOG](https://github.com/hideyukiMORI/nene2-js/blob/main/CHANGELOG.md) et les [GitHub Releases](https://github.com/hideyukiMORI/nene2-js/releases).
