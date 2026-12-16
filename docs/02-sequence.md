# Échanges entre composants

## Question traitée et périmètre

Ce document modélise les échanges synchrones entre les composants lors d'une demande de réservation sur **Bibi Séjours**, avec contrôle des dates, création conditionnelle `EN_ATTENTE` et réponse immédiate du paiement. Il ne couvre ni l'abandon client, ni l'expiration après 15 minutes, ni la fin du séjour.

## Diagramme

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Navigateur
    participant API
    participant Stockage
    participant Paiement

    Client->>Navigateur: Choisir logement et dates
    Navigateur->>API: Envoyer demande (logement, dates)
    API->>API: Controler dates (depart > arrivee)

    alt Dates invalides
        API-->>Navigateur: Erreur dates invalides
        Navigateur-->>Client: Demander correction des dates
    else Dates valides
        API->>Stockage: creerSiDisponible(logement, dates)
        alt Logement indisponible
            Stockage-->>API: Indisponible
            API-->>Navigateur: Refus (logement indisponible)
            Navigateur-->>Client: Afficher indisponibilite
        else Disponible et cree EN_ATTENTE
            Stockage-->>API: Reservation EN_ATTENTE (dates bloquees)
            API->>Paiement: Demander paiement (montantCentimes)
            alt Paiement accepte
                Paiement-->>API: Accepte
                API->>Stockage: Enregistrer etat CONFIRMEE
                Stockage-->>API: Confirmation persistee
                API-->>Navigateur: Reservation confirmee
                Navigateur-->>Client: Afficher confirmation
            else Paiement refuse
                Paiement-->>API: Refuse
                API->>Stockage: Enregistrer etat REFUSEE et liberer dates
                Stockage-->>API: Refus et liberation persistes
                API-->>Navigateur: Paiement refuse
                Navigateur-->>Client: Afficher refus et proposer nouvelle reservation
            end
        end
    end
```

## Responsabilités et justification

Le **Client** saisit son choix et reçoit le retour utilisateur ; le **Navigateur** transmet la demande et affiche l'écran correspondant sans accéder directement au stockage ni au prestataire de paiement ; l'**API** orchestre la validation des dates, l'appel à la création conditionnelle et la suite selon le résultat du paiement ; le **Stockage** assure la persistance et exécute l'opération atomique `creerSiDisponible` ainsi que les mises à jour d'état et de disponibilité (c'est un service de persistance abstrait ici, sans requête SQL) ; **Paiement** traite la tentative de paiement et renvoie l'acceptation ou le refus. Contrairement au flowchart de l'exercice 1 (centré sur l'enchaînement des décisions et étapes du parcours), le diagramme de séquence met en évidence l'ordre chronologique des messages et la répartition des responsabilités entre acteurs et services[cite: 3, 6].

## Vérification

- **Règles couvertes :** R01 à R05 et R10[cite: 3].
- **Messages relus :** aucun accès direct du navigateur au stockage ou au paiement ; aucun appel au paiement si les dates sont invalides ou le logement indisponible ; chaque `alt` est fermé par `end` ; la persistance précède la réponse au client[cite: 3, 6].
- **Environnement de rendu :** Aperçu Markdown intégré de VS Code (`Ctrl+Shift+V`)[cite: 3].