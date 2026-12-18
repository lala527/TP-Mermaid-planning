# Vérifications, cohérence et revue

## Questions de découverte

```mermaid
flowchart TD
    A["Verifier la demande"] --> B{"Demande complete ?"}
    B -->|Oui| E["Verifier disponibilite"]
    E --> C["Examiner la demande"]
    B -->|Non| D["Demander des precisions"]
```

1. **Identifiant et libellé :** l'identifiant (`A`, `B`) sert à référencer le nœud dans les liaisons (`-->`) et reste stable si l'on modifie le texte ; le libellé (`"Lire la demande"`) est uniquement le texte affiché dans le diagramme.
2. **Source et capture :** conserver la source textuelle permet de versionner le diagramme avec Git, de lire les modifications dans un `git diff`, de corriger le schéma sans tout redessiner et d'éviter la perte de netteté d'une image.
3. **Erreur syntaxique et erreur métier :** une erreur syntaxique empêche Mermaid d'analyser ou d'afficher le schéma (ex. oublier l'accolade fermante `}` sur `B{"Dates valides ?"}`). Une erreur métier produit un schéma techniquement valide mais faux par rapport aux règles (ex. passer une réservation à `CONFIRMEE` après un paiement refusé).

## Diagnostics et corrections
### Extrait A — Erreur de syntaxe

- **Code initial :**
  ```text
  flowchart TD
      A["Saisir les dates"] --> B{"Dates valides ?"
      B -->|Oui| C["Continuer"]
  ```

- **Diagnostic :** il manque l'accolade fermante `}` sur le nœud de décision `B{"Dates valides ?"}`.
- **Correction :**
  ```mermaid
  flowchart TD
      A["Saisir les dates"] --> B{"Dates valides ?"}
      B -->|Oui| C["Continuer"]
  ```
- **Justification :** fermer l'accolade `}` restaure une syntaxe Mermaid valide pour le losange de décision sans introduire de nouvelle règle métier.

### Extrait B — Contradiction métier

- **Code initial :**
  ```mermaid
  stateDiagram-v2
      [*] --> EN_ATTENTE
      EN_ATTENTE --> CONFIRMEE: paiement refuse
      CONFIRMEE --> TERMINEE: fin du sejour
      TERMINEE --> [*]
  ```
- **Diagnostic :** un paiement refusé fait passer une réservation `EN_ATTENTE` vers `CONFIRMEE`, ce qui contredit R04 (confirmation uniquement sur paiement accepté) et R05 (refus -> `REFUSEE` et libération des dates).
- **Correction :**
  ```mermaid
  stateDiagram-v2
      [*] --> EN_ATTENTE
      EN_ATTENTE --> CONFIRMEE: paiement accepte
      EN_ATTENTE --> REFUSEE: paiement refuse (dates liberees)
      CONFIRMEE --> TERMINEE: fin du sejour
      REFUSEE --> [*]
      TERMINEE --> [*]
  ```
- **Justification :** la confirmation n'est possible que sur paiement accepté et le refus mène à `REFUSEE` avec libération des dates. Ce fragment ne couvre pas tout le cycle de vie (abandon, expiration) ; voir le diagramme complet dans `docs/03-etats.md`.


### Extrait C — Multiplicité incorrecte

- **Code initial :**
  ```mermaid
  classDiagram
      Client "0..*" --> "1" Reservation : effectue
  ```
- **Diagnostic :** l'extrémité `"1"` côté `Reservation` indique qu'un client effectue une seule réservation et l'extrémité `"0..*"` côté `Client` indique qu'une réservation peut être associée à zéro ou plusieurs clients, ce qui contredit R09.
- **Correction :**
  ```mermaid
  classDiagram
      Client "1" --> "0..*" Reservation : effectue
  ```
- **Justification :** lecture dans les deux sens selon R09 : un client peut effectuer de zéro à plusieurs réservations (`0..*`), et chaque réservation appartient à exactement un client (`1`).

## Scénarios de vérification

*Note : ces scénarios constituent une préparation aux tests (spécifications) ; aucun site web n'a été exécuté ni testé en réel.*

| ID | Règle | Précondition et entrée ou événement | Résultat observable attendu | Diagramme |
| --- | --- | --- | --- | --- |
| T01 | R01 | Logement sélectionné ; date de départ égale ou antérieure à l'arrivée | Message demandant la correction des dates ; aucune réservation ni paiement créé | Parcours / Séquence |
| T02 | R02 | Dates valides ; logement déjà indisponible sur la période | Demande refusée avec message d'indisponibilité ; aucune réservation ni paiement créé | Parcours / Séquence |
| T03 | R03 | Dates valides et logement disponible ; opération `creerSiDisponible` | Réservation créée à l'état `EN_ATTENTE` ; dates bloquées provisoirement | Parcours / Séquence / États / Classes |
| T04 | R04 | Réservation `EN_ATTENTE` ; réponse de paiement acceptée | Statut mis à `CONFIRMEE` ; confirmation affichée au client ; dates maintenues bloquées | Parcours / Séquence / États / Classes |
| T05 | R05 | Réservation `EN_ATTENTE` ; réponse de paiement refusée | Statut mis à `REFUSEE` ; dates libérées ; refus affiché ; nouvelle réservation requise pour réessayer | Parcours / Séquence / États / Classes |
| T06 | R06 | Réservation `EN_ATTENTE` ; abandon par le client | Statut mis à `ANNULEE` ; dates libérées | États / Classes |
| T07 | R07 | Réservation `EN_ATTENTE` sans issue ; délai simulé de 15 minutes écoulé | Statut mis à `EXPIREE` ; dates libérées | États / Classes |
| T08 | R08 | Réservation `CONFIRMEE` ; événement de fin de séjour | Statut mis à `TERMINEE` ; aucune transition sortante autorisée | États / Classes |
| T09 | R04, R05, R08 | Réservation à l'état `REFUSEE` ; tentative de transition vers `CONFIRMEE` | Transition rejetée ; la réservation reste `REFUSEE` sans passer à `CONFIRMEE` | Parcours / États / Classes |
| T10 | R04, R09 | Réservation ayant déjà une tentative de paiement ; demande d'une seconde tentative | Seconde tentative rejetée ; une seule reste associée à la réservation | Classes |
| T11 | R09 | Un client réserve deux fois le même logement à des dates différentes, sans chevauchement | Deux réservations distinctes, chacune liée à un seul client et un seul logement | Classes |
| T12 | R10 | Demande de réservation valide avec paiement | Le navigateur n'échange qu'avec l'API ; seule l'API appelle le stockage et le prestataire | Séquence |

## Traçabilité

| Règle | Emplacement et couverture | Scénario |
| --- | --- | --- |
| R01 | `01-parcours.md` (validation dates + boucle correction), `02-sequence.md` (contrôle API avant stockage) | T01 |
| R02 | `01-parcours.md` (branche indisponible sans paiement), `02-sequence.md` (`creerSiDisponible` -> indisponible) | T02 |
| R03 | `01-parcours.md`, `02-sequence.md`, `03-etats.md` (état initial `EN_ATTENTE`), `04-classes.md` (`Reservation`) | T03 |
| R04 | `01-parcours.md`, `02-sequence.md` (persistance `CONFIRMEE`), `03-etats.md`, `04-classes.md` (`confirmer()`, `0..1` paiement) | T04, T09, T10 |
| R05 | `01-parcours.md`, `02-sequence.md` (persistance `REFUSEE` + libération), `03-etats.md`, `04-classes.md` (`refuser()`) | T05, T09 |
| R06 | `03-etats.md` (`EN_ATTENTE` -> `ANNULEE` + libération dates), `04-classes.md` (`annuler()`). Hors périmètre de `01` et `02` | T06 |
| R07 | `03-etats.md` (`EN_ATTENTE` -> `EXPIREE` après 15 min + libération), `04-classes.md` (`expirer()`). Hors périmètre de `01` et `02` | T07 |
| R08 | `03-etats.md` (`CONFIRMEE` -> `TERMINEE`, états finaux sans sortie), `04-classes.md` (`terminer()`) | T08, T09 |
| R09 | `04-classes.md` (associations et multiplicités `Client`, `Logement`, `Reservation`, `Paiement`) | T10, T11 |
| R10 | `02-sequence.md` (orchestration par `API`, aucun accès direct `Navigateur` vers `Stockage` ou `Paiement`) | T12 |

## Revue

- **Type de revue :** Auto-revue (aucun binôme disponible lors de la session).
- **Emplacement :** `docs/05-verification.md` (Extrait A) et ensemble des fichiers `docs/`.
- **Observation :** Le bloc « Code initial » de l'extrait A utilisait une balise `mermaid`, générant un message d'erreur `Parse error` dans le rendu final ; de plus, le périmètre limité des diagrammes 01 et 02 (absence d'abandon et d'expiration) pouvait prêter à confusion sans renvoi explicite vers `03-etats.md`.
- **Proposition et décision :** Retenues. Passage du bloc fautif de l'extrait A en bloc `text` pour afficher l'erreur proprement, et explicitation des limites de périmètre dans `README.md`, `01-parcours.md` et `02-sequence.md`.
- **Nouvelle vérification :** Relu dans l'aperçu Markdown VS Code (`Ctrl+Shift+V`) ; les 4 diagrammes principaux et les tableaux s'affichent sans erreur.

## Aides utilisées

- Sujet du TP (`TP_Mermaid_Sujet.md`) et documentation officielle Mermaid.
- Assistance IA (Gemini) utilisée pour structurer les étapes Git, vérifier la conformité des diagrammes aux règles R01–R10 et formuler les justifications ; chaque diagramme et tableau a été relu et validé dans VS Code.
- Assistance IA (Claude) utilisée pour relire le dépôt et proposer des corrections et des scénarios de test.
- Corrections apportées par moi : restauration des questions de découverte, précision de `creerSiDisponible` dans le parcours, ajout des scénarios T10 à T12, correction des limites du README, correction de l'extrait B.