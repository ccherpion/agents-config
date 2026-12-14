# agents-config

Configuration commune des agents IA de Cyril Cherpion : consignes, chartes et références partagées.

## Contenu
| Chemin | Rôle |
|---|---|
| `AGENTS.md` | Consignes communes, source unique |
| `CLAUDE.md` | Point d'entrée Claude Code : importe `AGENTS.md` |
| `chartes/` | Chartes de référence (synoptiques Kramer, …) |

## Utilisation
**Claude Code sur Mac** : cloner le dépôt, puis mettre dans `~/.claude/CLAUDE.md` une seule ligne :

```
@~/Developer/agents-config/AGENTS.md
```
(adapter le chemin au clone)

**Claude Code cloud** : attacher le dépôt `agents-config` à la session ; son `CLAUDE.md` est chargé.

**Autres agents** : pointer vers `AGENTS.md`.

## Règles
- Modifier les consignes uniquement dans `AGENTS.md`.
- Toute modification passe par un commit : l'historique fait foi.
