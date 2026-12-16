# Modèle métier

## Question traitée et périmètre

Ce document présente le modèle objet métier de **Bibi Séjours** centré sur le client, le logement, la réservation et le paiement (règles R03 à R09). Il ne représente ni l'API, ni le navigateur, ni un schéma relationnel de base de données[cite: 3, 8].

## Diagramme

```mermaid
classDiagram
    class Client {
        +String identifiant
        +String nom
        +String email
    }

    class Logement {
        +String identifiant
        +String titre
        +String ville
    }

    class Reservation {
        +String identifiant
        +Date dateArrivee
        +Date dateDepart
        +String statut
        +int montantCentimes
        +confirmer()
        +refuser()
        +annuler()
        +expirer()
        +terminer()
    }

    class Paiement {
        +String identifiant
        +int montantCentimes
        +String resultat
    }

    Client "1" --> "0..*" Reservation : effectue
    Logement "1" --> "0..*" Reservation : concerne
    Reservation "1" --> "0..1" Paiement : associe
```

## Lecture des multiplicités

- **Client et Reservation :** un client peut effectuer de zéro à plusieurs réservations (`0..*`) ; chaque réservation est effectuée par exactement un client (`1`)[cite: 3, 8].
- **Logement et Reservation :** un logement peut être concerné par zéro à plusieurs réservations (`0..*`) ; chaque réservation concerne exactement un logement (`1`)[cite: 3, 8].
- **Reservation et Paiement :** une réservation est associée à zéro ou une tentative de paiement (`0..1`) ; chaque paiement appartient à exactement une réservation (`1`)[cite: 3, 8].

## Préconditions des méthodes

| Méthode de `Reservation` | Précondition métier | Effet attendu |
| --- | --- | --- |
| `confirmer()` | La réservation est actuellement `EN_ATTENTE` et le paiement est accepté[cite: 3, 8] | Passe à `CONFIRMEE` et maintient les dates bloquées[cite: 3, 7] |
| `refuser()` | La réservation est actuellement `EN_ATTENTE` et le paiement est refusé[cite: 3, 8] | Passe à `REFUSEE` et libère les dates[cite: 3, 7] |
| `annuler()` | La réservation est actuellement `EN_ATTENTE` et le client abandonne[cite: 3, 8] | Passe à `ANNULEE` et libère les dates[cite: 3, 7] |
| `expirer()` | La réservation est toujours `EN_ATTENTE` après le délai de 15 minutes[cite: 3, 8] | Passe à `EXPIREE` et libère les dates[cite: 3, 7] |
| `terminer()` | La réservation est `CONFIRMEE` et le séjour arrive à son terme[cite: 3, 8] | Passe à `TERMINEE` (état final sans transition sortante)[cite: 3, 7] |

## Justifications et limites

- **Statut de réservation vs résultat de paiement :** le statut de la réservation décrit l'état du cycle de vie de la location (`EN_ATTENTE`, `CONFIRMEE`, `REFUSEE`, `ANNULEE`, `EXPIREE`, `TERMINEE`), tandis que le résultat du paiement indique l'issue de la transaction financière (`accepte` ou `refuse`)[cite: 3, 8]. Une réservation peut rester `EN_ATTENTE` avant paiement ou devenir `ANNULEE` / `EXPIREE` sans paiement abouti[cite: 3, 8].
- **Association vs composition :** une association relie simplement deux classes et précise leurs multiplicités, alors que la composition exprime un lien fort de propriété/cycle de vie où l'élément enfant n'a pas de sens hors de l'objet parent[cite: 3, 8]. Toutes les associations ne sont donc pas des compositions[cite: 3, 8].

## Vérification

- **Règles couvertes :** R03 à R09[cite: 3, 8].
- **Environnement de rendu :** Aperçu Markdown intégré de VS Code (`Ctrl+Shift+V`)[cite: 3].