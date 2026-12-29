# SYS-002.D.13.7 — CLF-016
## Spécification des schémas de données — Recoverable Execution

**Version du document :** draft 1.32\
**Date :** 29 décembre 2026\
**Statut :** `draft_under_review`  
**Structure contractuelle R01–R07 :** `approved`  
**Schéma `CombatCheckpoint` :** `pending_coherence_review`  
**Schéma `CombatAbortRecord` :** `coherence_review_passed` (ABR draft 0.4) · extension IS-DEC-026 : liaisons et revue de cohérence à réaliser\
**Schéma `TerminalStateSnapshot` :** `coherence_review_passed`  
**Schéma `FinalizationCandidate` :** `owner_decisions_approved; strict_payload_integrated; result_version_semantics_integrated; canonical_integrity_integrated; atomic_candidate_commit_integrated; snapshot_hash_mapping_integrated; candidate_commit_identity_integrated; mode_payload_traceability_pending; coherence_review_pending`  
**Schéma `CombatResult` :** `pending_audit`  
**Contrat global CLF-016 :** `pending_validation`  
**Implémentation :** `not_started`  
**Tests :** `not_executed`

> La révision 1.15 intègre [IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) pour les liaisons logiques des producteurs et la preuve de l’ordre de création, sans nouveau champ physique.
>
> La révision 1.14 intègre [IS-DEC-034](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md) pour les preuves logiques des vérifications d’activation, sans nouvelle représentation physique.
>
> La révision 1.13 intègre [IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md) pour la priorité relative en 1B et l’ordre des demandes sélectionnées en 1C. Les liaisons des producteurs et les champs physiques restent ouverts.

> La révision 1.12 intègre [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) pour la preuve logique de reprise de SCHED-006. Les champs physiques restent ouverts.

> La révision 1.11 précise le statut de SCHED-006 au §3.2. La preuve de reprise proposée reste à arbitrer.

> La révision 1.10 intègre [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) pour la reprise logique exacte des sous-phases. Le codage physique reste ouvert.

> La révision 1.9 intègre [IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) pour la progression logique du curseur après GENESIS. Les liaisons physiques et la revue restent ouvertes.

> La révision 1.8 intègre [IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) pour la preuve de l’ordre et la vérification du groupe initial. Aucun champ physique supplémentaire n’est imposé.

> La révision 1.7 intègre [IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) pour le contrôle de l’ordre des réactions à un même événement. Les liaisons physiques restent ouvertes.

> La révision 1.6 intègre [IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) dans les contraintes logiques de reprise du Scheduler. Les champs physiques et la revue de cohérence restent ouverts.

> La révision 1.5 intègre [IS-DEC-026](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md) sous forme d'exigences logiques ciblées pour les incidents de capacité. La revue de cohérence du schéma ABR 0.4 reste acquise dans sa portée historique ; les liaisons de preuve de cette extension et leur revue restent à réaliser.

> La révision 1.4 intègre [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) dans `CombatCheckpoint` draft 0.3. Elle aligne les trois états de phase et précise les valeurs initiales du Scheduler à `GENESIS`. La revue de cohérence du schéma reste ouverte.

> Ce document propose les contrats de données logiques des cinq structures identifiées dans l'audit CLF-016. Il ne choisit aucune technologie de stockage, aucun format binaire, aucune bibliothèque cryptographique ni aucun type propre à un langage. La révision 1.3 intègre CLF-016-IS-DEC-005 : `CommittedRandomDecisionRecord.DecisionKey` réutilise désormais le type canonique `CombatRandomDecisionKey` défini dans le GDD D.13.3, sans modèle concurrent `StableDecisionKey`. Cette modification n'approuve pas le schéma InputSet complet. La révision 1.2 intègre FC-DEC-08 et FC-DEC-09 ainsi que FC-INV-029 et FC-INV-030, approuvés sans réserve le 16 décembre 2026. `FinalizationCandidate.TerminalStateSnapshotHash` est la copie exacte de `TerminalStateSnapshot.PayloadHash` du snapshot committé référencé ; `CandidateId` est l'identité durable et la clé d'idempotence de `FinalizationCandidateCommit`, sans champ `CandidateCommitId` distinct. La transaction conserve l'atomicité, l'idempotence et le fencing de l'epoch du writer actif définis par FC-DEC-07. Le candidat ne déclenche aucune publication ni aucun effet externe avant `FinalCommit`. La révision conserve FC-DEC-01 à FC-DEC-07 et leurs invariants approuvés, dont le payload strictement typé, `ResultVersionCandidate` immuable et l'intégrité canonique versionnée. La traçabilité des schémas de payload de sortie propres aux modes reste à finaliser avant la clôture complète de la revue de cohérence de `FinalizationCandidate`. Les révisions antérieures intègrent les décisions `TSS-DEC-01` à `TSS-DEC-07`, `CP-DEC-01` à `CP-DEC-08` et `ABR-DEC-01` à `ABR-DEC-08` ; `TerminalStateSnapshot` et `CombatAbortRecord` ont passé leur revue de cohérence, tandis que `CombatCheckpoint` reste soumis à sa propre revue. `CombatResult` reste à auditer.

## 1. Objet et périmètre

Le présent document approfondit les structures suivantes :

1. `CombatCheckpoint` ;
2. `CombatAbortRecord` ;
3. `TerminalStateSnapshot` ;
4. `FinalizationCandidate` ;
5. `CombatResult`.

Il précise leur rôle, leurs champs, leurs types logiques, leur cardinalité, leurs contraintes d'intégrité et leurs relations. Il ne ratifie pas les règles métier des modes, la taxonomie définitive des résultats, ni les politiques économiques ou de progression.

## 2. Conventions de types communes

Les types sont logiques et indépendants de C#, Unity, d'une base de données ou d'un format de sérialisation.

| Type logique | Définition | Contraintes |
|---|---|---|
| `OpaqueId` | Identifiant stable opaque | Non vide, immuable, unique dans son espace de nommage ; format physique à choisir |
| `CombatId` | Identifiant unique de l'instance runtime de combat | Stable pendant toute la durée de vie de l'instance ; aucun alias `CombatInstanceId` ne désigne la même instance |
| `CheckpointSequence` | Entier positif | Strictement croissant pour un `CombatId` |
| `CommitSequence` | Entier positif | Strictement croissant pour un `CombatId`, distinct de tout ordinal d'événement |
| `ExecutionOrdinal` | Entier non négatif | Espace d'ordre de `CombatEvent.ExecutionOrdinal` ; strictement croissant pour les événements publiés d'un combat, sans réutilisation |
| `DecisionLedgerOrdinal` | Entier non négatif | Ordre strict des décisions committées dans un `DecisionLedgerId` |
| `CommandOrdinal` | Entier non négatif | Ordre strict des commandes dans un `CommandStreamId`, distinct de l'ordre des événements de domaine |
| `LogicalTimeUs` | Entier non négatif en microsecondes | Conforme à `SCHED-001` ; seule référence temporelle du gameplay |
| `UtcTimestamp` | Horodatage UTC technique | Audit/diagnostic uniquement ; ne détermine jamais l'ordre du gameplay ou des commits |
| `VersionId` | Identifiant immuable de version | Ne peut pas être remplacé silencieusement pendant une reprise |
| `HashDigest` | Couple `(AlgorithmId, DigestBytes)` | Algorithme et canonicalisation identifiés ; ne présume aucun algorithme particulier |
| `PayloadReference` | Référence stable vers un contenu sérialisé | Le contenu référencé doit être durable, immuable et vérifiable avant publication du record |
| `Optional<T>` | Valeur présente ou absence explicite | L'absence ne doit jamais être interprétée comme une valeur par défaut implicite |
| `OutcomeKind` | Résultat de gameplay défini par les contrats de mode | Exclut obligatoirement `ABORTED` |
| `VersionEnvelope` | Versions nécessaires à l'interprétation et au rejeu | Inclut la politique d'ordre des événements et l'algorithme RNG ; `SchemaVersion` désigne le schéma du record qui porte l'enveloppe, pas le ruleset |

### 2.1 `VersionEnvelope`

```text
VersionEnvelope
├── EngineVersion: VersionId
├── SchemaVersion: VersionId
├── ModePolicyId: OpaqueId
├── ModePolicyVersion: VersionId
├── OutcomeDeterminationPolicyVersion: Optional<VersionId>
├── RulesetVersion: VersionId
├── ConfigurationVersion: VersionId
├── ConfigurationHash: HashDigest
├── EventOrderingPolicyVersion: VersionId
└── RngAlgorithmVersion: VersionId
```

**Invariant :** un checkpoint ou une donnée de finalisation n'est réutilisable que si toutes les versions requises sont présentes et compatibles selon une politique explicitement versionnée. `SchemaVersion` identifie le schéma du record concerné (par exemple `CombatCheckpoint` ou `CombatAbortRecord`) ; il ne se substitue ni à `RulesetVersion`, ni à `ConfigurationVersion`. La matrice de compatibilité et les migrations restent à spécifier.

### 2.2 Règles de nullabilité

- Un champ obligatoire ne peut être absent ni remplacé par une valeur sentinelle.
- Un champ optionnel n'est nul que lorsque la situation métier correspondante n'existe réellement pas.
- Toute absence d'une preuve nécessaire à la restauration doit être traitée comme une absence de preuve, jamais comme une validation implicite.
- Les timestamps techniques ne remplacent ni les ordinals du journal, ni les séquences de commit, ni l'horloge logique du combat.

## 3. `CombatCheckpoint`

### 3.1 Rôle

`CombatCheckpoint` est un snapshot de restauration complet et vérifiable, capturé à une frontière transactionnelle durable. Le journal de domaine et les enregistrements transactionnels restent les autorités des faits et commits durables ; le checkpoint est une projection destinée à accélérer la restauration.

Le checkpoint n'est déclaré utilisable qu'après persistance durable et vérification de son manifeste, de son contenu logique, de sa frontière de commit et de ses références externes. Un objet partiellement écrit n'est pas un `CombatCheckpoint` publiable.

### 3.2 Schéma logique révisé

```text
CombatCheckpoint
├── CheckpointId: OpaqueId
├── CombatId: CombatId
├── CheckpointSequence: CheckpointSequence
├── CreatedAtUtc: UtcTimestamp
├── CombatLifecycleStatus: CombatLifecycleStatus
├── CaptureBoundary: CaptureBoundary
│   ├── BoundaryKind: GENESIS | POST_COMMIT
│   ├── LastDurableTransactionId: Optional<OpaqueId>
│   ├── LastDurableCommitSequence: Optional<CommitSequence>
│   └── JournalPosition: JournalPosition
│       ├── PositionKind: EMPTY | EVENT_PREFIX
│       ├── LastEventExecutionOrdinal: Optional<ExecutionOrdinal>
│       └── LastEventHash: Optional<HashDigest>
├── DeterministicInputReference: ImmutableInputReference
│   ├── InputSetId: OpaqueId
│   ├── InputSetHash: HashDigest
│   ├── InputSetSchemaVersion: VersionId
│   └── CommandStreamId: OpaqueId
├── StateSnapshot: CombatStateSnapshot
│   ├── ActorStates: Collection<ActorStateSnapshot>
│   ├── ActionStates: Collection<ActionStateSnapshot>
│   ├── OperationStates: Collection<OperationStateSnapshot>
│   ├── ResourceStates: Collection<ResourceStateSnapshot>
│   ├── CooldownStates: Collection<CooldownStateSnapshot>
│   ├── EffectInstances: Collection<EffectInstanceSnapshot>
│   ├── EffectTickSchedules: Collection<EffectTickScheduleSnapshot>
│   ├── ShieldInstances: Collection<ShieldInstanceSnapshot>
│   ├── ModifierContributions: Collection<ModifierContributionSnapshot>
│   ├── OffensiveSnapshots: Collection<ImmutableSnapshotReference>
│   ├── PalAttackScheduleStates: Collection<PalAttackScheduleSnapshot>
│   └── DomainExtensionStates: Collection<VersionedTypedPayload>
├── SchedulerSnapshot: SchedulerSnapshot
│   ├── LogicalTimeUs: LogicalTimeUs
│   ├── CurrentPhase: SchedulerPhase
│   ├── PhaseResumeCursor: PhaseResumeCursor
│   │   ├── PhaseStepOrdinal: NonNegativeInteger
│   │   ├── NextOperationId: Optional<OpaqueId>
│   │   └── PhaseState: NOT_STARTED | IN_PROGRESS | CLOSED
│   ├── CurrentReactionChainId: Optional<OpaqueId>
│   ├── PendingOperations: OrderedCollection<PendingOperationRef>
│   ├── OperationGenerations: Collection<OperationGeneration>
│   └── DeterministicSequenceCounters: Collection<SequenceCounter>
├── CausalQueueSnapshot: CausalQueueSnapshot
│   └── PendingImmediateReactions: OrderedCollection<PendingCausalOperationRef>
├── RandomDecisionLedgerCursor: RandomDecisionLedgerCursor
│   ├── DecisionLedgerId: OpaqueId
│   ├── LastCommittedDecisionOrdinal: Optional<DecisionLedgerOrdinal>
│   └── LedgerIntegrityHash: HashDigest
├── InputCommandCursor: InputCommandCursor
│   ├── LastAcceptedCommandOrdinal: Optional<CommandOrdinal>
│   ├── LastAcceptedCommandId: Optional<OpaqueId>
│   ├── LastAcceptedCommandHash: Optional<HashDigest>
│   ├── LastAppliedCommandOrdinal: Optional<CommandOrdinal>
│   ├── LastAppliedCommandId: Optional<OpaqueId>
│   └── LastAppliedCommandHash: Optional<HashDigest>
├── VersionEnvelope: VersionEnvelope
├── WriterEpochAtCapture: Optional<NonNegativeInteger>
└── Integrity: CheckpointIntegrity
    ├── CanonicalizationVersion: VersionId
    ├── ContentHash: HashDigest
    └── PayloadReference: Optional<PayloadReference>
```

Le `CommandStreamId` désigne un flux durable et append-only, qui peut recevoir des commandes pendant le combat. `InputSetHash` engage l'identité et le contenu des entrées initiales immuables (graine, état initial, configuration, opérations initiales et identité du flux) ; chaque commande ajoutée au flux possède son propre ordinal et sa propre empreinte. Un flux sans commande externe reste représenté par un flux identifié mais vide.
Les combinaisons de `CaptureBoundary` sont contraintes : `GENESIS` exige l'absence de `LastDurableTransactionId` et de `LastDurableCommitSequence`, ainsi qu'une `JournalPosition` `EMPTY`. `POST_COMMIT` exige les deux identifiants de commit ; sa position de journal peut être `EMPTY` uniquement si aucun événement de domaine n'a encore été committé, sinon elle est `EVENT_PREFIX`. `EMPTY` interdit `LastEventExecutionOrdinal` et `LastEventHash` ; `EVENT_PREFIX` les exige tous les deux. Ces deux axes restent indépendants et ne doivent pas être réduits à un unique ordinal.

Le curseur des commandes respecte `LastAppliedCommandOrdinal <= LastAcceptedCommandOrdinal`. Si aucun ordinal accepté n'existe, aucun ordinal appliqué ne peut exister. Pour chaque ordinal présent, l'identifiant et le hash associés doivent correspondre à l'enregistrement immuable du `CommandStreamId`. Une commande durablement acceptée mais non appliquée reste dans le flux et doit être disponible à la reprise.

`CommittedRandomDecisionRecord` est conservé dans le registre durable des décisions RNG, hors du checkpoint :

```text
CommittedRandomDecisionRecord
├── DecisionId: OpaqueId
├── DecisionLedgerOrdinal: DecisionLedgerOrdinal
├── DecisionKey: CombatRandomDecisionKey
├── ResultReference: OpaqueId
├── CommittingTransactionId: OpaqueId
└── CommittingCommitSequence: CommitSequence
```

