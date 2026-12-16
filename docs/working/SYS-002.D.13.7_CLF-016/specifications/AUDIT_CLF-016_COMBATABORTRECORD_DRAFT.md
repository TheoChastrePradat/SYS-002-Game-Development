# SYS-002.D.13.7 — CLF-016
## Audit technique 02 — `CombatAbortRecord`

**Version :** audit draft 0.1  
**Date :** 16 décembre 2026  
**Statut :** `draft_under_review`  
**Schéma audité :** `CombatAbortRecord` dans `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md`  
**Implémentation :** `not_started`  
**Tests :** `not_executed`

> Cet audit formule des constats et recommandations. Aucun des arbitrages ABR-DEC ci-dessous n'est ratifié. Il préserve les décisions déjà approuvées sur le modèle B, la séparation `ABORTED` / `CombatOutcome`, les transactions TX-01 à TX-05 et les décisions CP-DEC-01 à CP-DEC-08.

---

## 1. Objectif et frontière normative

`CombatAbortRecord` doit conserver une preuve technique cohérente de l'abandon définitif d'une instance `CombatId`, sans devenir un événement de domaine, un résultat de gameplay ou une autorité de réécriture du journal.

Il doit permettre de démontrer :

1. pourquoi l'instance est devenue irrécupérable ;
2. quelles bases durables et quels checkpoints ont été examinés ;
3. quelles voies de récupération ont été tentées et dans quel ordre ;
4. quel est le dernier point durable dont l'intégrité a réellement été vérifiée ;
5. que le passage à `ABORTED` et le dossier d'abandon sont cohérents et idempotents ;
6. qu'aucun `CombatResult`, `COMBAT_FINALIZED`, règlement normal ou changement de progression n'a été produit par le seul abandon.

Le `DomainEventLog` reste immuable et autoritaire pour les faits de domaine. Le `CombatAbortRecord` appartient à un registre technique séparé.

## 2. Références normatives

- `CLF-016-R02` : `ABORTED` est un état terminal de cycle de vie, exclu de `OutcomeKind` et `CombatOutcome` ; aucun `CombatResult` ni `COMBAT_FINALIZED`.
- `CLF-016-R07` : record d'abandon corrélé de manière unique au `CombatId`, hors journal de domaine, traçabilité technique et isolation des effets externes.
- `TX-01` à `TX-05` : frontières transactionnelles distinctes, idempotence, mono-écrivain/fencing, admission causale atomique et candidat non publiable avant `FinalCommit`.
- `CP-DEC-01` : `CombatId` est l'identifiant unique de l'instance runtime.
- `CP-DEC-03` : `CommitSequence` et `ExecutionOrdinal` sont des espaces distincts ; frontières de commit et positions de journal explicites.
- `CP-DEC-08` : versionnement de la politique d'ordre des événements et portée d'intégrité explicite pour les checkpoints.
- `CORE-008`, `CORE-010`, `SCHED-016` à `SCHED-018` : séparation domaine/diagnostic, identités et ordonnancement déterministes, versions et reproductibilité.

## 3. Verdict synthétique

Le schéma draft 0.1 possède les grandes familles d'information nécessaires, mais il ne permet pas encore de démontrer de manière suffisamment précise la causalité de l'abandon ni la complétude de la procédure de récupération.

Les risques principaux sont :

1. confusion entre dernier événement, dernier commit et dernier point vérifié ;
2. atomicité logique insuffisamment représentée entre `CombatLifecycleStatus = ABORTED` et l'enregistrement du dossier ;
3. évaluations de checkpoints trop peu détaillées pour justifier l'exhaustion des voies de restauration ;
4. sémantique relative et non stable de `LATEST_CHECKPOINT` / `PREVIOUS_CHECKPOINT` ;
5. confusion possible entre cause racine, phase de détection et échec d'une tentative de récupération ;
6. versionnement et intégrité du dossier technique insuffisamment spécifiés ;
7. champs techniques susceptibles d'être interprétés à tort comme une preuve de gameplay ou une source d'ordre.

Aucune technologie de persistance, base de données, transaction distribuée, cryptographie ou rétention n'est choisie par cet audit.

---

## 4. Audit détaillé

### ABR-AUD-001 — Identité et unicité du dossier terminal

**Constat :** `AbortRecordId` et `CombatId` sont présents ; `ABR-INV-002` recommande au plus un record terminal par combat. La règle d'identité idempotente n'est toutefois pas explicitée dans le schéma.

**Risque :** une répétition de la demande d'abandon, notamment après perte d'accusé de réception, pourrait créer plusieurs dossiers concurrents ou produire un contenu différent sous une même identité.

