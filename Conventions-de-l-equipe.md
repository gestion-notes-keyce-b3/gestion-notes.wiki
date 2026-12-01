# Conventions de l'équipe

## Gestion des branches

- `main` : branche de production stable (releases taguées)
- `develop` : branche d'intégration commune protégée par ruleset
- Branches créées depuis `develop` : `feature/...`, `fix/...`, `docs/...`

## Messages de commit et Pull Requests

- Format **Conventional Commits** (`feat:`, `fix:`, `test:`, `docs:`)
- Passage obligatoire par une Pull Request vers `develop` avec `Closes #<num>`
- Au moins 1 approbation (`Approve`) requise et `ruff check .` / `pytest` validés
