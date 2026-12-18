# Bibi Séjours — Documentation de réservation

Auteur : MLA (lala527).

**Objectif et limites :** Ce dépôt documente le fonctionnement métier et technique du parcours de réservation du site fictif **Bibi Séjours** (règles R01 à R10) à l'aide de diagrammes Mermaid versionnés.

Le modèle couvre le parcours interactif (succès et erreurs) ainsi que, dans les vues d'états et de classes, l'abandon, l'expiration et la fin de séjour : le calcul tarifaire, les comptes utilisateurs, le paiement réel, les réponses tardives et la concurrence en base de données sont hors périmètre.

## Navigation

- [Parcours](docs/01-parcours.md)
- [Séquence](docs/02-sequence.md)
- [États](docs/03-etats.md)
- [Classes](docs/04-classes.md)
- [Vérifications et revue](docs/05-verification.md)

## Environnement de rendu

- **Outil :** Visual Studio Code (aperçu Markdown intégré `Ctrl+Shift+V`).
- **Plateforme cible et date de vérification :** GitHub (`lala527/TP-Mermaid-planning`), vérifié le 18/12/2026.

## État du travail

Les quatre diagrammes principaux, les corrections de débogage, les scénarios de test, la matrice de traçabilité R01–R10 et l'auto-revue sont complétés. Les scénarios décrits sont des spécifications de tests, non des résultats de tests exécutés.