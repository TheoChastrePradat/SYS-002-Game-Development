# SYS-002.D.13.7 — CLF-016
## Audit technique 02 — `CombatAbortRecord`

**Version :** audit 0.5  
**Date :** 16 décembre 2026  
**Statut :** `coherence_review_passed`  
**Schéma audité :** `CombatAbortRecord` dans `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md`  
**Implémentation :** `not_started`  
**Tests :** `not_executed`

> Cet audit a été arbitré par le propriétaire le 16 décembre 2026 : les huit décisions ABR-DEC-01 à ABR-DEC-08 sont approuvées sans réserve. Les recommandations ABR-AUD-001 à ABR-AUD-008 sont acceptées et intégrées dans le schéma de données draft 0.4. La revue de cohérence post-intégration du schéma est passée (révision 0.5). Les décisions déjà approuvées sur le modèle B, la séparation `ABORTED` / `CombatOutcome`, les transactions TX-01 à TX-05 et CP-DEC-01 à CP-DEC-08 sont préservées.
>
> **Révision 0.3 :** formalisation de l'arbitrage propriétaire ABR-DEC-01 à ABR-DEC-08, approbation des invariants ABR-INV-011 à ABR-INV-019 et ABR-INV-021 à ABR-INV-025, et intégration dans le schéma de données. ABR-INV-020 demeure hérité de CP-INV-023 approuvé. La révision ne clôt pas la revue de cohérence et n'autorise ni implémentation ni tests.
>
> **Révision 0.4 :** clarification de cohérence de la provenance d'un point vérifié issu de `FULL_REPLAY` via `SourceRecoveryAttemptId`, et de la disponibilité conditionnelle de `TargetBoundary` lorsqu'une tentative échoue avant de pouvoir l'établir. Aucune décision propriétaire n'est rouverte ; ces précisions empêchent de fabriquer une frontière cible ou de perdre la provenance d'un rejeu partiel.
>
> **Révision 0.5 :** revue de cohérence post-intégration effectuée. Les champs, relations, invariants et frontières sont cohérents avec `CombatCheckpoint`, le `VersionEnvelope` commun, les décisions transactionnelles et les clauses R02/R03/R07. Le schéma `CombatAbortRecord` draft 0.4 passe cette revue ; cela ne vaut ni ratification globale de CLF-016, ni autorisation d'implémentation ou de tests.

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
6. manifeste d’intégrité propre au dossier insuffisamment spécifié ; la version de politique d’ordre est déjà présente dans le `VersionEnvelope` commun ;
7. champs techniques susceptibles d'être interprétés à tort comme une preuve de gameplay ou une source d'ordre.

Aucune technologie de persistance, base de données, transaction distribuée, cryptographie ou rétention n'est choisie par cet audit.

---

## 4. Audit détaillé

### ABR-AUD-001 — Identité et unicité du dossier terminal

**Constat :** `AbortRecordId` et `CombatId` sont présents ; `ABR-INV-002` recommande au plus un record terminal par combat. La règle d'identité idempotente n'est toutefois pas explicitée dans le schéma.

**Risque :** une répétition de la demande d'abandon, notamment après perte d'accusé de réception, pourrait créer plusieurs dossiers concurrents ou produire un contenu différent sous une même identité.

**Recommandation :** conserver `CombatId` comme clé de corrélation unique de l'instance et imposer au plus un `CombatAbortRecord` terminal par `CombatId`. La répétition d'un même `AbortCommitId` avec le même contenu canonique doit restituer le record existant ; le même `AbortCommitId` associé à un contenu canonique différent doit produire un conflit d'intégrité. `AbortCommitId` identifie l'opération idempotente ; `AbortRecordId` identifie le dossier durable. Ne pas introduire un `CombatInstanceId` alias. Cette séparation d'identités est détaillée dans ABR-AUD-002.

**Statut :** `accepted_and_integrated`.

### ABR-AUD-002 — Atomicité logique entre `ABORTED` et le record

**Constat :** la section 4.4 indique déjà que le statut `ABORTED` et le dossier doivent former une opération logique atomique, y compris si les stockages physiques sont séparés. Le schéma ne porte cependant aucune identité explicite de cette opération terminale.

**Risque :** l'instance pourrait être visible comme `ABORTED` sans record durable, ou un record pourrait exister alors que l'instance n'a pas atteint son état terminal. Une reprise après perte d'accusé pourrait aussi dupliquer le dossier.