**Recommandation :** conserver `CombatId` comme clé de corrélation unique de l'instance et imposer au plus un `CombatAbortRecord` terminal par `CombatId`. La répétition du même commit d'abandon doit restituer le record existant ; une même identité de commit avec un contenu canonique différent doit être un conflit d'intégrité. Ne pas introduire un `CombatInstanceId` alias.

**Statut :** `proposed_not_ratified`.

### ABR-AUD-002 — Atomicité logique entre `ABORTED` et le record

**Constat :** la section 4.4 indique déjà que le statut `ABORTED` et le dossier doivent former une opération logique atomique, y compris si les stockages physiques sont séparés. Le schéma ne porte cependant aucune identité explicite de cette opération terminale.

**Risque :** l'instance pourrait être visible comme `ABORTED` sans record durable, ou un record pourrait exister alors que l'instance n'a pas atteint son état terminal. Une reprise après perte d'accusé pourrait aussi dupliquer le dossier.

**Recommandation :** représenter un `AbortCommitId` stable, distinct de `AbortRecordId`, ou démontrer que l'identité du record joue explicitement ce rôle. Définir la frontière logique de commit et les garanties de lecture : aucun état `ABORTED` durable sans record durable correspondant, et aucun record terminal contradictoire avec le statut de l'instance. Le choix du protocole physique de coordination reste hors périmètre.

**Statut :** `proposed_not_ratified`.

### ABR-AUD-003 — Sémantique de `LastVerifiedDurablePoint`

**Constat :** le schéma utilise `VerificationStatus = VERIFIED_PREFIX | NO_VERIFIED_PREFIX` avec un ordinal, un hash et un transaction ID optionnels. Il ne distingue pas explicitement un point `GENESIS` vérifié, un point `POST_COMMIT`, ni une position de journal `EMPTY` ou `EVENT_PREFIX`.

**Risque :** l'absence d'événement pourrait être confondue avec l'absence de toute base durable vérifiée. Le record pourrait également mélanger `ExecutionOrdinal` et `CommitSequence`, ou ne pas identifier si le point vérifié provient d'un checkpoint ou d'un rejeu complet.

**Recommandation :** aligner `LastVerifiedDurablePoint` sur les dimensions de `CaptureBoundary` approuvées pour `CombatCheckpoint` :

```text
LastVerifiedDurablePoint
├── VerificationStatus: VERIFIED | NO_VERIFIED_POINT
├── RecoveryBaseKind: CHECKPOINT | FULL_REPLAY | NONE
├── CheckpointId: Optional<OpaqueId>
├── CheckpointSequence: Optional<CheckpointSequence>
├── BoundaryKind: Optional<GENESIS | POST_COMMIT>
├── TransactionId: Optional<OpaqueId>
├── CommitSequence: Optional<CommitSequence>
└── JournalPosition
    ├── PositionKind: EMPTY | EVENT_PREFIX
    ├── LastEventExecutionOrdinal: Optional<ExecutionOrdinal>
    └── LastEventHash: Optional<HashDigest>
```

Les combinaisons autorisées doivent être contraintes : un point `VERIFIED` peut être un `GENESIS` avec journal `EMPTY`; `NO_VERIFIED_POINT` ne porte aucune position ou identité de base prétendument vérifiée. `RecoveryBaseKind` doit identifier la provenance, sans faire de la provenance une autorité supérieure au journal.

**Statut :** `proposed_not_ratified`.

### ABR-AUD-004 — Preuve des évaluations de checkpoints

**Constat :** `EvaluatedCheckpoints` ne conserve actuellement que `CheckpointId`, `CheckpointSequence`, `ValidationStatus` et un code de rejet optionnel.

**Risque :** le dossier ne peut pas démontrer quel contenu exact a été évalué, selon quelle politique, ni à quelle tentative de récupération l'évaluation appartient. Une simple liste ne suffit pas non plus à prouver l'ordre d'examen décroissant exigé par la stratégie de fallback.

**Recommandation :** enrichir chaque évaluation avec un `EvaluationOrdinal`, le `RecoveryAttemptId` associé, le `CheckpointContentHash` observé et la `ValidationPolicyVersion`. Conserver `ValidationStatus = ACCEPTED | REJECTED` et un `RejectionCode` obligatoire pour tout rejet. La liste est ordonnée par `EvaluationOrdinal`, pas par horodatage technique. Les preuves détaillées peuvent être référencées séparément, sans être requises pour reconstruire le combat.

**Statut :** `proposed_not_ratified`.

### ABR-AUD-005 — Identité et sémantique des tentatives de récupération

**Constat :** `LATEST_CHECKPOINT` et `PREVIOUS_CHECKPOINT` décrivent une position relative dans une liste, qui peut changer si un checkpoint supplémentaire apparaît. `FULL_REPLAY` ne précise pas explicitement la base et le préfixe d'entrées utilisés.

