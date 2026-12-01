# Pipeline CI/CD de TicketDesk

## Schéma
 Développeur -> git push -> GitHub -> GitHub Actions -> Tests
                                                            |
                                         ROUGE : on corrige / VERT : on continue
                                                            |
            (plus tard) Build image -> Scan sécurité -> Déploiement -> Supervision

Aujourd'hui, chaque push sur main lance automatiquement les tests.
Si un test échoue, le pipeline passe au rouge et l'erreur est bloquée.

## Tableau

| Étape | Automatisée aujourd'hui ? | Outil ou séance où on l'ajoutera |
|---|---|---|
| Commit et push | Non, fait à la main | Git, GitHub |
| Lint (style, syntaxe) | Non | Ruff ou flake8 |
| Tests unitaires | Oui | unittest + GitHub Actions (séance 01) |
| Build d'une image | Non | Docker |
| Scan de sécurité | Non | Trivy, Dependabot |
| Déploiement staging / prod | Non | GitHub Actions + serveur |
| Supervision | Non | Prometheus, Grafana |