**Recommandation :** retenir par défaut un `AbortCommitId` stable, distinct de `AbortRecordId`. Le premier est la clé idempotente de l'opération terminale et reste identique lors des retries ; le second identifie le record immuable produit. Une identité unique peut jouer les deux rôles uniquement si le schéma et le protocole démontrent explicitement cette équivalence sans ambiguïté. Définir la frontière logique de commit et les garanties de lecture : aucun état `ABORTED` durable sans record durable correspondant, et aucun record terminal publié sans statut `ABORTED` correspondant. Les lecteurs ne doivent observer que l'état terminal cohérent publié par `AbortCommit`, jamais un état intermédiaire. Le choix du protocole physique de coordination reste hors périmètre.

**Statut :** `accepted_and_integrated`.

### ABR-AUD-003 — Sémantique de `LastVerifiedDurablePoint`

**Constat :** le schéma utilise `VerificationStatus = VERIFIED_PREFIX | NO_VERIFIED_PREFIX` avec un ordinal, un hash et un transaction ID optionnels. Il ne distingue pas explicitement un point `GENESIS` vérifié, un point `POST_COMMIT`, ni une position de journal `EMPTY` ou `EVENT_PREFIX`.

**Risque :** l'absence d'événement pourrait être confondue avec l'absence de toute base durable vérifiée. Le record pourrait également mélanger `ExecutionOrdinal` et `CommitSequence`, ou ne pas identifier si le point vérifié provient d'un checkpoint ou d'un rejeu complet.

**Recommandation :** aligner `LastVerifiedDurablePoint` sur les dimensions de `CaptureBoundary` approuvées pour `CombatCheckpoint` :

```text
LastVerifiedDurablePoint
├── VerificationStatus: VERIFIED | NO_VERIFIED_POINT
├── RecoveryBaseKind: CHECKPOINT | FULL_REPLAY | NONE
├── SourceCheckpointId: Optional<OpaqueId>
├── SourceCheckpointSequence: Optional<CheckpointSequence>
├── BoundaryKind: Optional<GENESIS | POST_COMMIT>
├── LastDurableTransactionId: Optional<OpaqueId>
├── LastDurableCommitSequence: Optional<CommitSequence>
└── JournalPosition
    ├── PositionKind: EMPTY | EVENT_PREFIX
    ├── LastEventExecutionOrdinal: Optional<ExecutionOrdinal>
    └── LastEventHash: Optional<HashDigest>
```

Les noms reprennent ceux de `CombatCheckpoint.CaptureBoundary` afin de conserver une seule sémantique pour les frontières. Les combinaisons sont contraintes :

- `VERIFIED` exige `RecoveryBaseKind = CHECKPOINT` ou `FULL_REPLAY`, ainsi qu'une frontière vérifiée ; `NONE` est interdit.
- `CHECKPOINT` exige `SourceCheckpointId` et `SourceCheckpointSequence`, qui identifient le checkpoint exact dont la frontière de capture a été vérifiée.
- `FULL_REPLAY` part de `GENESIS` et ne porte aucune référence de checkpoint ; il doit être corrélé à l'ensemble d'entrées déterministes et au préfixe exact du flux de commandes utilisés par la tentative.
- `GENESIS` exige l'absence de `LastDurableTransactionId` et de `LastDurableCommitSequence`, avec `JournalPosition.PositionKind = EMPTY`.
- `POST_COMMIT` exige `LastDurableTransactionId` et `LastDurableCommitSequence`. La position de journal peut être `EMPTY` uniquement si aucun événement de domaine n'a encore été committé ; sinon elle est `EVENT_PREFIX`.
- `EMPTY` interdit `LastEventExecutionOrdinal` et `LastEventHash` ; `EVENT_PREFIX` les exige tous les deux.
- `NO_VERIFIED_POINT` exige `RecoveryBaseKind = NONE` et l'absence de toutes les références de checkpoint, frontières, identités de transaction/commit et positions de journal.

`RecoveryBaseKind` décrit la provenance de la restauration ; il ne donne jamais à un checkpoint une autorité supérieure au journal de domaine. Le point vérifié décrit une frontière durable du journal, pas simplement la dernière opération que le worker a réussi à exécuter.

**Statut :** `accepted_and_integrated`.