**Risque :** une tentative historique pourrait être interprétée différemment après coup. L'ordre des tentatives pourrait aussi être inféré depuis `StartedAtUtc`, alors que l'heure système ne garantit pas l'ordre logique.

**Recommandation :** utiliser des chemins stables `CHECKPOINT_RESTORE` et `FULL_REPLAY`. Pour `CHECKPOINT_RESTORE`, `SourceCheckpointId` et `CheckpointSequence` sont obligatoires. Pour `FULL_REPLAY`, une référence d'entrées initiales immuable et le point de départ `GENESIS` sont obligatoires. Ajouter un `AttemptOrdinal` strictement croissant dans le dossier. Les statuts `SUCCEEDED`, `FAILED` et `ABANDONED` restent possibles pour conserver les tentatives antérieures réussies avant un abandon ultérieur ; le dernier essai ayant établi l'irrécupérabilité doit être identifiable.

**Statut :** `proposed_not_ratified`.

### ABR-AUD-006 — Cause racine, phase de détection et échec de tentative

**Constat :** `AbortReasonCode`, `FailurePhase` et `RecoveryAttemptSummary.FailureCode` coexistent, mais leurs domaines sémantiques ne sont pas séparés dans la spécification.

**Risque :** le même code pourrait représenter tantôt la cause initiale, tantôt l'étape qui a échoué, tantôt le fait qu'aucune voie de récupération ne subsiste. Cela rendrait les statistiques d'incident et les diagnostics ambigus.

**Recommandation :** définir explicitement :

- `RootCauseCode` : cause technique racine établie, si elle est connue ;
- `AbortReasonCode` : classification terminale justifiant le passage à `ABORTED` ;
- `FailurePhase` : phase où l'impossibilité de poursuivre ou de restaurer a été établie ;
- `RecoveryFailureCode` : motif propre à une tentative particulière.

Ne pas inférer un forfait, une déconnexion, un timeout ou un abandon volontaire à partir d'un code technique. Les catégories exactes et leur hiérarchie restent à valider.

**Statut :** `proposed_not_ratified`.

### ABR-AUD-007 — Versionnement déterministe et intégrité du dossier

**Constat :** le `VersionEnvelope` existant ne comporte pas `EventOrderingPolicyVersion` ; le dossier n'a pas de manifeste d'intégrité propre alors qu'il constitue la preuve technique de l'abandon.

**Risque :** l'analyse ultérieure ne pourrait pas établir quelles règles d'ordre et de RNG s'appliquaient, ni démontrer que le record n'a pas été modifié après son commit. Le schéma porte en outre `VersionEnvelope.SchemaVersion` et `RecordSchemaVersion`, qui semblent désigner la même version et risquent de diverger.

**Recommandation :** inclure `EventOrderingPolicyVersion` dans le `VersionEnvelope`, conformément à `CP-DEC-08`. Ajouter un manifeste `Integrity` avec `CanonicalizationVersion`, `ContentHash` et éventuellement `PayloadReference`. Conserver une seule source de vérité pour la version du schéma : `VersionEnvelope.SchemaVersion` peut jouer ce rôle ; le champ redondant `RecordSchemaVersion` doit alors être supprimé ou explicitement réinterprété. Le hash couvre l'identité du record, le `CombatId`, les décisions de récupération, le dernier point vérifié et les versions ; il exclut son propre champ de hash. Le contenu externe, s'il existe, doit être immuable et vérifié avant que le record soit considéré durable. Le choix de l'algorithme cryptographique reste ouvert.

**Statut :** `proposed_not_ratified`.

### ABR-AUD-008 — Champs de diagnostic et timestamps techniques

**Constat :** `WriterEpochAtFailure`, `DiagnosticReference`, `OccurredAtUtc` et `RecordedAtUtc` sont présents ou proposés sans préciser leurs limites d'usage.

**Risque :** un timestamp technique pourrait être utilisé pour ordonner les tentatives ou les faits de domaine ; un epoch pourrait être pris à tort pour une autorisation d'écriture ; un diagnostic pourrait devenir une dépendance obligatoire à la récupération.

**Recommandation :** conserver ces champs comme métadonnées d'audit uniquement :

- `WriterEpochAtFailure` rapporte l'époque observée ; il ne restaure aucune autorité d'écriture ;
- `DiagnosticReference` est facultatif, soumis à une politique de confidentialité/rétention, et ne constitue jamais une source de vérité du domaine ;
- `OccurredAtUtc` et `RecordedAtUtc` décrivent respectivement le constat d'irrécupérabilité et la durabilité du dossier, sans déterminer l'ordre logique ;
- l'ordre des évaluations et tentatives repose sur des ordinals stables.

**Statut :** `proposed_not_ratified`.

---

## 5. Invariants complémentaires proposés

