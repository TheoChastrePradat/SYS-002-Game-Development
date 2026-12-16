# SYS-002.D.13.7 — CLF-016
## Décision propriétaire — approbation des recommandations de l'audit `CombatCheckpoint`

**Identifiant de décision :** `SYS-002.D.13.7.CLF-016.CP-DEC`  
**Date :** 16 décembre 2026  
**Nature :** `APPROBATION_EXPLICITE`  
**Objet :** recommandations CP-AUD-001 à CP-AUD-009 et invariants CP-INV-013 à CP-INV-025  
**Document source :** `AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md`  
**Schéma cible :** `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md`

## 1. Réponse exacte du propriétaire

« Je valide les décisions. »

L'arbitrage transmis énumère explicitement les huit décisions `CP-DEC-01` à `CP-DEC-08` comme acceptées, sans réserve.

## 2. Décisions approuvées

| ID | Décision approuvée |
|---|---|
| `CP-DEC-01` | Retenir `CombatId` comme identifiant unique de l'instance runtime ; ne pas conserver `CombatInstanceId` comme alias concurrent. |
| `CP-DEC-02` | Ajouter une référence immuable aux entrées déterministes initiales : graine, état initial, configuration, opérations initiales et flux de commandes. |
| `CP-DEC-03` | Ajouter `CommitSequence`, distinct de l'ordinal d'événement, et représenter explicitement `GENESIS` / `POST_COMMIT` ainsi que `EMPTY` / `EVENT_PREFIX`. |
| `CP-DEC-04` | Préserver les snapshots offensifs immuables, la progression d'attaque Pal et les phases de ticks ; reconstruire les statistiques dérivées depuis les contributions versionnées. |
| `CP-DEC-05` | Séparer les opérations programmées des réactions immédiates admises, conserver `CurrentReactionChainId` et définir un curseur de phase reprenable. |
| `CP-DEC-06` | Utiliser un registre durable des décisions RNG lié aux transactions ; stocker un curseur d'intégrité dans le checkpoint plutôt qu'un historique complet non borné. |
| `CP-DEC-07` | Référencer le flux durable de commandes et distinguer les commandes acceptées des commandes appliquées. |
| `CP-DEC-08` | Ajouter `EventOrderingPolicyVersion` et définir la portée du hash ainsi que l'unicité de la représentation inline/externe. |

## 3. Portée normative exacte

Sont approuvés :

1. les huit décisions `CP-DEC-01` à `CP-DEC-08` dans leur formulation ci-dessus ;
2. les recommandations techniques `CP-AUD-001` à `CP-AUD-009` correspondantes ;
3. les invariants complémentaires `CP-INV-013` à `CP-INV-025` dans le document d'audit ;
4. l'intégration de ces décisions dans une nouvelle révision du schéma `CombatCheckpoint`.

Ne sont **pas** approuvés par cette décision :

- la validation finale du schéma `CombatCheckpoint` après revue de cohérence ;
- les schémas `CombatAbortRecord`, `TerminalStateSnapshot`, `FinalizationCandidate` et `CombatResult` ;
- l'algorithme cryptographique concret ou le format de canonicalisation ;
- la matrice de compatibilité et de migration des versions ;
- les choix technologiques de stockage, de sérialisation ou de compression ;
- la cadence, la rétention et la compaction des checkpoints ;
- l'implémentation et l'exécution des tests.

## 4. Conséquences documentaires

- `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md` passe en draft 0.2 et intègre CP-DEC-01 à CP-DEC-08.
- `SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md` est alignée sur le schéma fonctionnel révisé en draft 0.3.
- `AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md` passe en audit 0.2 ; les recommandations sont marquées acceptées et intégrées.
- Le schéma `CombatCheckpoint` reste `pending_coherence_review` jusqu'à l'examen de la révision 0.2.
- L'audit suivant porte sur `CombatAbortRecord`.

## 5. Statuts

| Élément | Statut |
|---|---|
| CP-DEC-01 à CP-DEC-08 | `approved` |
| CP-AUD-001 à CP-AUD-009 | `accepted_and_integrated` |
| CP-INV-013 à CP-INV-025 | `approved` |
| Schéma CombatCheckpoint draft 0.2 | `pending_coherence_review` |
| Implémentation | `not_started` |
| Tests | `not_executed` |