### ABR-AUD-004 — Preuve des évaluations de checkpoints

**Constat :** `EvaluatedCheckpoints` ne conserve actuellement que `CheckpointId`, `CheckpointSequence`, `ValidationStatus` et un code de rejet optionnel.

**Risque :** le dossier ne peut pas démontrer quel contenu exact a été évalué, selon quelle politique, ni à quelle tentative de récupération l'évaluation appartient. Une simple liste ne suffit pas non plus à prouver l'ordre d'examen décroissant exigé par la stratégie de fallback.

**Recommandation :** enrichir chaque évaluation avec un `EvaluationOrdinal`, le `RecoveryAttemptId` associé, la `ValidationPolicyVersion` et la preuve d'empreinte du contenu examiné. Pour distinguer un hash déclaré d'un hash recalculé, conserver `DeclaredContentHash` (optionnel si le manifeste est illisible) et `ComputedContentHash` (optionnel si le payload ne peut pas être lu ou haché). Une absence doit être expliquée par le `RejectionCode`, jamais interprétée comme une validation. Conserver `ValidationStatus = ACCEPTED | REJECTED` et rendre `RejectionCode` obligatoire pour tout rejet, absent pour une acceptation. La liste est ordonnée par `EvaluationOrdinal`, strictement croissant dans le dossier ; l'ordre constaté doit respecter la politique de fallback (séquence de checkpoint décroissante). Chaque évaluation référence une tentative `CHECKPOINT_RESTORE` existante ; son `CheckpointId` et sa `CheckpointSequence` correspondent au checkpoint source de cette tentative, y compris si celle-ci échoue pendant la validation avant restauration. Les preuves détaillées peuvent être référencées séparément, sans être requises pour reconstruire le combat.

**Statut :** `accepted_and_integrated`.

### ABR-AUD-005 — Identité et sémantique des tentatives de récupération

**Constat :** `LATEST_CHECKPOINT` et `PREVIOUS_CHECKPOINT` décrivent une position relative dans une liste, qui peut changer si un checkpoint supplémentaire apparaît. `FULL_REPLAY` ne précise pas explicitement la base et le préfixe d'entrées utilisés.

**Risque :** une tentative historique pourrait être interprétée différemment après coup. L'ordre des tentatives pourrait aussi être inféré depuis `StartedAtUtc`, alors que l'heure système ne garantit pas l'ordre logique.

**Recommandation :** utiliser des chemins stables `CHECKPOINT_RESTORE` et `FULL_REPLAY`, avec `AttemptOrdinal` strictement croissant et `AttemptId` stable. Pour `CHECKPOINT_RESTORE`, `SourceCheckpointId` et `CheckpointSequence` sont obligatoires ; les références d'entrée de `FULL_REPLAY` ne peuvent pas les remplacer ; la tentative couvre la restauration de ce checkpoint puis, si nécessaire, le rejeu du suffixe durable jusqu'à une `TargetBoundary` explicitement identifiée. Cette frontière est obligatoire dès que la restauration ou le rejeu de suffixe commence ; elle peut rester absente si l'échec intervient avant qu'elle puisse être déterminée, avec un `RecoveryFailureCode` explicatif. Pour `FULL_REPLAY`, la tentative interdit toute référence de checkpoint et référence l'`ImmutableInputReference` du checkpoint (ou son équivalent canonique), part de `GENESIS` et fige la borne du `CommandStreamId` rejoué : `LastAcceptedCommandOrdinal` et les identifiants/hash correspondants. Lorsque ce rejeu établit le dernier point vérifié, `LastVerifiedDurablePoint.SourceRecoveryAttemptId` désigne exactement cette tentative ; la référence doit correspondre à une seule entrée `RecoveryAttempts` de même chemin et, pour `CHECKPOINT_RESTORE`, au même checkpoint source et à la même séquence. Cela empêche qu'un flux append-only soit interprété différemment après coup.

Les statuts `SUCCEEDED`, `FAILED` et `ABANDONED` restent possibles : `SUCCEEDED` signifie que cette voie a restauré un état cohérent ; `FAILED` qu'elle a échoué ; `ABANDONED` qu'elle a été interrompue avant conclusion au profit d'une autre voie ou par une décision terminale explicite. Si des tentatives existent, un `TerminalFailureAttemptId` doit désigner la dernière tentative `FAILED` qui établit l'absence de voie restante. Si aucune tentative ne peut être démarrée, l'impossibilité préliminaire doit être expliquée par `FailurePhase` et `AbortReasonCode`, sans fabriquer une tentative fictive.