| ID | Invariant proposé |
|---|---|
| `ABR-INV-011` | Le commit d'abandon est idempotent : même identité et même contenu restituent le record existant ; contenu différent sous la même identité = conflit d'intégrité. |
| `ABR-INV-012` | Aucun `CombatLifecycleStatus = ABORTED` durable n'est observable sans `CombatAbortRecord` durable correspondant. |
| `ABR-INV-013` | Un record terminal d'abandon par `CombatId` au maximum ; le record et l'état terminal sont mutuellement cohérents. |
| `ABR-INV-014` | Le dernier point vérifié distingue `GENESIS` vérifié, `POST_COMMIT` vérifié et absence de point vérifiable. |
| `ABR-INV-015` | `CommitSequence` et `ExecutionOrdinal` ne sont jamais confondus dans le dernier point durable. |
| `ABR-INV-016` | Toute évaluation de checkpoint identifie le contenu évalué, sa politique de validation, sa tentative et son ordre. |
| `ABR-INV-017` | Les tentatives de récupération sont ordonnées par `AttemptOrdinal`, pas par timestamp UTC. |
| `ABR-INV-018` | `CHECKPOINT_RESTORE` référence un checkpoint exact ; `FULL_REPLAY` référence les entrées initiales et part de `GENESIS`. |
| `ABR-INV-019` | Cause racine, motif terminal, phase de détection et échec d'une tentative sont des dimensions distinctes. |
| `ABR-INV-020` | Le `VersionEnvelope` inclut la version de politique d'ordre des événements. |
| `ABR-INV-021` | Le dossier durable possède une preuve d'intégrité propre ; les diagnostics ne sont jamais une autorité de domaine. |
| `ABR-INV-022` | Les champs UTC et `WriterEpochAtFailure` sont des métadonnées d'audit, jamais des clés d'ordre ou des autorisations de reprise. |

---

## 6. Points à arbitrer par le propriétaire

Les huit recommandations ci-dessous sont proposées pour arbitrage. Elles ne sont pas ratifiées par la seule présence de ce document.

1. **ABR-DEC-01 — Identité et idempotence :** au plus un record terminal par `CombatId`, commit d'abandon idempotent et conflit si même identité avec contenu différent.
2. **ABR-DEC-02 — Commit terminal :** représenter explicitement l'identité du commit d'abandon et garantir l'atomicité logique entre `ABORTED` et le record durable.
3. **ABR-DEC-03 — Dernier point vérifié :** aligner le record sur les dimensions `GENESIS` / `POST_COMMIT`, `EMPTY` / `EVENT_PREFIX`, `CommitSequence` / `ExecutionOrdinal`, et tracer la provenance checkpoint ou rejeu complet.
4. **ABR-DEC-04 — Évaluations :** enrichir les évaluations avec ordinal, tentative, hash du checkpoint et version de politique ; conserver le code de rejet.
5. **ABR-DEC-05 — Tentatives :** remplacer les chemins relatifs `LATEST_CHECKPOINT` / `PREVIOUS_CHECKPOINT` par `CHECKPOINT_RESTORE` / `FULL_REPLAY`, avec références de base explicites et `AttemptOrdinal`.
6. **ABR-DEC-06 — Taxonomie :** séparer cause racine, motif terminal d'abandon, phase de détection et échec propre à chaque tentative.
7. **ABR-DEC-07 — Versionnement et intégrité :** ajouter `EventOrderingPolicyVersion` et un manifeste d'intégrité propre au record.
8. **ABR-DEC-08 — Diagnostics :** préciser que timestamps, writer epoch et diagnostics sont des métadonnées non autoritaires ; ordonner les tentatives par ordinals.

## 7. Statut après cet audit

| Élément | Statut |
|---|---|
| Principe `CombatAbortRecord` distinct du `DomainEventLog` | `approved` |
| Séparation `ABORTED` / `CombatOutcome` | `approved` |
| Schéma `CombatAbortRecord` draft 0.1 | `draft_under_review` |
| Recommandations `ABR-AUD-001` à `ABR-AUD-008` | `proposed_not_ratified` |
| Invariants `ABR-INV-011` à `ABR-INV-022` | `proposed_not_ratified` |
| Schémas `TerminalStateSnapshot`, `FinalizationCandidate`, `CombatResult` | `pending_audit` |
| Contrat global CLF-016 | `pending_validation` |
| Implémentation | `not_started` |
| Tests | `not_executed` |

## 8. Sources documentaires

- `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md`
- `SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md`
- `DECISION_SYS-002.D.13.7_CLF-016_STRUCTURE_7_CLAUSES_APPROVED.md`
- `DECISION_SYS-002.D.13.7_CLF-016_FRONTIERES_TRANSACTIONNELLES_APPROUVEES.md`
- `DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md`
- `gdd__chapitres__13_shared_combat_engine_contrats_transversaux.md`
- `gdd__annexes__SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md`