# Cycle de vie d’une réservation

## Objet suivi et périmètre

Ce document décrit le cycle de vie d'une **seule réservation** sur **Bibi Séjours**, depuis sa création à l'état `EN_ATTENTE` jusqu'à ses issues (règles R03 à R08). La saisie des dates, le contrôle initial et le refus pour indisponibilité avant création n'ont pas créé de réservation et ne figurent pas comme états initiaux[cite: 3, 7].

## Diagramme

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE : creerSiDisponible (dates bloquees)
    EN_ATTENTE --> CONFIRMEE : paiement accepte
    EN_ATTENTE --> REFUSEE : paiement refuse (dates liberees)
    EN_ATTENTE --> ANNULEE : abandon client (dates liberees)
    EN_ATTENTE --> EXPIREE : delai 15 min depasse (dates liberees)
    CONFIRMEE --> TERMINEE : fin du sejour

    REFUSEE --> [*]
    ANNULEE --> [*]
    EXPIREE --> [*]
    TERMINEE --> [*]
```

## Blocage et libération des dates

| État de la réservation | Disponibilité des dates du logement | Nature terminale |
| --- | --- | --- |
| `EN_ATTENTE` | Bloquées provisoirement (R03) | Non |
| `CONFIRMEE` | Bloquées pour le séjour (R04, R08) | Non |
| `REFUSEE` | Libérées (R05) | Oui (sans transition sortante) |
| `ANNULEE` | Libérées (R06) | Oui (sans transition sortante) |
| `EXPIREE` | Libérées (R07) | Oui (sans transition sortante) |
| `TERMINEE` | Séjour achevé, dates non bloquantes (R08) | Oui (sans transition sortante)[cite: 3, 7] |

Un état final (`REFUSEE`, `ANNULEE`, `EXPIREE`, `TERMINEE`) signifie qu'aucune transition sortante n'existe dans ce modèle pour cette réservation ; cela n'efface pas les données enregistrées[cite: 3].

## Réponses aux questions

- **Pourquoi « Vérifier les dates » n'est-il pas un état de réservation dans ce modèle ?** Parce que la vérification des dates précède la création de la réservation : si les dates sont invalides ou le logement indisponible, aucune réservation n'est créée[cite: 3].
- **Peut-on représenter une demande invalide par une réservation `REFUSEE` ?** Non : `REFUSEE` correspond à une réservation déjà créée en `EN_ATTENTE` dont la tentative de paiement a été refusée (R05), alors qu'une demande invalide ou indisponible ne produit aucune réservation (R01, R02)[cite: 3].
- **Que se passe-t-il si le client veut réessayer après un refus ?** Comme la réservation passe à `REFUSEE` avec libération des dates et n'a pas de transition sortante, le client doit initier une **nouvelle réservation** (R05)[cite: 3].

## Vérification

- **Règles couvertes :** R03 à R08[cite: 3].
- **Environnement de rendu :** Aperçu Markdown intégré de VS Code (`Ctrl+Shift+V`)[cite: 3].