**Statut :** `accepted_and_integrated`.

### ABR-AUD-006 — Cause racine, phase de détection et échec de tentative

**Constat :** `AbortReasonCode`, `FailurePhase` et `RecoveryAttemptSummary.FailureCode` coexistent, mais leurs domaines sémantiques ne sont pas séparés dans la spécification.

**Risque :** le même code pourrait représenter tantôt la cause initiale, tantôt l'étape qui a échoué, tantôt le fait qu'aucune voie de récupération ne subsiste. Cela rendrait les statistiques d'incident et les diagnostics ambigus.

**Recommandation :** définir explicitement :

- `RootCauseCode` : cause technique racine établie, si elle est connue ;
- `AbortReasonCode` : classification terminale justifiant le passage à `ABORTED` ;
- `FailurePhase` : phase où l'impossibilité de poursuivre ou de restaurer a été établie ;
- `RecoveryFailureCode` : motif propre à une tentative particulière.

Ne pas inférer un forfait, une déconnexion, un timeout ou un abandon volontaire à partir d'un code technique. Les catégories exactes et leur hiérarchie restent à valider.

**Statut :** `accepted_and_integrated`.

### ABR-AUD-007 — Versionnement déterministe et intégrité du dossier

**Constat :** le schéma de données draft 0.2 contient déjà `EventOrderingPolicyVersion` dans le `VersionEnvelope` commun, conformément à CP-DEC-08. Le `CombatAbortRecord` draft 0.2 ne porte pas de champ séparé `RecordSchemaVersion` : `VersionEnvelope.SchemaVersion` est déjà la source de vérité pour le schéma du record. Ces deux éléments du constat initial de l'audit 0.1 étaient donc obsolètes et sont retirés dans cette révision. Le dossier ne possède toutefois pas encore de manifeste d'intégrité propre.

**Risque :** sans empreinte propre, une modification postérieure du dossier technique ne pourrait pas être détectée de manière autonome. Une seconde version de schéma ajoutée ultérieurement en parallèle de `VersionEnvelope.SchemaVersion` créerait une source de vérité concurrente.

**Recommandation :** réutiliser sans duplication `VersionEnvelope.EventOrderingPolicyVersion` et `VersionEnvelope.SchemaVersion`. Ajouter un manifeste `Integrity` avec `CanonicalizationVersion`, `ContentHash` et `PayloadReference` optionnel. Le hash couvre une représentation canonique versionnée de l'identité du record, du `CombatId`, des classifications d'abandon, du dernier point vérifié, des évaluations, des tentatives, du `VersionEnvelope` et des références ; il exclut son propre champ `ContentHash`. Si un payload externe est utilisé, sa référence et son contenu doivent être immuables et vérifiés avant que le record soit considéré durable. Le choix de l'algorithme cryptographique reste ouvert. Aucun champ `RecordSchemaVersion` supplémentaire ne doit être ajouté tant que `VersionEnvelope.SchemaVersion` remplit ce rôle.

**Statut :** `accepted_and_integrated`.

### ABR-AUD-008 — Champs de diagnostic et timestamps techniques

**Constat :** `WriterEpochAtFailure`, `DiagnosticReference`, `OccurredAtUtc` et `RecordedAtUtc` sont présents ou proposés sans préciser leurs limites d'usage.

**Risque :** un timestamp technique pourrait être utilisé pour ordonner les tentatives ou les faits de domaine ; un epoch pourrait être pris à tort pour une autorisation d'écriture ; un diagnostic pourrait devenir une dépendance obligatoire à la récupération.

**Recommandation :** conserver ces champs comme métadonnées d'audit uniquement :

- `WriterEpochAtFailure` rapporte l'époque observée ; il ne restaure aucune autorité d'écriture ;
- `DiagnosticReference` est facultatif, soumis à une politique de confidentialité/rétention, n'est pas requis pour restaurer/rejouer et ne constitue jamais une source de vérité du domaine ;
- remplacer le nom ambigu `OccurredAtUtc` par `IrrecoverabilityEstablishedAtUtc`, qui désigne l'instant technique où la procédure conclut qu'aucune voie de récupération ne subsiste ; `RecordedAtUtc` désigne l'instant où `AbortCommit` devient durable et publiable ;
- les timestamps de tentative (`StartedAtUtc`, `FinishedAtUtc`) restent informatifs ; l'ordre des évaluations et tentatives repose exclusivement sur `EvaluationOrdinal` et `AttemptOrdinal`.