`DecisionKey` réutilise le contrat canonique `CombatRandomDecisionKey` de D.13.3 ; `DecisionId`, `DecisionOrdinal` et `DecisionLedgerOrdinal` conservent leurs rôles distincts. Une même clé logique restitue idempotemment un seul enregistrement et un seul résultat ; un résultat divergent sous la même clé constitue un conflit d'intégrité. Chaque décision est persistée atomiquement avec la transaction qui la consomme. Le checkpoint ne duplique pas l'historique complet et potentiellement non borné du registre ; il conserve un curseur et une preuve d'intégrité permettant de retrouver le préfixe committé.

`EffectTickScheduleSnapshot` préserve, pour chaque effet périodique actif, la version de sa politique de tick, sa génération, le dernier ordinal de tick committé et sa prochaine échéance logique. Il ne remplace pas les `ScheduledOperation` correspondantes : le snapshot de l'effet et la file Scheduler doivent référencer la même échéance sans duplication d'exécution.

`PalAttackScheduleSnapshot` reprend le contrat `PalAttackScheduleState` de `SYS-002.D.13.6.3` : `PalActorId`, `AttackCycleId`, `LastProgressUpdateUs`, `AccumulatedAttackProgress`, `EffectiveAttackRate`, `NextReadyAtUs`, `ScheduledOperationId`, `ScheduleGeneration`, `ActionLockUntilUs`, `ControlPauseState`, `SchedulingState` et `ConfigurationVersion`.

**[IS-DEC-037](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-037_PAL_BASIC_ATTACK_SCHEDULING_APPROVED.md) — programmation de l'attaque normale Pal (approuvée).** Pour la politique standard automatique `PAL_BASIC_ATTACK`, lorsqu'une échéance d'attaque est programmée, `PalAttackScheduleState.ScheduledOperationId` référence directement son unique `ACTION_ACTIVATION_CHECK` indépendant en 1B. La vérification de disponibilité en 1A est dérivée et ne crée ni opération indépendante ni pas durable supplémentaire. Résoudre la vérification d'origine dans le combat par l'acteur Pal déployé, son cycle local, son canal de programmation, l'échéance applicable et la génération active, en conservant séparément le lien du propriétaire. Une modification d'APS conserve la progression acquise et l'identité du cycle, puis invalide l'échéance remplacée selon IS-DEC-017/020. En reprise et rejeu, conserver l'opération et ses résultats déjà établis, y compris l'absence de sélection, et vérifier le travail restant et la continuation originale selon IS-DEC-031/032/034/035. Une échéance prouvée obsolète ne peut s'exécuter. Les mécaniques spécifiques explicitement configurées et leurs contrats de planification restent préservés. Aucun nouveau champ, phase, ordre de slot, contrat `PAL_SKILL`, cadence, ciblage ou combo n'est décidé.

**[IS-DEC-036](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036_EQUIPPED_SKILL_CHECKS_APPROVED.md) — cardinalité standard des vérifications équipées (approuvée).** Une vérification indépendante en 1B par occurrence équipée distincte admise à l'évaluation, avec zéro ou une demande pour cette occurrence. Préserver les mécaniques groupées ou exclusives explicites et le travail déjà programmé. Aucun ordre de slot ni priorité de départage n'est approuvé.

**[IS-DEC-038](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-038_CHARACTER_BASIC_ATTACK_SCHEDULING_APPROVED.md) — programmation de l'attaque normale du personnage (approuvée).** Pour la politique standard automatique `BASIC_ATTACK` du personnage, chaque échéance d'attaque programmée référence directement un `ACTION_ACTIVATION_CHECK` indépendant en 1B. La vérification de disponibilité en 1A reste dérivée, sans opération indépendante ni pas durable supplémentaire. La programmation appartient à l'état d'attaque individuel de l'acteur exécutant, avec une identité productrice d'origine et une génération active vérifiables dans le combat et le canal de programmation selon IS-DEC-017/035. Préserver la progression acquise lors des modifications d'APS, la première attaque immédiate lorsque les conditions de combat existantes sont réunies et la suspension à vitesse nulle (D.5.1–2). Selon SCHED-006 et SCHED-011/012, un engagement refusé ne consomme pas la disponibilité acquise ; réévaluer au prochain instant logique admissible en vérifiant l'éligibilité courante, sans rouvrir une phase clôturée ni répéter un engagement ordinaire au même instant. Restaurer les opérations programmées d'origine, les résultats établis et la progression, y compris les informations nécessaires à l'accumulateur des intervalles fractionnaires, selon IS-DEC-031/032/034/035. Une échéance prouvée obsolète ne peut s'exécuter ; une preuve manquante suit le mécanisme de repli existant. La forme physique de l'état d'attaque du personnage, le mécanisme d'identification des cycles, le délai exact de réévaluation et le stockage restent ouverts. IS-DEC-037 reste limitée aux attaques normales Pal standards et sa politique d'ouverture est inchangée.

