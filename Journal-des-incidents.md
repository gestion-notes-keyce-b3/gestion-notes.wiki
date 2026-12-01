# Journal des incidents

| Date | Incident rencontré | Cause | Résolution appliquée |
|---|---|---|---|
| Nov. 2026 | Échec du calcul de moyenne sur liste vide (`#1`) | Division par zéro | Gestion explicite des étudiants sans notes et avertissement `stderr` |
| Nov. 2026 | Classement incorrect sur ex aequo (`#2`) | Rang incrémenté sans comparaison | Conservation du même rang à moyenne égale |
| Nov. 2026 | Conflit dans `gestion_notes/__main__.py` sur PR `#26` | Modifications concurrentes sur `main()` | Fusion manuelle validée par `ruff` et `pytest` |
| Nov. 2026 | Fusion bloquée sur les PRs | Ruleset exigeant une revue approuvée | Assignation d'un relecteur (`Reviewer`) sur chaque PR |
