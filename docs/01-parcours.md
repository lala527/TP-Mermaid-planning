# Parcours de réservation

## Question traitée et périmètre

Ce document modélise le parcours interactif d'un client souhaitant réserver un logement sur **Bibi Séjours**, depuis le choix des dates jusqu'au résultat immédiat du paiement.
**Limite de périmètre :** ce diagramme couvre uniquement le flux interactif synchrone (règles R01 à R05). L'abandon par le client (R06), l'expiration après 15 minutes (R07) et la fin de séjour (R08) sont modélisés dans le diagramme d'états (`docs/03-etats.md`).

## Diagramme

```mermaid
flowchart TD
    A["Choisir logement et dates"] --> B{"Depart strictement apres arrivee ?"}
    B -->|Non| C["Afficher erreur et demander correction"]
    C --> A
    B -->|Oui| D{"creerSiDisponible : logement disponible ?"}
    D -->|Non| E["Refuser la demande (aucune reservation creee)"]
    D -->|Oui| F["Meme operation : creer reservation EN_ATTENTE et bloquer les dates"]
    F --> G["Effectuer la tentative de paiement"]
    G --> H{"Paiement accepte ?"}
    H -->|Oui| I["Passer la reservation a CONFIRMEE et afficher la confirmation"]
    H -->|Non| J["Passer la reservation a REFUSEE et liberer les dates"]
```

## Lecture et justification

Ce parcours empêche toute confirmation prématurée grâce à trois verrous successifs : d'abord la validation syntaxique et chronologique des dates (R01) qui boucle vers la saisie en cas d'erreur, ensuite le contrôle de disponibilité du logement (R02) qui stoppe le processus sans créer de réservation ni déclencher de paiement, et enfin la création intermédiaire en état `EN_ATTENTE` avec blocage provisoire des dates (R03) avant toute tentative de paiement. Une réservation ne devient `CONFIRMEE` qu'après une réponse positive du prestataire de paiement (R04). En cas de refus de paiement (R05), le flux bascule vers `REFUSEE` avec libération immédiate des dates, sans aucun chemin permettant d'atteindre la confirmation.

## Vérification

- **Règles couvertes :** R01 (validation des dates et correction), R02 (indisponibilité sans paiement), R03 (création `EN_ATTENTE` et blocage provisoire), R04 (confirmation après paiement accepté), R05 (refus et libération des dates).
- **Chemins relus :**
  1. Dates invalides -> boucle de correction sans création ni paiement.
  2. Dates indisponibles -> arrêt immédiat sans création ni paiement.
  3. Paiement accepté -> passage par `EN_ATTENTE` puis `CONFIRMEE`.
  4. Paiement refusé -> passage par `EN_ATTENTE` puis `REFUSEE` avec libération des dates (aucun accès à `CONFIRMEE`).
- **Environnement de rendu :** Aperçu Markdown intégré de VS Code (`Ctrl+Shift+V`).