**[IS-DEC-039](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-039_CLASS_SKILL_CHECKS_APPROVED.md) — contrôles des compétences de classe (approuvée).** Pour la politique standard automatique `CLASS_SKILL`, effectuer un `ACTION_ACTIVATION_CHECK` indépendant en 1B par attribution effective et distincte de compétence de classe admise à l'évaluation à cet instant de décision. Chaque vérification sélectionne zéro ou une demande d'activation pour son attribution. La disponibilité seule ne confère aucune admission. Relier l'acteur exécutant, l'attribution effective, la définition applicable, le profil versionné et l'occurrence de programmation d'origine à la configuration figée du combat selon IS-DEC-035. Une évolution qui remplace une définition antérieure, les extensions d'Éveil, les impacts multiples et les effets associés ne créent aucun contrôle d'activation supplémentaire par leur seule existence. Préserver les mécaniques explicitement groupées, exclusives ou particulières ainsi que leur travail réellement programmé. Aucun nouvel ordre de priorité ou de départage entre compétences de classe n'est choisi. En restauration, préserver les vérifications programmées d'origine, les résultats établis (y compris l'absence de sélection), les demandes sélectionnées et l'ordre vérifié selon IS-DEC-031/032/034/035, sans nouvelle sélection ni duplication. Toute nouvelle programmation suit les règles existantes d'ordre de création déterministe et SCHED-006. Aucune attribution de classe supplémentaire n'est autorisée. Les champs physiques et les politiques particulières de production restent ouverts.

**[IS-DEC-040](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-040_EQUIPPED_SKILL_CREATION_ORDER_APPROVED.md) — ordre de création des vérifications équipées (approuvée).** Pour les vérifications standards automatiques `EQUIPPED_SKILL` d'un même personnage exécutant admises selon IS-DEC-036 et créées par un même événement de programmation pour une même échéance, utiliser l'ordre croissant des emplacements équipés d'origine comme règle métier explicite d'ordre relatif de création. Établir les occurrences d'origine, la composition et l'ordre des emplacements selon la politique figée avant toute attribution de `OperationId` et `OperationOrdinal` selon IS-DEC-035. Préserver l'ordre établi entre événements de programmation distincts et les ordinaux d'origine. Conserver la clé d'ordonnancement à sept composantes et la priorité entre catégories. La règle des emplacements détermine uniquement l'ordre relatif de création dans son périmètre et ne fixe pas l'interclassement avec des allocations étrangères à ce périmètre. Selon SCHED-006 et IS-DEC-032, au maximum un engagement ordinaire par acteur exécutant et instant logique réussit. Les demandes restantes suivent les règles existantes de vérification et de réévaluation. En restauration, vérifier les occurrences et emplacements d'origine, les attributions, les résultats établis et la continuation vérifiée sans réorganisation rétroactive. Préserver les mécaniques explicitement groupées, exclusives ou particulières et leurs règles figées. Toute ambiguïté hors du périmètre approuvé, notamment l'interclassement non résolu entre producteurs, reste soumise à un arbitrage spécifique selon IS-DEC-035. Aucune priorité absolue d'exécution par emplacement, nouveau champ d'ordre, nouvelle séquence d'allocation ou éligibilité n'est approuvée.

**[IS-DEC-041](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md) — ordre de création des vérifications standards (approuvée).** Pour les nouvelles opérations indépendantes `ACTION_ACTIVATION_CHECK` standards automatiques admises par un même événement de programmation, établir leur ordre relatif de création entre catégories et exécutants par échéance logique croissante, puis priorité de catégorie approuvée par IS-DEC-033 (`CLASS_SKILL`, `EQUIPPED_SKILL`, `BASIC_ATTACK`, `PAL_BASIC_ATTACK`), puis rang stable de l'exécutant candidat selon IS-DEC-014 (le Pal lui-même, non son propriétaire), puis ordre spécifique du producteur selon sa règle figée. Appliquer IS-DEC-040 pour l'ordre croissant des emplacements équipés d'origine du même acteur et de la même échéance ; les égalités résiduelles, notamment plusieurs attributions de classe, exigent une règle spécifique unique. Établir la composition admise complète, les occurrences d'origine et l'ordre relatif unique avant toute nouvelle attribution de `OperationId` ou `OperationOrdinal` selon IS-DEC-035 ; préserver les contrôles atomiques de capacité d'IS-DEC-024. Conserver l'ordre établi entre événements de programmation distincts et toutes les attributions originales. Aucun départage par ordre mémoire, parcours de collection, identifiants ou ordinaux nouvellement attribués, résultats futurs ou tirage aléatoire. Restaurer les occurrences d'origine, preuves d'ordre, attributions et résultats établis sans recréer de travail ni consommer de nouvelles allocations. Seules les quatre catégories standards sont couvertes ; préserver les contrats particuliers et laisser l'interclassement avec les autres opérations utilisant les séquences partagées ainsi que les égalités résiduelles soumis à un arbitrage spécifique avant toute allocation ambiguë. Conserver la clé d'exécution Scheduler à sept composantes, l'admission causale et le FIFO d'IS-DEC-027/028, et SCHED-006 avec la continuation IS-DEC-031/032/033. Aucun nouveau comparateur, compteur, phase, éligibilité, calendrier ou liaison physique.

**[IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md) — ordre de création mixte des opérations (approuvée).** Pour les nouvelles opérations indépendantes des sept types examinés (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_ACTIVATION_CHECK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) produites par un même événement de programmation, y compris en préparation si applicable, préserver l'historique des événements distincts, les attributions antérieures et les contrats particuliers figés. Établir la composition complète et toutes les contraintes de précédence avant allocation, dont l'ordre des producteurs d'origine et la sous-séquence d'activation IS-DEC-041 ; exiger un ordre figé unique au sein de chaque type lorsque nécessaire. Parmi les occurrences dont les prédécesseurs obligatoires sont déjà placés, choisir l'échéance logique la plus proche, puis la phase et la sous-phase applicables les plus prioritaires, et répéter pour les occurrences restantes. À échéance et contexte de phase égaux, si les contraintes existantes laissent un choix, créer `COOLDOWN_READY_CHECK` avant `RESOURCE_REGEN_TICK` en 1A et `ACTION_IMPACT` avant `EFFECT_TICK` en 3. Ces conventions concernent uniquement la création ; toute autre égalité non résolue requiert un arbitrage spécifique. Si un événement émet à la fois du travail indépendant et causal immédiat sans précédence mixte préexistante, attribuer les `OperationId` partagés aux opérations indépendantes dans l'ordre établi puis aux réactions immédiates dans l'ordre d'admission approuvé, au sein de la frontière atomique d'origine. Préserver toute précédence mixte imposée et exiger une complétion figée unique si elle est partielle. Ne pas comparer les opérations causales avec la clé d'exécution indépendante. Seules les opérations indépendantes consomment `OperationOrdinal` ; les admissions causales immédiates consomment leur `CausalAdmissionOrdinal` local à la chaîne selon IS-DEC-027/028 ainsi que `OperationId`. Les règles numériques et de capacité des quatre séquences IS-DEC-023/024 ne fixent ni encodage ni plage pour `OperationId`. Résoudre les rejeux et vérifier l'ordre complet et les capacités applicables avant publication. Une preuve manquante, un conflit, un cycle ou une égalité non résolue interdit toute allocation ambiguë. Aucun départage par ordre mémoire, parcours de collection, identifiants nouvellement attribués, résultats futurs ou RNG. Préserver les contrats d'échec existants. Conserver ou reconstruire à partir de preuves vérifiées la composition complète d'origine, l'ordre, les attributions, les résultats et la continuation, sans renumérotation, recréation ni nouvelle consommation. Préserver la clé d'exécution à sept composantes, le FIFO causal, SCHED-006 et les frontières transactionnelles. Aucun nouveau compteur, phase ou champ physique.

**[IS-DEC-043](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md) — ordre de création intra-type (approuvée).** Pour les nouvelles occurrences indépendantes réelles des six types examinés (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) produites par un même événement de programmation, y compris en préparation si applicable, préserver les contraintes obligatoires des producteurs, les mécaniques particulières, IS-DEC-041/042, les attributions d'origine et l'historique des événements distincts. Vérifier la composition complète d'origine, l'occurrence du producteur, le périmètre, le canal ou l'emplacement applicable et l'émission individuelle selon les preuves propres à chaque type. Une référence, un rejeu vérifié et une vérification dérivée n'ajoutent aucun corps d'opération. Ne pas scinder le travail atomique. Appliquer IS-DEC-042 aux occurrences admissibles. En cas d'égalité intra-type résiduelle, exiger un ordre relatif d'émission explicite et figé ou un ordre unique reproductible à partir d'une règle métier figée et des faits d'origine. La règle doit couvrir tous les producteurs concurrents. Une position locale ne vaut que dans son périmètre déclaré. Un choix unique ne requiert aucun rang supplémentaire. Les rôles d'acteur et de racine, le libellé des identifiants, les générations, compteurs locaux, parcours physiques, ordre mémoire, résultats futurs, nouvelles allocations et tirages aléatoires ne confèrent aucune priorité implicite de création. Utiliser une position de source seulement si sa sémantique d'ordre est établie par la politique du producteur applicable. Prouver l'ordre complet avant allocation. Une précédence manquante, contradictoire, cyclique ou insuffisante interdit toute allocation ambiguë et exige un arbitrage spécifique. Préserver les contrôles de capacité applicables, l'atomicité et le mécanisme de repli en récupération. Vérifier la composition, l'ordre, les attributions, les résultats et la continuation d'origine sans réallocation ni nouveau tri du travail restant. Conserver la clé d'exécution à sept composantes, l'admission et le FIFO causaux, SCHED-006 et les frontières transactionnelles. Aucun nouveau compteur, champ physique, phase, éligibilité, calendrier, liste de priorités de configuration ou ratification globale. Les ordres concrets non dérivables restent soumis à arbitrage distinct.

**[IS-DEC-044](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-044_EFFECT_EXPIRATION_CREATION_ORDER_APPROVED.md) — ordre de création des expirations (approuvée).** Pour les nouvelles occurrences indépendantes réelles `EFFECT_EXPIRATION` produites par un même événement de programmation, y compris en préparation si applicable, préserver l'historique des événements distincts, les attributions antérieures, les contrats particuliers et les précédences obligatoires des producteurs. Appliquer IS-DEC-042/043 avant de départager les égalités résiduelles à échéance identique en phase 0. Identifier chaque expiration logique une seule fois par son occurrence responsable d'origine, son périmètre et son échéance. Vérifier la responsabilité d'un effet ou d'un bouclier à expiration indépendante selon IS-DEC-017, établir la composition complète d'origine et identifier le bénéficiaire avant allocation. L'échéance portée par un effet utilise `EffectGeneration` ; celle portée indépendamment par un bouclier utilise son instance et `Generation`. Ne pas dupliquer une échéance partagée ni confondre des responsables distincts de même échéance. Parmi les expirations admissibles restant à égalité, utiliser le rang stable croissant du bénéficiaire `ActorSortKey`. Pour un même bénéficiaire, utiliser l'ordre logique des émissions d'origine qui établissent les échéances dans cet événement selon la politique figée couvrant tous les effets et boucliers indépendants concurrents. Pour un remplacement, utiliser l'émission programmant ce remplacement. Si une émission produit plusieurs échéances, exiger son ordre relatif de sortie déclaré lorsque nécessaire. Une position locale seule ne compare pas des producteurs distincts. Aucune priorité systématique entre effets et boucliers. Exiger l'ordre complet avant toute nouvelle attribution de `OperationId` ou `OperationOrdinal`. Une preuve ambiguë, contradictoire, cyclique ou un rang requis manquant impose un arbitrage spécifique avant allocation. Aucun départage implicite par ordre d'absorption, ancienneté d'application, libellé d'identifiant, valeur de génération, parcours de collection, résultats futurs ou RNG. Préserver les contrôles de capacité et l'atomicité. Restaurer les attributions, preuves d'ordre, générations, résultats et continuation d'origine vérifiée sans renuméroter le travail restant, recréer des opérations ou consommer de nouvelles allocations lors d'un rejeu vérifié. Une échéance dont l'obsolescence est démontrée ne peut s'exécuter ; une preuve de génération manquante invalide le chemin de vérification selon IS-DEC-017. Conserver le mécanisme de repli, l'exécution de phase 0, le FIFO causal, SCHED-006 et les frontières transactionnelles. Aucun nouveau compteur, champ physique, durée, éligibilité, politique d'absorption ou de cycle de vie.

**[IS-DEC-045](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-045_COOLDOWN_READY_CHECK_CREATION_ORDER_APPROVED.md) — ordre de création des contrôles de disponibilité de cooldown (approuvée).** Pour les nouvelles opérations indépendantes réelles `COOLDOWN_READY_CHECK` d'un même événement de programmation, y compris en préparation si applicable, préserver l'historique distinct, les attributions antérieures, les contrats particuliers et les précédences obligatoires. Appliquer IS-DEC-042/043 avant les égalités résiduelles à échéance identique en 1A. Établir le groupe original complet et rattacher chaque occurrence au détenteur et au périmètre exact de son timer selon IS-DEC-014/016/017. Compter une seule fois les références partagées à une même opération; conserver les charges ou canaux programmés indépendamment. Les contrôles dérivés, références et tentatives vérifiées ne créent aucune allocation; aucun timer n'impose par principe une opération indépendante. Entre contrôles admissibles encore à égalité, utiliser l'ordre croissant du `ActorSortKey` stable du détenteur, sans modifier les précédences ni la clé d'exécution. Pour un détenteur dont la cohorte originale ENTIÈRE de contrôles 1A du même événement et de même échéance comprend uniquement des timers équipés individuels standard en correspondance bijective avec des emplacements d'équipement originaux distincts, appliquer l'ordre croissant de ces emplacements aux contrôles admissibles à égalité. Vérifier la cohorte avant allocation, sans reclasser une cohorte mixte après le départ de membres. Pour les groupes partagés, timers de classe, charges ou canaux indépendants, cohortes mixtes et autres cas, exiger un ordre logique unique, fixé par la politique versionnée, des émissions établissant les échéances couvrant toutes les sources concurrentes du détenteur; utiliser l'émission de remplacement pour un remplacement, et l'ordre relatif déclaré des sorties si une émission programme plusieurs contrôles. Un indice local ne compare pas des producteurs sans relation. Aucune priorité par emplacement minimal du groupe ni catégorie d'activation. Prouver l'appartenance complète et l'ordre avant tout nouvel `OperationId` ou `OperationOrdinal`; absence de rang requis, ambiguïté, conflit ou cycle exigent un arbitrage spécifique avant allocation. Aucun repli par identifiant, magnitude de génération, parcours de collection, résultat futur ou RNG. Préserver capacité et atomicité. Restaurer les preuves originales, attributions, générations, résultats de disponibilité et continuation sans reclassement des survivants, réapplication des réductions ni nouvelle allocation lors d'une tentative vérifiée. Préserver le repli existant, FIFO causal, clé à sept composantes, SCHED-006/011/012 et limites de phase et transaction. Aucune nouvelle durée de cooldown, politique de charge, sémantique de réduction, éligibilité, compteur ou champ physique.

**[IS-DEC-046](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-046_RESOURCE_REGEN_TICK_CREATION_ORDER_APPROVED.md) — ordre de création des ticks de régénération de ressources (approuvée).** Pour les nouvelles occurrences indépendantes réelles `RESOURCE_REGEN_TICK` issues d'un même événement de programmation, y compris en préparation si applicable, préserver l'historique distinct, les attributions antérieures, les contrats particuliers et les précédences obligatoires des producteurs. Appliquer IS-DEC-042/043 avant les égalités résiduelles à échéance identique en 1A. Établir le groupe original complet et rattacher chaque occurrence à son détenteur, à la définition de sa réserve, à son emplacement exact si applicable, à son canal de programmation, à son producteur, à son échéance et à sa génération applicable. Compter une seule fois les références multiples à une même opération programmée. Conserver les émissions indépendantes distinctes même pour un seul solde et préserver le travail groupé atomique. Les contrôles dérivés et les tentatives vérifiées ne consomment aucune nouvelle allocation. Entre ticks admissibles encore à égalité, utiliser l'ordre croissant du `ActorSortKey` stable du détenteur et réexaminer l'admissibilité après chaque sélection logique. Préserver les prédécesseurs obligatoires et la clé d'exécution. Pour un même détenteur, exiger un ordre relatif unique entre concurrents restants selon la politique versionnée des émissions ayant établi les échéances. Utiliser l'émission de remplacement en cas de remplacement. Une position de sortie déclarée ne vaut que dans son périmètre. Exiger une preuve commune couvrant les réserves, emplacements et canaux concurrents. Un choix unique ne nécessite aucun rang supplémentaire. Aucune priorité implicite par emplacement d'équipement, libellé d'emplacement ou catégorie de ressource. Préserver les preuves originales de programmation indépendamment du gain ultérieur. Appliquer la suppression à la limite d'évaluation applicable selon le contrat versionné. Préserver l'expiration en phase 0, les soldes existants et l'absence de rattrapage sous Sacred Hunter. Un gain nul ne prouve à lui seul ni annulation, ni suspension, ni remplacement, ni nouvelle génération, ni étape achevée. Prouver l'appartenance complète et l'ordre avant tout nouvel `OperationId` ou `OperationOrdinal`. Tout rang requis manquant, toute ambiguïté, contradiction ou dépendance cyclique exige un arbitrage spécifique avant allocation. Aucun repli par identifiant, magnitude de génération, parcours de collection, gain futur ou RNG. Préserver capacité et atomicité. Restaurer les preuves originales, attributions, générations applicables, résultats validés durablement, soldes et continuation exacte sans reclassement des survivants, réapplication des crédits ni nouvelle allocation lors d'une tentative vérifiée. Préserver le repli existant, FIFO causal, la clé à sept composantes, SCHED-006/011/012 et les limites transactionnelles. Aucune nouvelle cadence, topologie des réserves, formule de crédit, politique de programmation sous suppression, compteur ou champ physique.

**[IS-DEC-047](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-047_ACTION_IMPACT_CREATION_ORDER_APPROVED.md) — ordre de création des impacts d'action (approuvée).** Pour les nouvelles occurrences indépendantes réelles `ACTION_IMPACT` issues d'un même événement de programmation, y compris en préparation si applicable, préserver l'historique distinct, les attributions existantes, les contrats particuliers et les précédences obligatoires des producteurs. Appliquer IS-DEC-042/043 avant les égalités résiduelles à échéance, phase et sous-phase identiques. Établir le groupe original complet et rattacher chaque impact indépendant à son action originale, sa racine effective, son exécutant, son occurrence, son échéance et les preuves applicables d'émission, de canal ou de projectile. Respecter les limites d'allocation d'identité existantes. Compter une seule fois les références à une même opération. Conserver les projectiles indépendants distincts, préserver les lots atomiques de cibles et les composants. Les références, tentatives vérifiées et réactions causales immédiates n'ajoutent aucune allocation d'impact indépendant. Entre impacts admissibles encore à égalité, comparer successivement `ActionPriority`, `RootActionSequence`, puis `ActorSortKey` de l'exécutant dans le sens du comparateur d'exécution versionné. Adopter explicitement ces rangs existants pour la création dans ce périmètre. Exiger des rangs originaux vérifiables et indépendants des allocations à décider. Réexaminer l'admissibilité après chaque sélection logique et préserver les prédécesseurs obligatoires. Pour les égalités restantes, exiger l'ordre unique des émissions originales selon la politique versionnée du producteur. Utiliser l'ordre relatif déclaré des projectiles ou sorties dans son périmètre défini. Une séquence obligatoire contraint l'admissibilité dès le départ. Un départage s'applique uniquement aux concurrents admissibles. Exiger une preuve commune pour des actions ou canaux partageant tous les rangs. Un choix unique ne nécessite aucun rang supplémentaire. Un indice local ne permet pas de déduire une précédence entre producteurs sans relation. Préserver la sélection et l'ordre interne des cibles selon le contrat applicable. Conserver l'atomicité des AoE, clôturer les réactions immédiates dans le FIFO causal avant l'impact indépendant suivant, puis réexaminer l'admissibilité, l'annulation et l'état terminal. Préserver la clôture des phases, les snapshots et les identités de décision RNG existantes. Aucune nouvelle règle de ciblage, redirection ou déclenchement de proc. Vérifier l'appartenance complète et l'ordre avant tout nouvel `OperationId` ou `OperationOrdinal`. Toute preuve requise manquante, dépendance conflictuelle, ambiguë, cyclique ou circulaire exige une résolution avant allocation. Aucun repli par identifiant, ordinal d'engagement, parcours physique, cible future, résultat de touche, dégâts, RNG ou valeur nouvellement allouée. Préserver les contrôles de capacité, les règles d'identité partagée et l'atomicité. Restaurer les preuves originales, attributions, résultats validés durablement, progression de l'action, chaîne causale et continuation indépendante exacte sans reclassement des survivants, réapplication des conséquences ni nouvelle allocation lors d'une tentative vérifiée. Préserver la clé d'exécution à sept composantes, le repli existant, SCHED-006 à SCHED-016 et les limites transactionnelles. Aucun nouveau compteur, champ physique, instant d'impact ni priorité générale de producteur.

**[IS-DEC-048](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-048_EFFECT_TICK_CREATION_ORDER_APPROVED.md) — ordre de création des ticks d'effets périodiques (approuvée).** Pour les nouvelles occurrences indépendantes réelles `EFFECT_TICK` issues d'un même événement de programmation, y compris en préparation si applicable, préserver l'historique distinct, les attributions antérieures, les contrats particuliers et les précédences obligatoires des producteurs. Appliquer IS-DEC-042/043 avant les égalités résiduelles à échéance, phase et sous-phase identiques. Établir le groupe original complet et rattacher chaque occurrence au combat, à l'instance d'effet, au canal périodique, à l'acteur source, à la racine applicable ou à l'autonomie prouvée, à l'échéance, à la génération et à l'émission originale. Conserver les instances et canaux indépendants distincts. Compter une seule fois les références à une même opération programmée. Préserver les lots atomiques. Les programmations existantes, tentatives vérifiées et travaux causaux immédiats n'ajoutent aucune allocation de tick indépendant. Comparer successivement `ActionPriority`, `RootActionSequence` puis `ActorSortKey` de la source dans le sens du comparateur d'exécution versionné. Adopter explicitement IS-DEC-013 pour la création dans ce périmètre. Lorsque les rangs précédents sont égaux, une racine présente précède une racine légitimement absente. Deux absences prouvées conduisent au rang de la source. Exiger une priorité définie même pour un travail autonome. Une preuve requise manquante n'établit jamais l'autonomie. Valider tous les rangs requis indépendamment des allocations à décider et réexaminer l'admissibilité après chaque sélection logique. Pour les égalités résiduelles, exiger un ordre unique fixé par la politique versionnée couvrant les émissions originales ayant établi les échéances concurrentes entre instances et canaux. Utiliser l'émission de remplacement en cas de remplacement. Une séquence obligatoire contraint l'admissibilité dès le départ. Un départage déclaré s'applique seulement aux concurrents admissibles dans son périmètre. Un choix unique ne nécessite pas de rang supplémentaire. Aucune priorité implicite par destinataire, soins ou dégâts, ancienneté, libellé de canal ou compteur local de ticks validés. Préserver la phase des ticks lors d'un renouvellement par défaut. Appliquer un redémarrage ou une invalidation couplée uniquement selon la politique versionnée explicite. Conserver les travaux non affectés et les attributions originales. Seuls les remplacements réellement nouvellement programmés constituent de nouvelles occurrences. À la résolution, vérifier la génération, la durée de vie semi-ouverte, la persistance, l'annulation et les autres conditions d'admissibilité. Préserver les lots atomiques de cibles et terminer les réactions immédiates admises dans le FIFO causal avant de réexaminer l'opération indépendante suivante. Prouver l'appartenance complète et l'ordre avant tout nouvel `OperationId` ou `OperationOrdinal`. Toute preuve requise manquante ou dépendance ambiguë, conflictuelle, cyclique ou circulaire exige une résolution avant allocation. Aucun repli par identifiant, magnitude de génération, parcours de collection, résultat futur, RNG ou valeur nouvellement allouée. Préserver capacité, règles d'identité partagée et atomicité. Restaurer les preuves originales, attributions, ancre de phase ou équivalent sans perte, générations applicables, dernier ordinal validé du canal ou son absence, prochain travail dû ou absence justifiée, résultats, chaîne causale et continuation indépendante exacte. Ne jamais reclasser les survivants, réappliquer les crédits ou dégâts, avancer deux fois un tick validé ni allouer à nouveau lors d'une tentative vérifiée. Préserver la clé à sept composantes, le repli existant, SCHED-006 à SCHED-016 et les limites transactionnelles. Aucune nouvelle cadence, politique de redémarrage, persistance, ciblage, cumul, compteur ou champ physique.

**Ordre de création des vérifications de cycle de vie du combat — [IS-DEC-049](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-049_COMBAT_LIFECYCLE_CHECK_CREATION_ORDER_APPROVED.md) approuvée le 26 décembre 2026.** Couvrir les nouvelles occurrences indépendantes effectives de `COMBAT_LIFECYCLE_CHECK` d'un même événement de programmation, y compris la préparation le cas échéant. Préserver les historiques distincts, attributions antérieures, contrats particuliers et précédences obligatoires des producteurs. Appliquer IS-DEC-042/043 avant la résolution des égalités résiduelles d'échéance, phase et sous-phase. Établir le groupe original complet et lier chaque vérification à son combat, producteur original, version de politique, finalité, occurrence, échéance, sujet individuel et incarnation applicable ou portée globale explicite, et rôle de racine supporté. Conserver les vérifications distinctes, compter une seule fois les références au même corps et préserver les lots atomiques. Les prédicats dérivés, transitions internes, admissions causales, étapes de finalisation et tentatives vérifiées ne créent aucune vérification indépendante implicite. Comparer `ActionPriority`, `RootActionSequence`, puis `ActorSortKey` du sujet dans le sens du comparateur d'exécution versionné. Adopter explicitement IS-DEC-013 pour la création dans ce périmètre : un rang présent précède une absence légitime seulement après égalité des rangs précédents ; deux absences légitimes conduisent à la dimension suivante. Les vérifications système autonomes n'ont pas de racine, les globales n'ont pas de sujet. Exiger une priorité définie et valider tous les rôles avant allocation ; une preuve manquante n'établit ni autonomie ni portée globale. Résoudre séparément les variantes non couvertes. Réexaminer l'admissibilité après chaque sélection logique. Pour les égalités restantes, y compris plusieurs vérifications du même sujet ou plusieurs globales, exiger un ordre unique versionné des émissions originales couvrant tous les producteurs concurrents. Les séquences obligatoires limitent l'admissibilité dès le départ ; l'ordre local ne vaut que dans sa portée déclarée. Un choix unique ne nécessite pas de rang supplémentaire. Aucune priorité générale individuel/global ne prévaut sur des priorités différentes ou contraintes obligatoires. Préserver la prévention de mort, le FIFO et la clôture causale, les transitions uniques, la finalisation des morts en attente et la politique d'instance avant confirmation terminale. Une évaluation de survie dépendante doit observer toutes les transitions de mort requises. Vérifier que l'admissibilité effective à l'exécution et la clé Scheduler inchangée satisfont les dépendances ; sinon, résolution explicite avant allocation. Ne jamais déduire le vainqueur de l'ordre de création. Préserver l'arrêt terminal des offensives indépendantes non commencées, la séquence CLF-006, l'annulation, la persistance des effets et les frontières de mode. Prouver l'appartenance complète et l'ordre avant tout nouvel `OperationId` ou `OperationOrdinal`. Toute preuve requise manquante et toute dépendance ambiguë, conflictuelle, cyclique ou circulaire exige une résolution avant allocation. Aucun repli par identifiant, parcours de collection, camp, mort future, résultat, RNG ou valeur nouvellement allouée. Préserver capacité, identité partagée et atomicité. Restaurer les preuves originales, attributions, résultats, historique des transitions, chaîne causale et continuation indépendante ou de finalisation exacte à la frontière durable applicable. Préserver les snapshots et résultats validés. Ne jamais reclasser les survivants, rejouer les événements de mort, rouvrir le combat ni allouer à nouveau lors d'une tentative vérifiée. Préserver le repli existant, la progression de phase, la clé à sept composantes et les frontières transactionnelles. Aucune nouvelle cardinalité d'opérations, phase, politique de mort, règle de victoire, compteur ou champ physique. Voir la [matrice §8.22](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#822-combat-lifecycle-check-creation-order).

**Ordre de création des grants de classe multiples — [IS-DEC-050](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-050_CLASS_GRANT_CREATION_ORDER_APPROVED.md) approuvée le 28 décembre 2026.**

1. **A — Périmètre et appartenance originale.** Appliquer uniquement aux nouvelles vérifications indépendantes automatiques standard `CLASS_SKILL` d'un même événement de programmation, de même exécutant, échéance et contexte 1B applicable, lorsque IS-DEC-041/042 et les précédences obligatoires des producteurs laissent un choix résiduel. Établir la cohorte originale admise complète et lier chaque grant effectif distinct à son occurrence source originale, sa définition et son profil versionné. Préserver les attributions antérieures, les historiques distincts et la cardinalité IS-DEC-039. Une référence répétée désigne une seule vérification. Aucun grant implicite issu d'un ancêtre, d'une version remplacée, d'un Éveil, d'un passif, de plusieurs impacts, du nombre de cibles ou d'une compétence propre à un Pal. Préserver les mécaniques explicitement groupées ou exclusives.
2. **B — Priorité relative.** Exiger de la politique effective versionnée du producteur une priorité relative de création stricte et unique pour les occurrences de grants concurrentes, couvrant toutes leurs sources. Elle peut être dérivée d'une séquence ordonnée validée de grants ou d'un rang explicite croissant, si la sémantique et le périmètre d'ordre sont déclarés et les positions concurrentes uniques. Préserver les comparaisons antérieures IS-DEC-041 et les prédécesseurs obligatoires. Réexaminer les choix admissibles après chaque placement logique. Un choix unique ne nécessite aucun rang supplémentaire ; des positions locales ne départagent pas des sources distinctes sans ordre normatif commun. Aucun classement concret de grants, nouvelle valeur de priorité ou champ persistant.
3. **C — Preuves et échec.** Vérifier la cohorte complète et les preuves d'ordre applicables à partir des faits figés avant tout nouvel `OperationId` ou `OperationOrdinal`. Toute preuve manquante, ambiguë, conflictuelle, cyclique ou circulaire exige une résolution avant allocation. Aucun repli par origine de base, Ascension ou Fusion, libellé d'identifiant, niveau, ordre physique, disponibilité actuelle des survivants, résultat futur, RNG ou valeur nouvellement attribuée. Préserver les contrôles de capacité IS-DEC-024, l'allocation partagée IS-DEC-042 et les frontières atomiques originales.
4. **D — Exécution.** Préserver la clé Scheduler à sept composantes, l'`ActionPriority` effective versionnée et les contrats de traitement et sélection IS-DEC-033/034. La priorité de création s'applique au seul ordre résiduel de création ; elle peut affecter l'exécution via les ordinaux existants lorsque les rangs d'exécution précédents sont égaux. Toute précédence d'exécution requise doit être satisfaite par la clé effective et les dépendances d'admissibilité ; résoudre les incompatibilités avant allocation. Aucun nouveau droit de sélection ni dérogation à SCHED-006. Chaque vérification sélectionne zéro ou une requête ; les requêtes originales sélectionnées en 1B sont revalidées en 1C dans l'ordre vérifié. Un rejet est résolu selon les règles existantes sans nouvelle sélection.
5. **E — Reprise.** Restaurer la cohorte originale complète, les liaisons de grants, l'ordre relatif versionné, les attributions, les résultats établis et les requêtes sélectionnées à la frontière durable. Préserver les contrôles de génération applicables, la progression de phase, les preuves d'engagement et la continuation IS-DEC-031/032/034/035. Une tentative vérifiée retourne le résultat antérieur et ne consomme aucun nouvel identifiant, ordinal, requête ou engagement. Ne jamais reclasser les survivants ni rouvrir 1B. Appliquer le repli existant si la preuve est insuffisante.
6. **F — Limites.** Aucun nouveau grant de classe, priorité concrète, politique imposant un ou plusieurs grants, prérequis, délai, slot, phase, compteur, schéma physique, mécanique ou changement de mode. L'admissibilité future de l'Ascension/Fusion et les producteurs particuliers dont `PAL_SKILL` restent à auditer séparément. Préserver toutes les décisions antérieures. IS-AUD-019 reste ouvert et IS-AUD-020 partiellement résolu en attente de preuves concrètes des producteurs.

Voir la [matrice §8.23](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#823-multiple-class-grant-creation-order).

Les statistiques effectives dérivées ne sont pas une source de vérité indépendante : elles sont reconstruites à partir des états de base et des contributions versionnées. Les `OffensiveSnapshots` déjà capturés restent au contraire immuables et doivent être disponibles tant qu'une action peut encore les consommer.

**Curseur du Scheduler.** [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) conserve les trois états de `PhaseResumeCursor.PhaseState` prévus par CP-AUD-005. Pour la phase et l’instant courants, `NOT_STARTED` indique que la phase n’a pas commencé, `IN_PROGRESS` qu’elle a commencé sans être terminée et `CLOSED` qu’elle est clôturée. La reprise ne revient jamais dans une phase clôturée au même instant. L’ancien état `OPEN` est ambigu. Aucune conversion automatique n’est approuvée.

**Valeurs approuvées à GENESIS.** Le checkpoint reprend l’état initial du même combat avant la première étape du Scheduler.

| Champ | Valeur ou condition |
|---|---|
| `SchedulerSnapshot.LogicalTimeUs` | Origine logique du combat `CombatClock.CombatTimeOriginUs`, sans constante universelle implicite. |
| `SchedulerSnapshot.CurrentPhase` | `EXPIRE_EFFECTS` (phase 0). |
| `PhaseResumeCursor.PhaseState` | `NOT_STARTED`. |
| `PhaseResumeCursor.PhaseStepOrdinal` | `0` étape terminée dans la phase à cet instant. |
| `PhaseResumeCursor.NextOperationId` | Identifiant de la première opération indépendante échue et admissible dans cette phase à cet instant, selon l’ordre canonique. Champ absent s’il n’en existe aucune. |
| `SchedulerSnapshot.CurrentReactionChainId` | Absent. |
| `CausalQueueSnapshot.PendingImmediateReactions` | Collection vide explicite `[]`, identique à `InputSet.InitialCausalQueue`. |
| `SchedulerSnapshot.PendingOperations` | Projection ordonnée complète des opérations ordinaires en attente, y compris les échéances ultérieures. |

Le pointeur `NextOperationId` ne consomme aucune opération. Son absence est compatible avec une file ordinaire non vide. À `POST_COMMIT`, le curseur conserve la position exacte après le dernier travail durable, avec `PhaseStepOrdinal` monotone dans la phase. La chaîne courante et les réactions immédiates admises sont conservées et traitées avant l’opération indépendante suivante. La règle de vacuité initiale ne s’applique pas à cette reprise.

Selon [IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md), `PhaseStepOrdinal` compte les unités de travail distinctes durablement terminées dans le couple instant logique et phase, à partir de zéro. L’incrément de un intervient dans la même validation atomique que l’unité, y compris une réaction locale séparée. Une AoE compte une fois. Une opération avec son propre résultat durable `SKIPPED`, `CANCELLED` ou `STALE` compte une fois. Les admissions internes, transitions pures, checkpoints et rejeux ne comptent pas. Une transaction non validée n’avance pas le compteur. Conserver le compte dans les sous-phases et à la clôture. L’état explicite et les preuves de continuation restent nécessaires, indépendamment du compte. Les liaisons logiques de la phase 1 sont réglées par [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md). À `IN_PROGRESS`, vérifier la sous-phase et la prochaine unité indépendante ou la fin explicite de la sous-phase, le préfixe terminé et les demandes restantes dans l’ordre applicable. En 1A, compter les opérations autonomes de régénération et de disponibilité validées. En 1B, compter chaque vérification d’activation validée séparément, même sans sélection. En 1C, compter chaque engagement réussi séparé. Un rejet ne reçoit aucun ordinal d’engagement et compte uniquement s’il constitue une opération Scheduler distincte validée durablement. Conserver les preuves d’origine, les résultats et la continuation suspendue par une éventuelle chaîne causale. Si les données conservées ne permettent pas une reconstruction unique, stocker la preuve requise atomiquement à la frontière concernée. Appliquer le repli existant en cas de preuve incohérente. Le [chapitre 13, décision T147](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md) confirme que SCHED-006 limite déjà chaque acteur à une activation ordinaire par instant logique.

Selon [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md), pour chaque couple acteur exécutant et instant logique dans un combat, établir l’absence d’engagement ordinaire réussi ou l’unique engagement identifié par ses `CommitId` et `ActionId` d’origine, avec `CommittedAtUs`. Chaque Pal autonome dispose de sa propre identité. Vérifier la nature et l’origine de l’action selon la définition figée. Les combos enfants, réactions déclenchées et impacts ne consomment pas cette autorisation. La sélection, le rejet et une tentative non validée n’en consomment pas non plus. Un engagement réussi reste acquis après annulation, réaction, changement de sous-phase et reprise. En cas de rejeu vérifié, restituer le résultat existant. Avant tout nouvel engagement, appliquer SCHED-006 dans l’unité atomique de validation avec le curseur. L’absence de ligne dans un historique incomplet ne prouve pas l’absence d’engagement. Utiliser les enregistrements vérifiés s’ils établissent la couverture complète à la même frontière durable, sinon conserver la preuve minimale requise atomiquement. Écarter les candidats invérifiables ou contradictoires selon le repli existant. Les champs physiques et la durée de conservation restent ouverts.

Selon [IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md), à échéance et sous-phase identiques, les vérifications indépendantes des actions ordinaires automatiques en 1B sont classées sur l’ensemble des acteurs exécutants dans cet ordre relatif : `CLASS_SKILL`, `EQUIPPED_SKILL`, `BASIC_ATTACK`, `PAL_BASIC_ATTACK`. Dériver `ActionPriority` de la politique figée et de la catégorie d'origine, avec la clé d'ordre existante pour départager les vérifications de même catégorie. En 1C, conserver l’ordre relatif vérifié des demandes effectivement sélectionnées, le préfixe terminé et les résultats sans sélection ou rejet. Revérifier l’éligibilité de chaque demande en attente sur l’état courant à son tour. Ne pas rouvrir 1B ni sélectionner de substitut. Réutiliser le résultat d’un rejeu vérifié, respecter la clôture causale et la limite SCHED-006 par exécutant et instant. Aucune valeur numérique de priorité, liaison des vérifications mixtes ou des sorties multiples, priorité de `PAL_SKILL` ou représentation physique supplémentaire n’est approuvée.

**[IS-DEC-034](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md) — preuve des vérifications d’activation.** En 1B, avant tout classement, lier chaque vérification indépendante couverte à un seul exécutant, une seule catégorie et son contexte producteur d'origine exact sous la politique figée : définition ou ensemble de candidats, occurrence source, canal et génération selon le cas. Dériver `ActionPriority` même lorsque la sélection est vide ; vérifier les références existantes et ne créer ni racine ni action fictive. Le Pal est son propre exécutant. Une séparation de producteur mixte exige une règle figée déterminant l'appartenance complète et l'ordre de création avant allocation, préservant éligibilité, choix exclusifs, limites de sélection, dépendances et RNG. Chaque vérification réelle a son identité et son ordinal existants ; compter une fois chaque vérification achevée, même vide, et zéro pour l'évaluation pure. Sinon laisser le producteur non résolu ; ne jamais scinder ni renuméroter à la reprise.

Si plusieurs demandes de même catégorie sont déjà permises, lier chaque contenu sélectionné à sa vérification et à sa position producteur originale, unique et déterministe indépendamment de l'ordre contrôlé (occurrence unique pour le singleton). Respecter l'ordre croissant des positions avec leurs lacunes, puis l'ordre vérifié des vérifications 1B entre groupes, sans nouveau compteur ni classement par identifiant ou ordinal d'engagement. À la frontière durable, couvrir toutes les vérifications terminées et leurs résultats, y compris sans sélection ; distinguer les opérations en attente, périmées et annulées. À l'entrée en 1C couvrir toutes les demandes sélectionnées, y compris la séquence vide. Vérifier la séquence d'origine, le préfixe traité, ses résultats et le suffixe restant à chaque reprise. Réutiliser la preuve complète vérifiée ou conserver atomiquement les faits manquants ; appliquer le mécanisme de repli existant si la preuve est manquante, dupliquée, supplémentaire, substituée ou réordonnée. Ne pas rouvrir 1B, répéter un tirage ni recréer une demande rejetée. Respecter la clôture causale, la réévaluation sur l'état courant, SCHED-006 par exécutant et instant, et la réutilisation du résultat durable lors du rejeu vérifié.

Cette décision ne choisit aucun producteur concret, priorité de compétence ou de slot, droit de sélection, clé RNG, champ physique, frontière transactionnelle, cadence, commande, migration ou disposition terminale. `PAL_SKILL` et les producteurs non couverts restent ouverts. GENESIS demeure strictement pré-exécution.

**[IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) — liaisons des producteurs avant allocation.** Pour chaque vérification indépendante couverte en 1B, résoudre dans le combat et la configuration figée l'exécutant candidat et son occurrence productrice d'origine : attribution effective de classe et définition ou ensemble de candidats applicable, occurrence équipée ou ensemble participant complet d'une vérification groupée existante (slot ou discriminant équivalent si nécessaire), échéance d'ouverture ou ultérieure du calendrier d'attaque normale du personnage et son canal, ou acteur Pal déployé, calendrier individuel, cycle local, canal et échéance originale. Conserver séparément le lien du propriétaire. Identifier l'émission lorsqu'elle peut se répéter. Ne jamais reconstruire l'ensemble original à partir des seuls candidats actuellement admissibles. Conserver le nombre réel de vérifications.

Résoudre la source, le corps d'opération et l'instant applicable selon IS-DEC-016. Pour chaque échéance remplaçable, comparer la génération capturée à celle du producteur et du canal faisant autorité selon IS-DEC-017. Vérifier séparément les dépendances de disponibilité. Ne partager une génération entre disponibilité et activation que si le contrat figé déclare ce même périmètre d'invalidation. Pour une échéance Pal, vérifier `PalActorId`, `AttackCycleId`, `ScheduleGeneration` et le lien applicable. Si ce lien désigne directement la vérification d'activation, vérifier le même corps une seule fois. S'il désigne une opération de disponibilité distincte, exiger une preuve distincte la reliant à la vérification résultante. Une absence de lien exige un état de planification compatible et une preuve indépendante suffisante de toute vérification réelle. Aucun travail, appartenance à la file ou pas supplémentaire implicite. Une échéance prouvée obsolète ne peut s'exécuter. L'absence de preuve ne démontre pas son obsolescence.

Préserver l'ordre établi entre événements de planification. Pour un événement créant plusieurs vérifications, établir la composition complète et l'ordre unique de création selon la règle figée et les occurrences d'origine avant toute nouvelle allocation de `OperationId` ou `OperationOrdinal`. Entre producteurs partageant une séquence, la règle fixe aussi leur ordre relatif et leur interclassement avec les autres allocations de cette séquence. Un singleton exige seulement une occurrence unique. Appliquer IS-DEC-019 et IS-DEC-023 aux nouvelles allocations réelles. Aucun ordre de repli par parcours de collection, numéro de slot, libellé d'identifiant, position de sortie, valeurs allouées ou file finale. Si la règle ne distingue pas les occurrences, laisser le producteur en attente d'arbitrage spécifique. Conserver les attributions originales en reprise et rejeu. Réutiliser les preuves complètes vérifiées ou conserver atomiquement les seuls faits d'origine manquants. Un candidat de reprise invérifiable suit le mécanisme de repli existant.

Aucune priorité de slot ou de compétence, droit de sélection, séparation obligatoire, nouveau producteur, timer universel, compteur local, phase, modification de la clé à sept composantes, cadence, RNG, commande, format physique, migration ou politique terminale n'est choisi. GENESIS demeure strictement pré-exécution. Les politiques d'émission ambiguës, les adaptateurs physiques et les catégories non couvertes dont `PAL_SKILL` restent ouverts.

**[IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) — file causale après admission.** Chaque référence immédiate résout un seul corps par `OperationId` dans le combat. Vérifier la chaîne active, les liens causaux et le `CausalAdmissionOrdinal` de chaque opération admise à la même frontière. La file conserve les rangs croissants, sans copie concurrente dans la référence. L’admission durable et la résolution durable sont distinctes. Un descendant nouvellement admis se place après les opérations en attente.

La clé logique du compteur est (`CombatId`, `CausalAdmissionOrdinal`, identité de chaîne). La première valeur est 1, le pas est 1. Appliquer IS-DEC-018 pour la prochaine valeur. La longueur de file ne suffit pas à la reconstruire. Préserver les rangs sans réaffectation. Une preuve incohérente invalide le candidat à la reprise. Pour un même événement, [IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) exige une clé complète avant allocation, ordonnée par rang de définition, rang d’occurrence du producteur puis position de sortie. Vérifier cet ordre à partir des faits initiaux et des règles figées. Une liaison manquante, un conflit de politiques ou une clé identique pour deux sorties distinctes invalide l’unité avant publication. La capacité et les adaptations physiques restent ouvertes.

Selon [IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md), rattacher chaque admission à son événement, à son contexte causal, à la politique figée, à sa définition, à son producteur exact et à sa sortie. Pour chaque composante de la clé, utiliser une seule source faisant autorité. Si les faits immuables conservés ne permettent pas de la retrouver de manière unique, enregistrer la preuve minimale de la position établie avant allocation dans la transaction source. Vérifier la correspondance exacte des opérations, des rangs et de l’ordre du groupe initial, y compris les opérations résolues ou invalidées, avant de valider la file en attente. En cas d’échec, écarter le candidat et appliquer le repli existant.

`VersionedTypedPayload` ne permet pas un bloc arbitraire non typé : il doit identifier un type de domaine, une version de schéma et un contenu validable. Une extension inconnue ou incompatible ne peut pas être ignorée silencieusement.

Pour `Integrity.PayloadReference`, l'absence de référence signifie que le payload logique est embarqué (représentation `INLINE`) ; la présence d'une référence signifie que le payload est externe (représentation `EXTERNAL`) et qu'aucune copie inline concurrente ne fait autorité. Le contenu externe doit être immuable, durable et vérifiable avant publication. `ContentHash` couvre la représentation canonique versionnée de l'identité, de la frontière, des entrées, de l'état logique, des files, des curseurs, des versions et du mode de représentation ; il exclut son propre champ. Une localisation physique n'est pas une preuve d'intégrité du contenu.

### 3.3 Contraintes et invariants

| ID | Contrainte |
|---|---|
| `CP-INV-001` | `CheckpointId` est unique globalement. |
| `CP-INV-002` | `(CombatId, CheckpointSequence)` est unique. |
| `CP-INV-003` | `CheckpointSequence` augmente strictement pour un même `CombatId`. |
| `CP-INV-004` | Le checkpoint représente exactement l'état logique atteint à sa frontière durable et le préfixe du `DomainEventLog` déclaré par `JournalPosition`. |
| `CP-INV-005` | Lorsque `JournalPosition.PositionKind = EVENT_PREFIX`, `LastEventExecutionOrdinal` et `LastEventHash` sont présents et correspondent au préfixe vérifié du journal. |
| `CP-INV-006` | L'état métier, les files, les compteurs, le registre RNG, le curseur des commandes et les versions décrivent un seul et même état logique. |
| `CP-INV-007` | Le checkpoint est capturé après commit complet d'une transaction ; aucune mutation partielle n'est représentée. |
| `CP-INV-008` | Le contenu et le manifeste sont entièrement durables avant que le checkpoint soit marqué utilisable. |
| `CP-INV-009` | Un checkpoint publié est immuable ; une correction produit un nouvel identifiant/séquence. |
| `CP-INV-010` | `WriterEpochAtCapture` est une donnée de provenance et ne rétablit jamais l'autorité d'écriture après récupération. |
| `CP-INV-011` | Le curseur RNG ne référence que des décisions committées ; aucune décision non validée n'est restaurée comme un fait. |
| `CP-INV-012` | `CreatedAtUtc` n'est jamais utilisé pour ordonner les opérations ou départager deux checkpoints ; `CheckpointSequence`, `CommitSequence` et les ordinals font autorité dans leurs espaces respectifs. |
| `CP-INV-013` | Un `CombatId` identifie une seule instance runtime ; aucun alias `CombatInstanceId` concurrent n'est utilisé pour cette même instance. |
| `CP-INV-014` | Toute restauration référence un ensemble d'entrées initiales immuable, identifié et vérifiable. |
| `CP-INV-015` | La frontière de capture identifie sans ambiguïté le dernier commit durable et le préfixe de journal correspondant ; `CommitSequence` est distinct de `ExecutionOrdinal`. |
| `CP-INV-016` | `LastEventExecutionOrdinal` utilise exactement le même espace d'ordonnancement que `CombatEvent.ExecutionOrdinal`. |
| `CP-INV-017` | Tout `OffensiveSnapshotId` encore requis par une action résoluble référence un snapshot immuable disponible et vérifiable. |
| `CP-INV-018` | L'état des effets périodiques préserve exactement leur phase de ticks, leur génération et leur prochaine échéance logique. |
| `CP-INV-019` | La reprise conserve le curseur Scheduler et la chaîne de réactions immédiates courante sans réexécuter une opération déjà committée. |
| `CP-INV-020` | Une opération en attente appartient à une seule file exécutable ; aucune opération ne figure simultanément dans la file ordinaire et la file causale immédiate. |
| `CP-INV-021` | Toute décision RNG committée nécessaire à la reprise possède un enregistrement durable rattaché à sa transaction consommatrice et au commit correspondant. |
| `CP-INV-022` | Le curseur des commandes distingue les commandes durablement acceptées des commandes effectivement appliquées ; une commande acceptée non appliquée reste récupérable. |
| `CP-INV-023` | Le versionnement inclut `EventOrderingPolicyVersion` et toutes les versions requises pour restaurer/rejouer. |
| `CP-INV-024` | Le hash couvre une représentation canonique versionnée de l'identité, de la frontière, des entrées, des versions, des curseurs et du contenu logique ; `ContentHash` est exclu de son propre calcul et le mode `INLINE` / `EXTERNAL` est inclus dans la représentation canonique. |
| `CP-INV-025` | Aucune extension de domaine inconnue ou non compatible ne peut être ignorée silencieusement lors de la restauration. |

**Politique proposée pour la première version :** chaque checkpoint est un snapshot logique complet (`FULL`). Les checkpoints différentiels (`DELTA`) ne sont pas inclus tant qu'une chaîne de dépendances, de compaction et de validation spécifique n'a pas été auditée.

### 3.4 Restauration

Les checkpoints sont examinés par `CheckpointSequence` décroissante. Pour chaque candidat, le moteur vérifie l'identité `CombatId`, l'intégrité du payload et du manifeste, la frontière de commit, le préfixe du journal, les entrées initiales, les versions, les snapshots, les files Scheduler/causales, le registre RNG et les curseurs de commandes. Un candidat est rejeté dès qu'un contrôle obligatoire échoue. Le moteur essaie ensuite le checkpoint antérieur suivant, puis le rejeu complet si toutes les entrées et tous les faits nécessaires sont disponibles et vérifiables. L'échec d'un checkpoint isolé ne suffit jamais à produire `ABORTED`.

### 3.5 Points restant ouverts pour `CombatCheckpoint`

Les décisions `CP-DEC-01` à `CP-DEC-08` et la portée précise de `IS-DEC-010` sont intégrées. Les points suivants restent ouverts.

- source vérifiable de l’origine temporelle, données de tri, références des opérations, générations, compteurs et numérotation des étapes à `POST_COMMIT`

- algorithme cryptographique concret et format de canonicalisation ;
- matrice de compatibilité des versions et migrations autorisées ;
- politique physique de stockage, compression et rétention ;
- cadence de checkpoint et critères de compaction ;
- liste exhaustive des états de cycle de vie autorisés à constituer un point de capture.

## 4. `CombatAbortRecord`

### 4.1 Rôle

`CombatAbortRecord` est le dossier technique immuable qui prouve pourquoi une instance `CombatId` a été déclarée irrécupérable, quelles voies de récupération ont été examinées, et quel est le dernier point durable dont l'intégrité a réellement été vérifiée. Il demeure distinct du `DomainEventLog`, n'est pas un événement de domaine et ne contient aucun résultat de gameplay.

L'abandon est publié par l'opération logique `AbortCommit`, qui lie l'état terminal `CombatLifecycleStatus = ABORTED` au dossier durable. Cette opération est distincte de `FinalCommit` et ne produit ni `CombatResult`, ni `COMBAT_FINALIZED`, ni règlement normal.

### 4.2 Schéma logique révisé — décisions ABR-DEC-01 à ABR-DEC-08

```text
CombatAbortRecord
├── AbortRecordId: OpaqueId
├── AbortCommitId: OpaqueId
├── CombatId: CombatId
├── RootCauseCode: Optional<RootCauseCode>
├── AbortReasonCode: AbortReasonCode
├── FailurePhase: RecoveryFailurePhase
├── ExecutionAvailabilityAtFailure: ExecutionAvailability
├── TerminalFailureAttemptId: Optional<OpaqueId>
├── LastVerifiedDurablePoint: LastVerifiedDurablePoint
│   ├── VerificationStatus: VERIFIED | NO_VERIFIED_POINT
│   ├── RecoveryBaseKind: CHECKPOINT | FULL_REPLAY | NONE
│   ├── SourceCheckpointId: Optional<OpaqueId>
│   ├── SourceCheckpointSequence: Optional<CheckpointSequence>
│   ├── SourceRecoveryAttemptId: Optional<OpaqueId>
│   ├── BoundaryKind: Optional<GENESIS | POST_COMMIT>
│   ├── LastDurableTransactionId: Optional<OpaqueId>
│   ├── LastDurableCommitSequence: Optional<CommitSequence>
│   └── JournalPosition: Optional<JournalPosition>
│       ├── PositionKind: EMPTY | EVENT_PREFIX
│       ├── LastEventExecutionOrdinal: Optional<ExecutionOrdinal>
│       └── LastEventHash: Optional<HashDigest>
├── EvaluatedCheckpoints: OrderedCollection<EvaluatedCheckpoint>
│   ├── EvaluationOrdinal: PositiveInteger
│   ├── RecoveryAttemptId: OpaqueId
│   ├── CheckpointId: OpaqueId
│   ├── CheckpointSequence: CheckpointSequence
│   ├── ValidationPolicyVersion: VersionId
│   ├── DeclaredContentHash: Optional<HashDigest>
│   ├── ComputedContentHash: Optional<HashDigest>
│   ├── ValidationStatus: ACCEPTED | REJECTED
│   └── RejectionCode: Optional<CheckpointRejectionCode>
├── RecoveryAttempts: OrderedCollection<RecoveryAttemptSummary>
│   ├── RecoveryAttemptId: OpaqueId
│   ├── AttemptOrdinal: PositiveInteger
│   ├── RecoveryPath: CHECKPOINT_RESTORE | FULL_REPLAY
│   ├── SourceCheckpointId: Optional<OpaqueId>
│   ├── SourceCheckpointSequence: Optional<CheckpointSequence>
│   ├── TargetBoundary: Optional<CaptureBoundary>
│   ├── DeterministicInputReference: Optional<ImmutableInputReference>
│   ├── CommandStreamBoundary: Optional<CommandStreamBoundary>
│   │   ├── LastAcceptedCommandOrdinal: Optional<CommandOrdinal>
│   │   ├── LastAcceptedCommandId: Optional<OpaqueId>
│   │   └── LastAcceptedCommandHash: Optional<HashDigest>
│   ├── AttemptStatus: SUCCEEDED | FAILED | ABANDONED
│   ├── RecoveryFailureCode: Optional<RecoveryFailureCode>
│   ├── StartedAtUtc: UtcTimestamp
│   └── FinishedAtUtc: Optional<UtcTimestamp>
├── VersionEnvelope: VersionEnvelope
├── WriterEpochAtFailure: Optional<NonNegativeInteger>
├── DiagnosticReference: Optional<OpaqueId>
├── IrrecoverabilityEstablishedAtUtc: UtcTimestamp
├── RecordedAtUtc: UtcTimestamp
└── Integrity: CombatAbortRecordIntegrity
    ├── CanonicalizationVersion: VersionId
    ├── ContentHash: HashDigest
    └── PayloadReference: Optional<PayloadReference>
```

`ImmutableInputReference` réutilise la structure déjà définie pour `CombatCheckpoint` : `InputSetId`, `InputSetHash`, `InputSetSchemaVersion` et `CommandStreamId`. `TargetBoundary` réutilise exactement `CaptureBoundary` et ses dimensions `GENESIS` / `POST_COMMIT`, transaction/commit et position de journal.

### 4.3 Contraintes de cohérence

**Identité et idempotence**

- `CombatId` demeure l'identifiant unique de l'instance ; aucun alias `CombatInstanceId` n'est introduit.
- Au plus un `CombatAbortRecord` terminal est publié par `CombatId`.
- `AbortCommitId` identifie l'opération logique idempotente ; `AbortRecordId` identifie le dossier durable.
- Une répétition avec le même `AbortCommitId` et le même contenu canonique restitue le record existant. Le même identifiant avec un contenu canonique différent constitue un conflit d'intégrité.
- Un autre commit d'abandon ne peut pas créer un second record terminal pour le même `CombatId`.

**Dernier point durable vérifié**

- `VerificationStatus = VERIFIED` exige `RecoveryBaseKind = CHECKPOINT` ou `FULL_REPLAY`, un `SourceRecoveryAttemptId`, une `BoundaryKind` et une `JournalPosition` vérifiées. `SourceRecoveryAttemptId` doit correspondre à exactement une entrée de `RecoveryAttempts` dont `RecoveryPath` correspond à `RecoveryBaseKind`. Pour `CHECKPOINT`, le checkpoint source et sa séquence doivent également correspondre à ceux de cette tentative ; pour `FULL_REPLAY`, la tentative porte l'ensemble d'entrées et la borne de flux qui fondent le point vérifié.
- `RecoveryBaseKind = CHECKPOINT` exige `SourceCheckpointId` et `SourceCheckpointSequence`, qui identifient le checkpoint exact ; `SourceRecoveryAttemptId` référence la tentative `CHECKPOINT_RESTORE` qui a établi sa frontière vérifiée, et les identifiants de checkpoint de cette tentative doivent correspondre exactement.
- `RecoveryBaseKind = FULL_REPLAY` interdit toute référence de checkpoint et exige `SourceRecoveryAttemptId`, qui désigne exactement une entrée `RecoveryAttempts` avec `RecoveryPath = FULL_REPLAY` et qui a établi le préfixe vérifié. Cette tentative part de `GENESIS` et référence l'ensemble d'entrées immuable ainsi que la borne exacte du flux de commandes.
- `GENESIS` exige l'absence de `LastDurableTransactionId` et de `LastDurableCommitSequence`, avec `JournalPosition.PositionKind = EMPTY`.
- `POST_COMMIT` exige `LastDurableTransactionId` et `LastDurableCommitSequence`. Une position `EMPTY` n'est permise que si aucun événement de domaine n'a encore été committé ; sinon la position est `EVENT_PREFIX`.
- `EMPTY` interdit `LastEventExecutionOrdinal` et `LastEventHash` ; `EVENT_PREFIX` les exige tous les deux.
- `VerificationStatus = NO_VERIFIED_POINT` exige `RecoveryBaseKind = NONE` et l'absence de toutes les références de checkpoint, de tentative, de frontières, d'identités transactionnelles/de commit et de positions de journal.

**Évaluations des checkpoints**

- Chaque évaluation référence une tentative `CHECKPOINT_RESTORE` existante par `RecoveryAttemptId` ; son `CheckpointId` et sa `CheckpointSequence` correspondent au checkpoint source de cette tentative.
- `EvaluationOrdinal` est strictement croissant dans le dossier ; l'examen suit la politique de fallback par `CheckpointSequence` décroissante.
- Une évaluation `ACCEPTED` exige les empreintes déclarée et calculée, présentes et égales ; `RejectionCode` est absent.
- Une évaluation `REJECTED` exige `RejectionCode`. Une empreinte absente doit être expliquée par ce code ; une absence de preuve ne vaut jamais validation.

**Tentatives de récupération**

- `AttemptOrdinal` est strictement croissant et fait autorité sur les timestamps.
- `CHECKPOINT_RESTORE` exige le checkpoint source exact et sa séquence ; les champs `DeterministicInputReference` et `CommandStreamBoundary` ne se substituent jamais à cette référence. `TargetBoundary` est obligatoire dès que le checkpoint a été accepté et que la restauration ou le rejeu de suffixe commence ; elle peut être absente uniquement si l'échec survient avant qu'une frontière cible puisse être déterminée, auquel cas `RecoveryFailureCode` l'explique.
- `FULL_REPLAY` interdit `SourceCheckpointId` et `SourceCheckpointSequence`, exige `DeterministicInputReference` (avec `CommandStreamId`) et `CommandStreamBoundary`, et part obligatoirement de `GENESIS`. `TargetBoundary` est renseignée dès qu'une frontière cible est déterminée ; son absence n'est permise que si l'échec intervient avant ce point et est expliqué par `RecoveryFailureCode`.
- Dans `CommandStreamBoundary`, si aucune commande n'a été acceptée, ordinal, identifiant et hash sont tous absents ; sinon les trois sont présents et désignent le même enregistrement immuable du flux.
- `RecoveryFailureCode` est obligatoire pour `AttemptStatus = FAILED` et absent pour `SUCCEEDED`. Il peut être présent pour `ABANDONED` s'il explique l'interruption.
- Si des tentatives existent, `TerminalFailureAttemptId` désigne la dernière tentative `FAILED` qui établit l'absence de voie restante ; aucune tentative d'ordinal supérieur ne peut la suivre. Si aucune tentative ne peut être démarrée, cet identifiant est absent et `FailurePhase` / `AbortReasonCode` expliquent l'impossibilité préliminaire.
- **IS-DEC-026.** Dans le cas IS-DEC-025 uniquement, une restauration vérifiée suivie d'une impossibilité démontrée de la transition obligatoire donne `AttemptStatus = FAILED` avec `RecoveryFailureCode = REQUIRED_TRANSITION_CAPACITY_BLOCKED`. Une évaluation de checkpoint réussie reste `ACCEPTED`. `LastVerifiedDurablePoint` conserve le véritable point vérifié, y compris si `SourceRecoveryAttemptId` désigne cette tentative échouée. Les exigences de `TerminalFailureAttemptId` demeurent inchangées.

**Versionnement, intégrité et métadonnées**

- `VersionEnvelope.SchemaVersion` est l'unique version du schéma du record ; `VersionEnvelope.EventOrderingPolicyVersion` est obligatoire conformément à `CP-INV-023`. Aucun `RecordSchemaVersion` ou champ concurrent n'est ajouté.
- `Integrity.ContentHash` couvre la représentation canonique versionnée de l'identité, du `CombatId`, des classifications, du dernier point vérifié, des évaluations, des tentatives, du `VersionEnvelope` et des références ; le champ `ContentHash` lui-même est exclu.
- L'absence de `PayloadReference` signifie que le payload logique est embarqué (`INLINE`) ; sa présence signifie que le payload est externe (`EXTERNAL`). Aucune copie concurrente ne fait autorité et le payload externe doit être immuable, durable et vérifié avant publication.
- `WriterEpochAtFailure`, `DiagnosticReference`, `StartedAtUtc`, `FinishedAtUtc`, `IrrecoverabilityEstablishedAtUtc` et `RecordedAtUtc` sont des métadonnées d'audit. `DiagnosticReference` est facultatif, soumis aux règles de confidentialité/rétention, jamais requis pour restaurer ou rejouer et jamais autoritaire pour le domaine. Aucun timestamp ne définit l'ordre logique et l'epoch ne restaure aucune autorité d'écriture.
- `IrrecoverabilityEstablishedAtUtc` indique le constat technique d'irrécupérabilité ; `RecordedAtUtc` indique le premier commit durable de `AbortCommit` et reste stable lors des retries.

### 4.4 Invariants

| ID | Invariant |
|---|---|
| `ABR-INV-001` | `AbortRecordId` est unique globalement. |
| `ABR-INV-002` | Au plus un `CombatAbortRecord` terminal existe par `CombatId`. |
| `ABR-INV-003` | Le record est conservé hors du `DomainEventLog`. |
| `ABR-INV-004` | `LastVerifiedDurablePoint` distingue explicitement un point vérifié de l'absence de point vérifiable. |
| `ABR-INV-005` | Un point `VERIFIED` porte une frontière et une position de journal dont les identités et empreintes correspondent au durable vérifié. |
| `ABR-INV-006` | `NO_VERIFIED_POINT` ne porte aucune frontière, référence, séquence, transaction, commit ou position fictive. |
| `ABR-INV-007` | Chaque checkpoint examiné et chaque tentative pertinente sont traçables, y compris les échecs. |
| `ABR-INV-008` | Le record ne contient ni `OutcomeKind`, ni `CombatResult`, ni récompense. |
| `ABR-INV-009` | Un record terminal est corrélé à une instance dont le statut est `ABORTED`. |
| `ABR-INV-010` | Un `CombatId` possédant un `CombatAbortRecord` ne peut posséder un `CombatResult` normal. |
| `ABR-INV-011` | Même `AbortCommitId` et même contenu canonique : record existant restitué ; contenu différent sous la même identité : conflit d'intégrité. |
| `ABR-INV-012` | `AbortCommit` publie logiquement et atomiquement `CombatLifecycleStatus = ABORTED` et le `CombatAbortRecord` durable correspondant ; aucun état intermédiaire contradictoire n'est observable. |
| `ABR-INV-013` | Un seul `AbortCommit` terminal réussi existe par `CombatId` ; `AbortCommitId` et `AbortRecordId` restent stables et univoques dans leurs espaces d'identité. |
| `ABR-INV-014` | Le dernier point vérifié distingue `GENESIS`, `POST_COMMIT` et l'absence de point ; les combinaisons de frontières et positions sont cohérentes, et tout point vérifié référence exactement la tentative qui l'a établi. |
| `ABR-INV-015` | `CommitSequence` et `ExecutionOrdinal` restent deux espaces distincts. |
| `ABR-INV-016` | Toute évaluation identifie le checkpoint exact, la politique, la tentative et son ordre. |
| `ABR-INV-017` | Les tentatives sont ordonnées exclusivement par `AttemptOrdinal`, jamais par timestamp UTC. |
| `ABR-INV-018` | `CHECKPOINT_RESTORE` référence un checkpoint exact et sa frontière cible dès qu'elle peut être établie ; `FULL_REPLAY` référence les entrées immuables et commence à `GENESIS`. |
| `ABR-INV-019` | Cause racine, motif terminal, phase d'établissement et échec d'une tentative sont des dimensions distinctes. |
| `ABR-INV-020` | Hérite de `CP-INV-023` approuvé : `VersionEnvelope.EventOrderingPolicyVersion` est obligatoire ; aucun champ concurrent n'est ajouté. |
| `ABR-INV-021` | Le dossier durable possède une preuve d'intégrité propre ; les diagnostics sont facultatifs, non requis pour restaurer/rejouer et ne sont jamais une autorité de domaine. |
| `ABR-INV-022` | Les timestamps UTC et `WriterEpochAtFailure` sont des métadonnées d'audit, jamais des clés d'ordre ou des autorisations de reprise. |
| `ABR-INV-023` | Toute tentative `FULL_REPLAY` référence un ensemble d'entrées immuable et une borne exacte du préfixe `CommandStreamId` rejoué ; le dernier point vérifié issu du rejeu référence cette tentative par `SourceRecoveryAttemptId`. |
| `ABR-INV-024` | Toute évaluation conserve politique, ordre, tentative et empreintes disponibles ; un rejet possède un code explicite et explique toute preuve absente. |
| `ABR-INV-025` | Si des tentatives existent, `TerminalFailureAttemptId` désigne la dernière tentative `FAILED` établissant l'absence de voie restante. |

Les invariants `ABR-INV-011` à `ABR-INV-019` et `ABR-INV-021` à `ABR-INV-025` sont approuvés par le propriétaire. `ABR-INV-020` est hérité de `CP-INV-023`, déjà approuvé.

### 4.5 Atomicité de l'abandon — `AbortCommit`

`AbortCommitId` identifie l'opération terminale idempotente ; `AbortRecordId` identifie le dossier immuable durable. `AbortCommit` publie ensemble le statut `ABORTED` et le dossier correspondant. Aucun lecteur ne peut observer durablement `ABORTED` sans dossier, ni dossier terminal publié sans statut `ABORTED`.

Si le statut de l'instance et le registre d'abandon reposent sur des stockages physiques distincts, un mécanisme de coordination doit préserver cette atomicité logique et la visibilité cohérente. Le mécanisme physique reste hors périmètre.

### 4.6 Taxonomie et points explicitement non décidés

La séparation des dimensions est approuvée : `RootCauseCode` (cause racine établie, si connue), `AbortReasonCode` (motif terminal), `FailurePhase` (phase où l'irrécupérabilité est établie) et `RecoveryFailureCode` (échec propre à une tentative). Aucun code de mode (forfait, déconnexion, abandon volontaire, timeout) ne peut être inféré d'un incident technique.

**Valeurs approuvées par [IS-DEC-026](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md) pour ce cas uniquement.**

| Dimension | Valeur |
|---|---|
| `RootCauseCode` | `SEQUENCE_CAPACITY_INSUFFICIENT` |
| `RecoveryFailureCode` | `REQUIRED_TRANSITION_CAPACITY_BLOCKED` |
| `AbortReasonCode` | `NO_CAPACITY_FOR_REQUIRED_TRANSITION` |
| `FailurePhase` | `CONTINUATION_VALIDATION` |

Chaque tentative ainsi classée doit porter la preuve immuable du blocage définie dans la [matrice §7.7](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-capacity-failure-evidence), couverte par `Integrity` et liée à la frontière vérifiée, au travail obligatoire, aux entrées et versions, aux clés des séquences et à leur demande exacte. Conserver les preuves d'inéligibilité ou d'équivalence des voies de récupération. Les diagnostics facultatifs ne remplacent pas cette preuve. La liaison concrète du payload et ses champs restent à spécifier avant la revue de cohérence de l'extension.

Les valeurs exhaustives de ces taxonomies, l'algorithme cryptographique concret, la politique physique de stockage/coordination, la confidentialité et la rétention des diagnostics restent à spécifier. Leur ouverture ne remet pas en cause l'approbation des huit décisions de structure et de sémantique ci-dessus.

### 4.7 Statut du schéma

**Décisions ABR-DEC-01 à ABR-DEC-08 :** `approved`.  
**Invariants ABR-INV-011 à ABR-INV-019 et ABR-INV-021 à ABR-INV-025 :** `approved`.  
**ABR-INV-020 :** `inherited_approved_from_CP-INV-023`.  
**Revue de cohérence post-intégration :** `passed` (16 décembre 2026). Portée historique ABR draft 0.4 ; revue de l’extension IS-DEC-026 non exécutée.

## 5. `TerminalStateSnapshot`

### 5.1 Rôle et frontière de capture

`TerminalStateSnapshot` est la photographie immuable de l'état logique utilisée pour déterminer l'issue du combat. Elle est capturée conformément à la séquence `CLF-006` approuvée :

1. terminer les réactions causales déjà admises ;
2. finaliser les morts en attente (`DEATH_PENDING` vers `DEAD`) ;
3. capturer et committer `TerminalStateSnapshot` ;
4. déterminer le résultat exclusivement depuis ce snapshot ;
5. annuler les opérations indépendantes restantes qui ne sont pas commencées ;
6. effectuer le nettoyage logique des effets et charges ;
7. publier `COMBAT_FINALIZED`, puis geler le journal de domaine et calculer son empreinte définitive.

Le snapshot représente l'état après clôture causale et finalisation des morts, mais avant annulation des opérations indépendantes et nettoyage logique. Le nettoyage ne peut pas modifier rétroactivement le snapshot ou le candidat calculé depuis celui-ci.

La transaction `TerminalSnapshotCommit` persiste atomiquement le snapshot immuable, son identité de commit, sa frontière source et le curseur durable de l'étape de finalisation. Elle ne publie pas d'événement de gameplay et n'ajoute pas elle-même un événement au `DomainEventLog`. Le commit technique de capture est distinct du commit source dont le snapshot représente l'état.

### 5.2 Schéma logique

```text
TerminalStateSnapshot
├── TerminalStateSnapshotId: OpaqueId
├── CombatId: CombatId
├── FinalizationId: OpaqueId
├── CapturedAtLogicalTimeUs: LogicalTimeUs
├── SourceBoundary
│   ├── CaptureBoundary: GENESIS | POST_COMMIT
│   ├── SourceCommitSequence: Optional<CommitSequence>
│   ├── SourceEventExecutionOrdinal: Optional<ExecutionOrdinal>
│   └── SourceJournalHash: HashDigest
├── TerminalSnapshotCommitId: OpaqueId
├── ModePolicyId: OpaqueId
├── ModePolicyVersion: VersionId
├── OutcomeDeterminationPolicyVersion: Optional<VersionId>
├── RulesetVersion: VersionId
├── ConfigurationVersion: VersionId
├── ConfigurationHash: HashDigest
├── ActorTerminalStates: Collection<ActorTerminalState>
│   ├── ActorId: OpaqueId
│   ├── OwnerId: Optional<OpaqueId>
│   ├── TeamId: Optional<OpaqueId>
│   ├── LifeState: ActorLifeState
│   ├── ParticipationState: PRESENT | REMOVED
│   └── ModeRelevantTerminalFlags: VersionedTypedPayload
├── ModeOutcomeInputs
│   ├── PayloadSchemaVersion: VersionId
│   ├── PayloadType: OpaqueId
│   └── Payload: TypedPayload
├── SnapshotSchemaVersion: VersionId
├── CanonicalizationVersion: VersionId
├── PayloadHash: HashDigest
└── CapturedAtUtc: UtcTimestamp
```

`ModePolicyId` et `ModePolicyVersion` au niveau supérieur discriminent `ModeOutcomeInputs` ; ils ne sont pas sérialisés une seconde fois dans le payload. `OutcomeDeterminationPolicyVersion` n'est renseigné que si la politique de détermination du résultat est versionnée indépendamment de `ModePolicyVersion`. À défaut, `ModePolicyVersion` constitue la référence sémantique faisant autorité. `CalculationProfileVersion` de `FinalizationCandidate` reste distinct : il identifie le profil de calcul et ne remplace pas la version de la politique métier.

### 5.3 Frontière source et transaction de capture

- `CaptureBoundary = GENESIS` désigne exclusivement l'état initial sans commit source antérieur ni événement de domaine ; `SourceCommitSequence` et `SourceEventExecutionOrdinal` sont absents et `SourceJournalHash` porte l'empreinte canonique de la frontière vide.
- `CaptureBoundary = POST_COMMIT` exige un `SourceCommitSequence` positif identifiant le dernier commit source dont les effets sont inclus. `SourceJournalHash` et, lorsqu'un événement de domaine existe dans le préfixe, `SourceEventExecutionOrdinal`, identifient le préfixe exact.
- `SourceCommitSequence` n'est jamais déduit de `SourceEventExecutionOrdinal`. Les deux ordres ont des domaines distincts.
- `TerminalSnapshotCommitId` identifie la transaction technique qui rend le snapshot et le curseur de finalisation durables. Il ne remplace pas `SourceCommitSequence`.
- Une répétition après commit retourne le snapshot existant. Une répétition avec un contenu canonique différent est un conflit d'intégrité.
- Avant le commit, aucun payload partiel n'est une source autoritaire. Après le commit, le snapshot est immuable.
- La stratégie physique de transaction, de stockage ou de fencing n'est pas choisie ici ; seule la garantie logique d'atomicité est normative.

### 5.4 Exhaustivité et déterminisme des acteurs

`ActorTerminalStates` contient l'ensemble complet des acteurs du roster autoritaire qui sont pertinents pour la politique de résultat du mode au point de capture. La politique du mode définit le critère de pertinence ; le moteur partagé ne déduit pas le statut d'acteur essentiel à partir de la seule présence d'une entité dans la scène.

- Chaque `ActorId` apparaît au plus une fois.
- La collection est ordonnée canoniquement par `ActorId` selon la règle de canonicalisation déclarée.
- `LifeState` décrit l'état de vie ; `ParticipationState` distingue séparément un acteur encore présent d'un acteur retiré du combat.
- Un acteur mort et présent peut donc être représenté par `LifeState = DEAD` et `ParticipationState = PRESENT`; un acteur retiré n'est pas assimilé à un acteur mort.
- Un acteur absent du roster outcome-relevant n'est pas ajouté artificiellement ; si un acteur requis par la politique manque, la capture est invalide.
- Les champs propres au mode restent définis par les contrats de mode. `ModeRelevantTerminalFlags` est typé et versionné ; aucun champ de mode n'est inventé dans le moteur partagé.

### 5.5 Payload du mode et versions sémantiques

`ModeOutcomeInputs` est un payload strictement discriminé par `ModePolicyId`, `ModePolicyVersion`, `PayloadSchemaVersion` et `PayloadType`. Chaque politique de mode définit les champs requis, contraintes, règles de canonicalisation, traitement des champs inconnus et comportement en cas de champ absent.

Les références de version utilisées pour interpréter le snapshot doivent désigner des artefacts immuables. Toute version inconnue, indisponible ou incompatible bloque la détermination du résultat, sauf mécanisme de compatibilité ou migration explicitement versionné et approuvé. Aucun défaut implicite ne peut modifier le résultat.

### 5.6 Intégrité canonique

`PayloadHash` est calculé sur une représentation canonique déterministe couvrant les identités stables du snapshot, sa frontière source, le temps logique de capture, les versions sémantiques, le roster terminal et les entrées de résultat du mode. Le champ `PayloadHash` lui-même est exclu du calcul.

`CapturedAtUtc` et les métadonnées purement diagnostiques sont exclues du calcul et ne peuvent pas influencer l'issue. `CapturedAtLogicalTimeUs` est inclus, car une politique de mode peut en dépendre. Les collections, valeurs nulles, champs absents et encodages doivent avoir une représentation canonique définie par `CanonicalizationVersion`.

L'algorithme cryptographique concret n'est pas choisi par ce schéma : il doit être fixé par un contrat d'intégrité global unique ou explicitement identifié par l'enveloppe d'intégrité applicable. Aucune seconde définition concurrente n'est créée ici. La vérification du hash est obligatoire avant toute consommation du snapshot.

### 5.7 Invariants

| ID | Contrainte |
|---|---|
| `TSS-INV-001` | Un snapshot appartient à un seul `CombatId` et à un seul `FinalizationId`. |
| `TSS-INV-002` | Un snapshot terminal est capturé au plus une fois par `FinalizationId`. |
| `TSS-INV-003` | La capture suit l'ordre CLF-006 : réactions causales, morts en attente, snapshot, détermination du résultat, annulation des opérations indépendantes non commencées, nettoyage, publication terminale. |
| `TSS-INV-004` | La frontière source identifie exactement le préfixe durable dont le snapshot est dérivé. |
| `TSS-INV-005` | Le snapshot est immuable après son commit de capture. |
| `TSS-INV-006` | Toutes les entrées utilisées pour calculer le résultat sont présentes et versionnées dans le snapshot. |
| `TSS-INV-007` | Les champs techniques d'audit ne sont pas utilisés pour déterminer l'issue du combat. |
| `TSS-INV-008` | Le snapshot n'est ni un résultat de gameplay ni une autorisation de règlement. |
| `TSS-INV-009` | Un snapshot committé est unique par `FinalizationId`. |
| `TSS-INV-010` | Une nouvelle demande pour un `FinalizationId` déjà committé restitue la même identité et le même hash. |
| `TSS-INV-011` | Un contenu canonique différent pour un `FinalizationId` existant constitue un conflit d'intégrité et ne peut pas remplacer le snapshot. |
| `TSS-INV-012` | La séquence de commit source, la frontière de capture, l'ordinal d'événement et le hash du journal décrivent un seul préfixe durable exact. |
| `TSS-INV-013` | `GENESIS` et `POST_COMMIT` respectent des contraintes mutuellement exclusives de nullabilité et de séquence. |
| `TSS-INV-014` | Toutes les versions sémantiques nécessaires à l'interprétation et au calcul du résultat sont présentes, immuables et résolubles. |
| `TSS-INV-015` | Les états terminaux des acteurs sont complets, uniques, ordonnés canoniquement et cohérents avec le préfixe source. |
| `TSS-INV-016` | Les entrées de résultat du mode respectent exactement la politique et le schéma de payload déclarés. |
| `TSS-INV-017` | Aucune entrée absente, inconnue ou incompatible ne reçoit de valeur par défaut implicite. |
| `TSS-INV-018` | La vérification du hash réussit avant toute lecture par un consommateur de résultat. |
| `TSS-INV-019` | Le hash est calculé sur une représentation canonique déterministe identifiée par `CanonicalizationVersion`. |
| `TSS-INV-020` | La persistance du snapshot et le curseur de l'étape de finalisation sont committés atomiquement. |
| `TSS-INV-021` | Un snapshot committé est immuable et n'est jamais remplacé par un état runtime ultérieur. |
| `TSS-INV-022` | Le snapshot seul ne peut publier résultat, événement final, règlement, récompense ou progression. |
| `TSS-INV-023` | La détermination du résultat lit exclusivement le snapshot committé et la politique versionnée exacte qu'il référence. |

Les champs exacts de chaque payload de mode restent soumis aux contrats propres à ces modes. Leur absence ou incompatibilité bloque la détermination du résultat ; elle n'autorise pas une interprétation permissive.

## 6. `FinalizationCandidate`

### 6.1 Rôle

`FinalizationCandidate` est le résultat provisoire calculé exclusivement depuis un `TerminalStateSnapshot` immuable. Il permet de reprendre la finalisation sans recalculer l'instantané ni exposer un résultat non committé.

Il reste un artefact interne. Il n'est pas un `CombatResult`, ne déclenche aucun règlement et ne modifie pas la progression.

### 6.2 Schéma logique proposé

```text
FinalizationCandidate
├── CandidateId: OpaqueId
├── CombatId: CombatId
├── FinalizationId: OpaqueId
├── TerminalStateSnapshotId: OpaqueId
├── TerminalStateSnapshotHash: HashDigest
├── OutcomeKind: OutcomeKind
├── ModePolicyId: OpaqueId
├── ModePolicyVersion: VersionId
├── OutcomeDeterminationPolicyVersion: Optional<VersionId>
├── RulesetVersion: VersionId
├── ResultVersionCandidate: PositiveInteger
├── OutcomePayload: StrictVersionedTypedPayload
│   ├── PayloadType: OutcomePayloadType
│   ├── PayloadSchemaVersion: VersionId
│   └── PayloadBody: TypedPayload
├── CalculationProfileVersion: VersionId
├── CanonicalizationVersion: VersionId
├── CandidateHash: HashDigest
└── CreatedAtUtc: UtcTimestamp
```

### 6.3 Contraintes et invariants

| ID | Contrainte |
|---|---|
| `FC-INV-001` | Le candidat référence un snapshot appartenant au même `CombatId` et au même `FinalizationId`. |
| `FC-INV-002` | `OutcomeKind` est une issue de gameplay définie par le mode ; `ABORTED` est interdit. |
| `FC-INV-003` | Le candidat est calculé uniquement depuis le snapshot référencé et les versions explicitement listées. |
| `FC-INV-004` | Un candidat durable est immuable ; une répétition de calcul avec les mêmes identités et versions restitue le même candidat. |
| `FC-INV-005` | Une même identité de candidat avec un contenu ou hash différent constitue un conflit d'intégrité. |
| `FC-INV-006` | Le candidat n'est pas exposé aux consommateurs publics, au service de récompenses ou à la progression. |
| `FC-INV-007` | La présence du candidat ne prouve pas que `FinalCommit` a été effectué. |
| `FC-INV-008` | `ResultVersionCandidate` est conservé sans modification lors de la conversion atomique en `CombatResult`. |
| `FC-INV-009` | Au plus un candidat canonique durable existe par `FinalizationId`. |
| `FC-INV-010` | Une reprise avec la même finalisation, le même snapshot et le même envelope de versions restitue le même candidat, la même identité et le même hash. |
| `FC-INV-011` | La réutilisation d'une identité de candidat avec un contenu canonique différent constitue un conflit d'intégrité et ne peut pas écraser le candidat. |
| `FC-INV-012` | Le candidat référence le snapshot committé exact par `TerminalStateSnapshotId` et `TerminalStateSnapshotHash` correspondants ; toute divergence bloque le calcul. |
| `FC-INV-013` | Le calcul lit exclusivement le snapshot committé et les versions sémantiques et algorithmiques immuables exactement référencées par le candidat. |
| `FC-INV-014` | Toute version sémantique ou algorithmique inconnue, indisponible ou incompatible bloque le calcul, sauf contrat de compatibilité/migration explicitement versionné et approuvé. |
| `FC-INV-015` | Le discriminateur, le schéma et le corps du payload sont conformes au mode, à l'issue et aux versions de politique applicables. |
| `FC-INV-016` | Aucun champ manquant ou inconnu ne reçoit de valeur/interprétation implicite susceptible de modifier le résultat ; un champ obligatoire absent ou incompatible bloque la validation. |
| `FC-INV-017` | `ABORTED` n'est jamais un `OutcomeKind` de candidat et reste exclusivement un statut de cycle de vie. |
| `FC-INV-018` | `ResultVersionCandidate` est fixé et immuable à `CandidateCommit`, désigne la valeur exacte de `CombatResult.ResultVersion` et est copié sans modification par `FinalCommit` ; une reprise ne peut pas l'incrémenter et aucune allocation/publication de version publique ni aucun effet externe n'intervient avant `FinalCommit`. |
| `FC-INV-019` | `CandidateHash` repose sur une représentation canonique déterministe identifiée par la `CanonicalizationVersion` immuable et résoluble ; cette version est incluse dans la préimage du hash. |
| `FC-INV-020` | La vérification de `CandidateHash` réussit obligatoirement avant que `FinalCommit` consomme le candidat ; toute divergence bloque la finalisation comme échec d'intégrité. |
| `FC-INV-021` | Le candidat complet et immuable, son identité de commit durable et le curseur/statut de finalisation de l'étape 4 de CLF-006 sont committés atomiquement. |
| `FC-INV-022` | Un candidat committé est immuable ; une reprise/retry restitue ce même candidat et ne recalcule jamais l'issue depuis un état runtime postérieur au snapshot. |
| `FC-INV-023` | L'existence du candidat ne publie pas `COMBAT_FINALIZED`, n'établit pas `FINALIZED`, ne crée/expose aucun résultat public et ne déclenche aucun règlement, récompense, progression ou effet externe ; ces effets restent derrière `FinalCommit`. |
| `FC-INV-024` | Les versions sémantiques (`ModePolicyVersion`, `OutcomeDeterminationPolicyVersion` lorsqu'elle est distincte, `RulesetVersion`) sont identifiées séparément de `CalculationProfileVersion`, qui identifie le profil algorithmique déterministe. |
| `FC-INV-025` | La publication ou mise à jour ultérieure d'une politique ou d'un profil ne modifie jamais rétroactivement les références ni le contenu d'un candidat committé. |
| `FC-INV-026` | Chaque payload déclare explicitement un `PayloadType` et un `PayloadSchemaVersion` immuable. |
| `FC-INV-027` | Toute incompatibilité entre type/schéma/corps du payload, issue, politique de mode ou versions de politique applicables bloque la validation du candidat. |
| `FC-INV-028` | La canonicalisation du payload est déterministe et conforme à la version de schéma déclarée et au contrat du mode correspondant. |
| `FC-INV-029` | `TerminalStateSnapshotHash` est strictement égal au `PayloadHash` du snapshot committé identifié par `TerminalStateSnapshotId` ; toute divergence bloque la création ou la validation du candidat. |
| `FC-INV-030` | `CandidateId` est l'identité durable et la clé d'idempotence de `FinalizationCandidateCommit`, qui l'associe atomiquement au candidat complet et au curseur/statut de l'étape 4 ; aucun `CandidateCommitId` distinct n'est défini. |

Le candidat conserve `TerminalStateSnapshotId` et `TerminalStateSnapshotHash` issus du snapshot committé. Avant calcul, le moteur vérifie l'empreinte du snapshot et la correspondance avec le couple ID/hash enregistré ; toute divergence bloque le calcul. Le candidat ne peut être réassocié à un autre snapshot ni à un état runtime postérieur.

L'enveloppe de versions du candidat distingue les références sémantiques (`ModePolicyId` / `ModePolicyVersion`, `OutcomeDeterminationPolicyVersion` lorsqu'elle est indépendante, `RulesetVersion`) du profil algorithmique (`CalculationProfileVersion`). Toutes les références doivent résoudre vers des artefacts immuables. La configuration et les autres versions déjà contenues dans le snapshot sont héritées par la référence ID/hash du snapshot et ne sont pas dupliquées dans le candidat. Toute référence inconnue ou incompatible bloque le calcul, sauf contrat de compatibilité/migration explicitement versionné et approuvé. Une évolution ultérieure des politiques ou profils ne modifie pas un candidat committé.

Le payload du résultat est représenté par `PayloadType`, `PayloadSchemaVersion` et `PayloadBody`. Le type et la version de schéma sont obligatoires, immuables et compatibles avec `OutcomeKind`, `ModePolicyId` / `ModePolicyVersion` et `OutcomeDeterminationPolicyVersion` lorsqu'elle existe. Les contrats de mode définissent les champs requis, types permis, contraintes, canonicalisation et traitement des champs inconnus ou absents. Une incompatibilité ou l'absence d'un champ requis bloque la validation ; aucun défaut implicite ne peut changer l'issue. `ABORTED` reste exclu de `OutcomeKind`.

`ResultVersionCandidate` est la valeur exacte proposée pour `CombatResult.ResultVersion`, et non une version de schéma du candidat ni un compteur de tentatives de calcul/récupération. Elle est fixée et immuable lors de `CandidateCommit`, puis copiée sans changement dans `CombatResult.ResultVersion` par `FinalCommit`. Les reprises et répétitions de traitement ne l'incrémentent pas. Aucun résultat ni allocation de version publique, ni effet externe, n'est publié avant `FinalCommit`. La politique qui détermine la valeur numérique à proposer et son éventuelle relation avec une version globale reste hors du périmètre de FC-DEC-05.

Le candidat porte une `CanonicalizationVersion` immuable et résoluble. La représentation canonique déterminée par cette version couvre `CandidateId`, `CombatId`, `FinalizationId`, `TerminalStateSnapshotId`, `TerminalStateSnapshotHash`, `OutcomeKind`, l'intégralité de `OutcomePayload` (type, version de schéma et corps), `ModePolicyId`, `ModePolicyVersion`, `OutcomeDeterminationPolicyVersion` lorsqu'elle existe, `RulesetVersion`, `CalculationProfileVersion`, `ResultVersionCandidate` et `CanonicalizationVersion`. `CandidateHash` lui-même et `CreatedAtUtc` sont exclus de la préimage. La canonicalisation est déterministe. Avant que `FinalCommit` consomme le candidat, le moteur recalcule/vérifie l'empreinte ; toute divergence bloque la finalisation comme échec d'intégrité. L'algorithme cryptographique est celui du contrat global d'intégrité et n'est pas redéfini ici.

La règle est un seul candidat canonique par `FinalizationId`. Une tentative de recalcul avec un autre profil sous la même finalisation constitue un conflit, sauf procédure de migration explicitement approuvée.

`FinalizationCandidateCommit` est une transaction logique atomique couvrant le candidat complet et immuable, son identité durable de commit et le curseur/statut de finalisation marquant l'étape 4 de CLF-006 comme committée. Avant le commit, aucun candidat partiel n'est autoritaire et le curseur/statut ne peut pas annoncer l'étape comme terminée. Après le commit, le candidat, son identité de commit et le curseur/statut sont tous durables ; une reprise retourne le même candidat sans redéterminer l'issue. La transaction est idempotente et n'est acceptée que sous l'epoch du writer actif ; un writer dont l'autorité a expiré ou a été remplacée ne peut pas committer. Cette transaction ne crée ni ne publie `CombatResult`, `COMBAT_FINALIZED` ou `FINALIZED`, et n'autorise aucun effet externe ; ces actions restent exclusivement dans `FinalCommit`.

Conformément à FC-DEC-08 / FC-INV-029, `TerminalStateSnapshotHash` est strictement égal au `PayloadHash` du snapshot committé désigné par `TerminalStateSnapshotId`. Le moteur vérifie l'égalité sur le snapshot immuable ; toute divergence bloque le candidat. Cette valeur est copiée telle quelle : elle n'est pas recalculée avec la `CanonicalizationVersion` du candidat et aucun champ d'empreinte supplémentaire n'est ajouté au snapshot.

Conformément à FC-DEC-09 / FC-INV-030, `CandidateId` est à la fois l'identité stable du candidat et l'identité durable / clé d'idempotence de `FinalizationCandidateCommit`. La transaction atomique lie ce `CandidateId` au candidat complet et au curseur/statut de l'étape 4. Une répétition avec la même identité et le même contenu retourne le commit existant ; une réutilisation avec un contenu différent est un conflit d'intégrité. Aucun `CandidateCommitId` distinct n'est défini.

## 7. `CombatResult`

### 7.1 Rôle

`CombatResult` est l'unique résultat de gameplay immuable d'une `CombatInstance`. Il n'existe comme résultat durable publiable qu'après le commit atomique `FinalCommit` qui associe le résultat, `COMBAT_FINALIZED`, le statut `FINALIZED` et les métadonnées terminales du journal.

### 7.2 Schéma logique proposé

```text
CombatResult
├── CombatResultId: OpaqueId
├── CombatId: CombatId
├── FinalizationId: OpaqueId
├── CandidateId: OpaqueId
├── TerminalStateSnapshotId: OpaqueId
├── ResultVersion: PositiveInteger
├── OutcomeKind: OutcomeKind
├── ModePolicyId: OpaqueId
├── ModePolicyVersion: VersionId
├── RulesetVersion: VersionId
├── ResultPayload: VersionedTypedPayload
├── ResultSchemaVersion: VersionId
├── FinalizedAtLogicalTimeUs: LogicalTimeUs
├── FinalizedAtUtc: UtcTimestamp
├── FinalizedEventId: OpaqueId
├── FinalEventExecutionOrdinal: ExecutionOrdinal
├── FinalJournalHash: HashDigest
└── ResultHash: HashDigest
```

### 7.3 Contraintes et invariants

| ID | Contrainte |
|---|---|
| `CR-INV-001` | Au plus un `CombatResult` existe par `CombatId`. |
| `CR-INV-002` | `CombatResult` n'est créé/rendu visible qu'au commit atomique `FinalCommit`. |
| `CR-INV-003` | Le résultat référence le candidat et le snapshot de la même instance et finalisation. |
| `CR-INV-004` | `OutcomeKind` exclut `ABORTED`. |
| `CR-INV-005` | Le résultat est immuable après `FinalCommit`. |
| `CR-INV-006` | `FinalEventExecutionOrdinal` désigne l'événement `COMBAT_FINALIZED`, dernier événement du journal. |
| `CR-INV-007` | `FinalJournalHash` correspond à l'empreinte du journal final incluant `COMBAT_FINALIZED`. |
| `CR-INV-008` | `ResultHash` est calculé sur une représentation canonique versionnée du résultat, sans inclure le champ `ResultHash` lui-même. |
| `CR-INV-009` | `ResultVersion` est stable et réutilisé dans la clé d'idempotence de `CLF-008`. |
| `CR-INV-010` | Un `CombatResult` implique `CombatLifecycleStatus = FINALIZED` et l'existence de l'unique `COMBAT_FINALIZED`. |
| `CR-INV-011` | Un `CombatResult` ne contient pas de code d'abandon technique ni de décision de remboursement implicite. |

Le résultat ne porte pas directement les effets de récompense ou de progression. Ces systèmes consomment le `CombatResult` final selon leurs contrats propres, notamment `CLF-008`.

## 8. Relations et cardinalités inter-structures

| Source | Cible | Cardinalité proposée | Règle |
|---|---|---:|---|
| `CombatId` | `CombatCheckpoint` | `1 : 0..N` | Plusieurs checkpoints successifs peuvent être conservés pour une instance. |
| `CombatId` | `CombatAbortRecord` | `1 : 0..1` | Un seul dossier d'abandon terminal au maximum. |
| `CombatId` | `TerminalStateSnapshot` | `1 : 0..1` | Un snapshot terminal par finalisation de l'instance. |
| `TerminalStateSnapshot` | `FinalizationCandidate` | `1 : 0..1` candidat canonique | Le candidat est calculé depuis le snapshot. |
| `CombatId` | `CombatResult` | `1 : 0..1` | Un seul résultat final par instance. |
| `FinalizationCandidate` | `CombatResult` | `1 : 0..1` | Le résultat final est issu du candidat committé. |

### 8.1 États cohérents autorisés

| `CombatLifecycleStatus` | `CombatAbortRecord` | `TerminalStateSnapshot` | `FinalizationCandidate` | `CombatResult` |
|---|---:|---:|---:|---:|
| `PREPARING` / `RUNNING` / `END_PENDING` | absent | absent | absent | absent |
| `FINALIZING` avant snapshot | absent | absent | absent | absent |
| `FINALIZING` après snapshot | absent | présent | absent ou présent | absent |
| `FINALIZED` | absent | présent | présent | présent |
| `ABORTED` avant finalisation | présent | absent | absent | absent |
| `ABORTED` pendant finalisation | présent | éventuellement présent | éventuellement présent | absent |

Un checkpoint peut exister dans chacun de ces états s'il a été créé avant le point terminal et respecte les règles de cohérence. Un checkpoint ne remplace jamais les records de finalisation ou d'abandon.

### 8.2 Exclusivité terminale

Pour un même `CombatId` :

- `FINALIZED` implique un `CombatResult` et un `COMBAT_FINALIZED` durables, et l'absence de `CombatAbortRecord` terminal ;
- `ABORTED` implique un `CombatAbortRecord` durable et l'absence de `CombatResult` et de `COMBAT_FINALIZED` ;
- `FINALIZED` et `ABORTED` ne peuvent jamais coexister ;
- un `FinalizationCandidate` peut exister avant un abandon pendant `FINALIZING`, mais ne devient jamais un résultat final par inférence.

## 9. Frontières transactionnelles des structures

| Transaction | Écritures logiques atomiques |
|---|---|
| `CheckpointPublish` | manifeste, payload complet, intégrité, point du journal et publication de l'état utilisable du checkpoint |
| `AbortCommit` | statut terminal `ABORTED` et `CombatAbortRecord` durable, sans événement de domaine |
| `TerminalSnapshotCommit` | `TerminalStateSnapshot` immuable et marqueur durable de l'étape de capture |
| `CandidateCommit` / `FinalizationCandidateCommit` | `FinalizationCandidate` complet et immuable, identité durable du commit, curseur/statut durable de l'étape 4 de CLF-006 ; commit atomique, idempotent et fenced par l'epoch du writer actif |
| `FinalCommit` | `CombatResult`, `COMBAT_FINALIZED`, statut `FINALIZED`, ordinal et empreinte finaux |

Ces noms désignent des unités logiques. La présente spécification n'impose pas qu'elles soient des transactions SQL ou utilisent une technologie particulière. La persistance doit néanmoins démontrer les atomicités fonctionnelles ci-dessus.

## 10. Questions restant ouvertes avant ratification des schémas

1. **Checkpoint — cohérence du cycle de vie :** liste exacte des valeurs `CombatLifecycleStatus` admissibles pour la capture et interdiction/traitement des états terminaux.
2. **Identifiants physiques :** UUID, ULID ou autre format opaque ; aucune option n'est imposée ici.
3. **Empreintes :** algorithme, encodage, canonicalisation, version et chaîne d'empreintes du journal ; le périmètre logique du hash de checkpoint est défini, mais son implémentation cryptographique ne l'est pas.
4. **Payloads :** représentation embarquée ou externe désormais non ambiguë ; compression, chiffrement, taille maximale et rétention restent ouverts.
5. **Versions :** matrice de compatibilité et migrations autorisées pour chaque version de `VersionEnvelope`, y compris `EventOrderingPolicyVersion` et `RngAlgorithmVersion`.
6. **Résultats de mode :** schéma exact de `OutcomeKind` et de `ModeOutcomeInputs` / `OutcomePayload` par mode.
7. **Finalisation :** la cardinalité d'un candidat canonique par `FinalizationId` est fixée par FC-DEC-01 ; la sémantique complète et la génération de `FinalizationId` restent à spécifier.
8. **Version de résultat :** la relation entre `ResultVersionCandidate` et `CombatResult.ResultVersion` est fixée par FC-DEC-05 ; la politique qui détermine la valeur numérique à proposer reste à spécifier.
9. **Abandon :** audit en cours de la taxonomie de `AbortReasonCode`, de la provenance du dernier point vérifié, des évaluations de checkpoints et des tentatives de récupération.
10. **Entrées déterministes :** format et règles de rétention des enregistrements append-only du `CommandStreamId`, au-delà des curseurs acceptés/appliqués désormais définis.
11. **Rétention et confidentialité :** durée de conservation des checkpoints, records d'abandon, diagnostics et données terminales.
12. **Cadence et compaction :** politique de fréquence, de conservation et de compaction des checkpoints ; aucun seuil numérique n'est fixé.

## 11. Décisions non prises par ce document

Ce brouillon ne décide pas :

- de la technologie de base de données ou de stockage ;
- de la configuration technique du modèle d'autorité du writer et de la gestion des epochs, au-delà de l'exigence de fencing par l'epoch du writer actif approuvée pour `FinalizationCandidateCommit` ;
- de la valeur des leases, timeouts, cadences de checkpoint ou nombres de tentatives ;
- de l'algorithme cryptographique ;
- des migrations automatiques de schéma ;
- des règles de récompense, de progression, de remboursement, de consommables ou de tentatives ;
- des résultats et champs propres aux modes non spécifiés ;
- de l'implémentation Unity/C# ni de l'exécution des tests.

## 12. Statut

| Élément | Statut |
|---|---|
| Structure contractuelle `CLF-016-R01` à `R07` | `approved` |
| Contenu détaillé des clauses R01 à R07 | `pending_detailed_validation` |
| `CombatCheckpoint` draft 0.3 | `pending_coherence_review` |
| `CLF-016-IS-DEC-010` | `approved` pour les trois états de phase et le curseur initial à GENESIS |
| `CombatAbortRecord` draft 0.4 | `coherence_review_passed` |
| Décisions ABR-DEC-01 à ABR-DEC-08 | `approved` |
| Audit ABR-AUD-001 à ABR-AUD-008 | `accepted_and_integrated` |
| ABR-INV-011 à ABR-INV-019 et ABR-INV-021 à ABR-INV-025 | `approved` |
| ABR-INV-020 | `inherited_approved_from_CP-INV-023` |
| `TerminalStateSnapshot` draft 0.5 | `coherence_review_passed` |
| Décisions TSS-DEC-01 à TSS-DEC-07 | `approved` |
| Invariants TSS-INV-009 à TSS-INV-023 | `approved` |
| `FinalizationCandidate` draft 1.1 | `owner_decisions_approved; strict_payload_integrated; result_version_semantics_integrated; canonical_integrity_integrated; atomic_candidate_commit_integrated; coherence_review_pending` |
| FC-DEC-01 à FC-DEC-07 | `approved` |
| FC-INV-009 à FC-INV-028 | `approved` |
| `CombatResult` | `pending_audit` |
| CP-INV-013 à CP-INV-025 | `approved` |
| Invariants inter-structures hors checkpoint | `proposed_not_ratified` |
| Compatibilité des versions et sérialisation | `pending_specification` |
| Contrat global CLF-016 | `pending_validation` |
| Implémentation | `not_started` |
| Tests | `not_executed` |
| Publication GitHub | Branche de travail dédiée ; `main` et v1.3.0 inchangées |

## IS-DEC-051 — PAL_SKILL logical evidence requirements

The logical payload/recovery contract must be able to verify, from original pinned source evidence, the deployed Pal actor, immutable owner, Pal instance and definition, profile version, effective skill occurrence, trigger kind and occurrence identity, timer anchor or threshold progress/consumption or owner-event identity, cooldown state, producer route, original emissions, applicable generation, target policy, root lineage, selected request, outcome, ordinary commitment and continuation. This is a logical evidence requirement, not authorization to add physical fields before IS-AUD-019 adapter review.

Do not infer fields or values for timer cadence, threshold, reset/carry, skill priority, exemption, new Scheduler rank or key. A verified retry reuses established identities and outcomes. Incomplete evidence blocks verified recovery under the existing fallback.

## CACTUS_BABY — [IS-DEC-052](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-052_CACTUS_BABY_BONUS_COUNTING_AND_RESOLUTION_APPROVED.md)

Distinguer le combat, l’instance déployée, son propriétaire, la configuration versionnée, l’attaque normale parente et sa première touche réussie éligible. Relier cette touche à l’impact et, au troisième crédit, à la composante dépendante. Conserver la progression, les parents déjà crédités encore pertinents, la consommation de trois unités au déclenchement et le résultat acquis. Un compteur à zéro ne prouve pas qu’un projectile ultérieur peut compter. Aucun champ physique ajouté. Voir la [traçabilité](AUDIT_CLF-016_IS-AUD-020_CACTUS_BABY_REVIEW.md#6-technical-trace).

## CACTUS_BABY — éligibilité de la touche — [IS-DEC-053](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-053_CACTUS_BABY_HIT_ELIGIBILITY_APPROVED.md)

Une touche confirmée autrement éligible compte malgré absorption intégrale par bouclier, immunité ordinaire aux dégâts ou perte effective de PV nulle. L’esquive, la cible invalide et l’impact bloqué par invulnérabilité absolue ne comptent pas. Les protections restent applicables à la composante dépendante. Conserver la preuve de la touche et de son éligibilité, sa liaison à l’impact et au parent et l’issue acquise conformément à IS-DEC-052. Une perte de PV nulle ne suffit pas à dériver ces faits. Aucun champ physique ajouté ; IS-AUD-019 reste ouvert.
