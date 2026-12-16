# Vérifications, cohérence et revue

## Questions de découverte

```mermaid
flowchart TD
    A["Verifier la demande"] --> B{"Demande complete ?"}
    B -->|Oui| E["Verifier disponibilite"]
    E --> C["Examiner la demande"]
    B -->|Non| D["Demander des precisions"]
```

## Questions de découverte

1. **Identifiant et libellé :** L'identifiant (`A`, `B`) sert à référencer le nœud dans les liaisons (`-->`) et reste stable si l'on modifie le texte ; le libellé (`"Lire la demande"`) est uniquement le texte affiché dans le diagramme.
2. **Source et capture :** Conserver la source textuelle permet de versionner le diagramme avec Git, de lire les modifications dans un `git diff`, de corriger facilement le schéma sans tout redessiner et d'éviter la perte de netteté d'une image.
3. **Erreur syntaxique et erreur métier :** Une erreur syntaxique empêche Mermaid d'analyser ou d'afficher correctement le schéma (ex. oublier l'accolade fermante `}` sur `B{"Dates valides ?"}`). Une erreur métier produit un schéma valide techniquement mais faux par rapport aux règles du projet (ex. passer une réservation à `CONFIRMEE` après un paiement refusé)[cite: 3, 4, 9].
1. Identifiant et libellé : à compléter.
2. Source et capture : à compléter.
3. Erreur syntaxique et erreur métier : à compléter.

## Diagnostics et corrections

Pour chaque extrait A, B et C : code initial, diagnostic, correction et justification.

## Scénarios de vérification

Au moins huit lignes ; préciser qu’il ne s’agit pas de résultats de tests exécutés.

| ID | Règle | Précondition et entrée ou événement | Résultat observable attendu | Diagramme |
| --- | --- | --- | --- | --- |
| T01 | À compléter | À compléter | À compléter | À compléter |

## Traçabilité

| Règle | Emplacement et couverture | Scénario |
| --- | --- | --- |
| R01 | À compléter | À compléter |
| R02 | À compléter | À compléter |
| R03 | À compléter | À compléter |
| R04 | À compléter | À compléter |
| R05 | À compléter | À compléter |
| R06 | À compléter | À compléter |
| R07 | À compléter | À compléter |
| R08 | À compléter | À compléter |
| R09 | À compléter | À compléter |
| R10 | À compléter | À compléter |

## Revue

Relecteur ou mention auto-revue : à compléter.

Emplacement, observation, raison, proposition, décision et nouvelle vérification : à compléter.

## Aides utilisées

Documentation, indices et éventuelle IA si autorisée : à compléter.