**Statut :** `accepted_and_integrated`.

---

## 5. Invariants complémentaires proposés

| ID | Invariant proposé |
|---|---|
| `ABR-INV-011` | Le commit d'abandon est idempotent : même identité et même contenu restituent le record existant ; contenu différent sous la même identité = conflit d'intégrité. |
| `ABR-INV-012` | Aucun `CombatLifecycleStatus = ABORTED` durable n'est observable sans `CombatAbortRecord` durable correspondant. |
| `ABR-INV-013` | Un record terminal d'abandon par `CombatId` au maximum ; le record et l'état terminal sont mutuellement cohérents. |
| `ABR-INV-014` | Le dernier point vérifié distingue `GENESIS` vérifié, `POST_COMMIT` vérifié et absence de point vérifiable ; il référence exactement la tentative qui a établi sa provenance. |
| `ABR-INV-015` | `CommitSequence` et `ExecutionOrdinal` ne sont jamais confondus dans le dernier point durable. |
| `ABR-INV-016` | Toute évaluation de checkpoint identifie le contenu évalué, sa politique de validation, sa tentative et son ordre. |
| `ABR-INV-017` | Les tentatives de récupération sont ordonnées par `AttemptOrdinal`, pas par timestamp UTC. |
| `ABR-INV-018` | `CHECKPOINT_RESTORE` référence un checkpoint exact et sa frontière cible dès qu'elle peut être établie ; `FULL_REPLAY` référence les entrées initiales et part de `GENESIS`. |
| `ABR-INV-019` | Cause racine, motif terminal, phase de détection et échec d'une tentative sont des dimensions distinctes. |
| `ABR-INV-020` | Hérite de `CP-INV-023` approuvé : `VersionEnvelope.EventOrderingPolicyVersion` est obligatoire ; aucun champ concurrent n'est ajouté au record. |
| `ABR-INV-021` | Le dossier durable possède une preuve d'intégrité propre ; les diagnostics sont facultatifs, non requis pour restaurer/rejouer et ne sont jamais une autorité de domaine. |
| `ABR-INV-022` | Les champs UTC et `WriterEpochAtFailure` sont des métadonnées d'audit, jamais des clés d'ordre ou des autorisations de reprise. |
| `ABR-INV-023` | Toute tentative `FULL_REPLAY` référence l'ensemble d'entrées immuable et une borne exacte du préfixe `CommandStreamId` rejoué ; le dernier point vérifié issu du rejeu référence cette tentative par `SourceRecoveryAttemptId`. |
| `ABR-INV-024` | Toute évaluation de checkpoint identifie sa politique, son ordre, sa tentative et les empreintes déclarée/calculée disponibles ; un rejet possède un code explicite. |
| `ABR-INV-025` | Si des tentatives de récupération existent, `TerminalFailureAttemptId` désigne la dernière tentative `FAILED` établissant l'absence de voie restante. |

---

## 6. Arbitrage propriétaire — décisions approuvées

Le propriétaire a explicitement accepté sans réserve les huit décisions le 16 décembre 2026. Leur formulation détaillée et leurs limites sont consignées dans `DECISION_SYS-002.D.13.7_CLF-016_COMBATABORTRECORD_ABR-DEC_APPROVED.md`.

| Décision | Objet | Statut |
|---|---|---|
| `ABR-DEC-01` | Identité, unicité et idempotence | `approved` |
| `ABR-DEC-02` | Atomicité logique de `AbortCommit` | `approved` |
| `ABR-DEC-03` | Sémantique du dernier point durable vérifié | `approved` |
| `ABR-DEC-04` | Preuve des évaluations de checkpoints | `approved` |
| `ABR-DEC-05` | Identité et sémantique des tentatives de récupération | `approved` |
| `ABR-DEC-06` | Séparation des causes, phases et échecs | `approved` |
| `ABR-DEC-07` | Versionnement et intégrité | `approved` |
| `ABR-DEC-08` | Diagnostics et timestamps | `approved` |

Les invariants `ABR-INV-011` à `ABR-INV-019` et `ABR-INV-021` à `ABR-INV-025` sont approuvés. `ABR-INV-020` hérite de `CP-INV-023`, déjà approuvé. Les limites de l'approbation restent celles consignées dans le document de décision : les taxonomies exhaustives, la cryptographie, le stockage, la coordination physique, la confidentialité et la rétention ne sont pas décidés.

## 7. Statut après cet audit

| Élément | Statut |
|---|---|
| Principe `CombatAbortRecord` distinct du `DomainEventLog` | `approved` |
| Séparation `ABORTED` / `CombatOutcome` | `approved` |
| Schéma `CombatAbortRecord` dans le document de données draft 0.4 | `coherence_review_passed` |
| Recommandations `ABR-AUD-001` à `ABR-AUD-008` | `accepted_and_integrated` |
| Décisions `ABR-DEC-01` à `ABR-DEC-08` | `approved` |
| Invariants `ABR-INV-011` à `ABR-INV-019` et `ABR-INV-021` à `ABR-INV-025` | `approved` |
| `ABR-INV-020` | `inherited_approved_from_CP-INV-023` |
| Schémas `TerminalStateSnapshot`, `FinalizationCandidate`, `CombatResult` | `pending_audit` |
| Contrat global CLF-016 | `pending_validation` |
| Implémentation | `not_started` |
| Tests | `not_executed` |

### Revue de cohérence post-intégration — 16 décembre 2026

**Verdict :** `coherence_review_passed` — aucun blocage structurel identifié dans le périmètre de `CombatAbortRecord`.

| Contrôle | Résultat |
|---|---|
| Identités `CombatId`, `AbortCommitId`, `AbortRecordId`, unicité et idempotence | Conforme |
| Atomicité logique `AbortCommit` et exclusivité `ABORTED` / `FINALIZED` | Conforme |
| Frontières `GENESIS` / `POST_COMMIT`, `EMPTY` / `EVENT_PREFIX`, distinction `CommitSequence` / `ExecutionOrdinal` | Conforme |
| Réutilisation des types `CaptureBoundary`, `JournalPosition`, `ImmutableInputReference`, `CommandOrdinal` de `CombatCheckpoint` | Conforme |
| Provenance des points vérifiés et lien vers la tentative source | Conforme |
| Séparation `CHECKPOINT_RESTORE` / `FULL_REPLAY`, bornes exactes et absence de références de checkpoint dans le rejeu complet | Conforme |
| Ordonnancement des évaluations et tentatives ; preuve des hashes et codes de rejet | Conforme |
| `VersionEnvelope`, `EventOrderingPolicyVersion`, `SchemaVersion` sans duplication et manifeste `Integrity` | Conforme |
| Timestamps, writer epoch et diagnostics non autoritaires | Conforme |
| Relations inter-structures, absence de `CombatResult` et de `COMBAT_FINALIZED` après abandon | Conforme |
| Cohérence avec les clauses fonctionnelles R02, R03 et R07 | Conforme |

**Limites maintenues ouvertes, sans bloquer cette revue :** valeurs exhaustives des taxonomies de codes, algorithme cryptographique et canonicalisation physique, protocole de stockage/coordination, confidentialité et rétention des diagnostics. Ces sujets n'ont pas été approuvés par ABR-DEC-01 à ABR-DEC-08 et ne sont pas inventés par la présente revue.

**Portée du verdict :** le schéma de données `CombatAbortRecord` draft 0.4 est structurellement cohérent et ses décisions/invariants approuvés sont intégrés. Le document de données global reste `draft_under_review`, le contrat global CLF-016 reste `pending_validation`, l'implémentation reste `not_started` et les tests restent `not_executed`.

## 8. Sources documentaires

- `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md` (draft 0.4)
- `DECISION_SYS-002.D.13.7_CLF-016_COMBATABORTRECORD_ABR-DEC_APPROVED.md`
- `SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md`
- `DECISION_SYS-002.D.13.7_CLF-016_STRUCTURE_7_CLAUSES_APPROVED.md`
- `DECISION_SYS-002.D.13.7_CLF-016_FRONTIERES_TRANSACTIONNELLES_APPROUVEES.md`
- `DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md`
- `gdd__chapitres__13_shared_combat_engine_contrats_transversaux.md`
- `gdd__annexes__SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md`