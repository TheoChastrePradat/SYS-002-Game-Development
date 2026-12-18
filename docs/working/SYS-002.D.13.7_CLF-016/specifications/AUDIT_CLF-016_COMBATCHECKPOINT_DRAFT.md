# SYS-002.D.13.7 — CLF-016
## Audit technique 01 — `CombatCheckpoint`

**Version :** audit 0.3\
**Date :** 18 décembre 2026\
**Statut :** `owner_decisions_approved; schema_coherence_review_pending`  
**Structure contractuelle CLF-016-R01 à R07 :** `approved`  
**Schéma `CombatCheckpoint` :** `approved_decisions_integrated_pending_coherence_review`  
**Implémentation :** `not_started`  
**Tests :** `not_executed`

> Ce document audite exclusivement le schéma `CombatCheckpoint` proposé dans `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md`. Les recommandations CP-AUD-001 à CP-AUD-009 et les invariants CP-INV-013 à CP-INV-025 ont été explicitement acceptés par le propriétaire le 16 décembre 2026. Leur intégration documentaire ne vaut pas validation finale du schéma révisé. Elles ne modifient aucun contrat CORE, LIFE, SCHED, MOD ou PAL déjà approuvé.

---

## 1. Objectif de l'audit

Un `CombatCheckpoint` doit permettre de restaurer un combat au même état logique qu'après le dernier commit durable qu'il représente. La vérification ne peut pas se limiter à l'intégrité binaire du payload : elle doit aussi établir la cohérence entre l'état restauré, la position du journal, les opérations en attente, les réactions admises, les décisions RNG, les commandes d'entrée et les versions déterministes.

Deux propriétés doivent être vérifiées séparément :

1. **Intégrité structurelle :** le manifeste et les données du checkpoint n'ont pas été altérés.
2. **Cohérence sémantique :** les données représentent exactement l'état logique atteint après la frontière de commit déclarée, sans perte, duplication ni réexécution d'un fait déjà validé.

Le checkpoint reste une projection de restauration. Le `DomainEventLog` et les enregistrements transactionnels demeurent les autorités des faits et commits durables.

## 2. Références normatives utilisées

L'audit préserve notamment :

- `CORE-008` : événements de domaine immuables et traces diagnostiques séparées ;
- `CORE-010` : identifiants et ordre d'exécution déterministes ;
- `CORE-011` : échéances invalidables par génération ;
- `CORE-012` : configuration figée pour le combat ;
- `LIFE-001` à `LIFE-016` : états, compteurs, engagement, annulation partielle et versionnement des actions ;
- `SCHED-001` à `SCHED-018` : horloge logique, phases, ordre total, causalité et RNG déterministe par identité de décision ;
- `MOD-002`, `MOD-007`, `MOD-008`, `MOD-010`, `MOD-013` à `MOD-024` : agrégation des modificateurs, snapshots offensifs, instances d'effets, générations, ticks et persistance ;
- `PAL-003` et `PAL-004` : progression d'attaque individuelle des Pals et actions/impacts/RNG déterministes.

Les contrats SCHED établissent notamment un ordre de phases et d'opérations, une clôture réactive locale après chaque impact, une AoE atomique, et un RNG `KEYED_DETERMINISTIC_RNG` fondé sur une clé stable comprenant la graine, la version RNG, l'action, l'impact éventuel, l'événement déclencheur, le type de décision, son ordinal et la cible éventuelle.

## 3. Verdict synthétique

Le schéma 0.2 a intégré les neuf recommandations du 16 décembre 2026. Sa représentation binaire des phases ne conservait toutefois pas les trois états prévus par CP-AUD-005. La révision 0.3 corrige ce point et intègre le curseur initial approuvé le 18 décembre dans [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md). La revue de cohérence des autres champs et de leurs contrats producteurs reste ouverte.

1. l'identité de l'instance et la référence aux entrées initiales immuables ;
2. la définition exacte de la frontière de commit et du préfixe du journal ;
3. l'exhaustivité du snapshot d'état, notamment les snapshots offensifs et les échéances d'effets ;
4. la reprise exacte du Scheduler et de sa file causale ;
5. la persistance des décisions RNG et du curseur des commandes externes ;
6. le versionnement déterministe et la portée de l'empreinte d'intégrité.

Aucune technologie de stockage, base de données, bibliothèque de hachage ou stratégie physique de sérialisation n'est choisie par cet audit.

---

## 4. Audit détaillé des champs

### CP-AUD-001 — Identité `CombatId` / `CombatInstanceId`

**Constat :** le GDD D.13.1 identifie déjà `CombatId` comme l'identifiant de l'instance de combat. Le schéma CLF-016 l'utilise comme clé de corrélation des checkpoints, records d'abandon et résultats.

**Risque :** introduire en plus un `CombatInstanceId` sans sémantique distincte créerait deux clés concurrentes pour la même instance, avec un risque de références croisées incohérentes.

**Recommandation :** conserver `CombatId` comme identifiant unique de l'instance runtime et ne pas ajouter `CombatInstanceId` comme alias. Si un futur besoin exige d'identifier une rencontre persistante, une tentative de campagne ou une demande de lancement, créer un identifiant distinct avec une sémantique propre (par exemple `EncounterId` ou `BattleAttemptId`), sans remplacer `CombatId`.

**Statut :** `accepted_and_integrated`.

### CP-AUD-002 — Référence aux entrées initiales déterministes

**Constat :** le schéma contient les versions et le curseur de commandes, mais ne référence pas explicitement l'ensemble immuable des entrées initiales du combat. Or `SCHED-018` définit la reproductibilité à partir de l'état initial, de la configuration, de la graine RNG, des versions et de la séquence de commandes externes.

**Risque :** un rejeu complet pourrait devenir impossible ou diverger si la graine, l'état initial, les opérations initiales ou la séquence de commandes ne sont pas retrouvables exactement.

**Recommandation :** ajouter une référence immuable `DeterministicInputReference` vers un enregistrement de genèse du combat, créé avant l'exécution et conservé pendant toute la période de récupération. Cet enregistrement doit identifier et vérifier au minimum :

- l'état initial des acteurs et effets ;
- les opérations initiales programmées ;
- la graine du combat ;
- la configuration figée et son empreinte ;
- les versions de règles, RNG et ordre d'événements ;
- le flux immuable des commandes externes, s'il existe.

Le checkpoint ne duplique pas ces données : il référence l'enregistrement et son empreinte. Les données référencées doivent rester disponibles et vérifiables tant qu'une récupération ou un rejeu est autorisé.

**Statut :** `accepted_and_integrated`.

### CP-AUD-003 — Frontière de commit et position du journal

**Constat :** `CaptureBoundary` contient un `LastDurableTransactionId` optionnel et un `LastDurableEventOrdinal` / `LastDurableEventHash` obligatoires. Cela ne définit pas explicitement le cas d'un checkpoint de genèse sans événement, ni la position de commit lorsque plusieurs transactions techniques ne produisent pas chacune un événement de domaine.

Le GDD utilise `CombatEvent.ExecutionOrdinal` pour l'ordre des événements. Le schéma emploie `EventOrdinal` sans déclarer explicitement s'il s'agit du même ordinal.

**Risques :**

- impossibilité de représenter proprement une frontière initiale vide sans valeur sentinelle ;
- ambiguïté entre ordinal d'événement et ordre de commit transactionnel ;
- incapacité à démontrer précisément quel commit est inclus dans l'état capturé ;
- risque de réexécuter une transaction déjà committée ou de sauter une transaction.

**Recommandation :** remplacer la frontière actuelle par une structure discriminée, sans ordinal sentinelle :

```text
CaptureBoundary
├── BoundaryKind: GENESIS | POST_COMMIT
├── LastDurableTransactionId: Optional<OpaqueId>
├── LastDurableCommitSequence: Optional<CommitSequence>
└── JournalPosition: JournalPosition
    ├── PositionKind: EMPTY | EVENT_PREFIX
    ├── LastEventExecutionOrdinal: Optional<ExecutionOrdinal>
    └── LastEventHash: Optional<HashDigest>
```

Règles proposées :

- `GENESIS` implique l'absence de transaction et de préfixe d'événement ;
- `POST_COMMIT` exige une identité de transaction et une position de commit vérifiable ;
- `EMPTY` implique l'absence d'ordinal et d'empreinte d'événement ;
- `EVENT_PREFIX` exige les deux ;
- `EventOrdinal` est un alias normatif de `CombatEvent.ExecutionOrdinal`, et ne constitue pas un second compteur ;
- `LastDurableCommitSequence` ordonne les commits techniques par `CombatId` si cette séquence est retenue par le registre de commits ; son allocation et son autorité doivent être spécifiées dans le contrat de persistance.

La frontière de capture doit lier atomiquement le snapshot d'état, le commit durable et la position correspondante du journal. Un hash de checkpoint valide ne suffit pas, à lui seul, à démontrer cette liaison si le manifeste ne lie pas explicitement ces éléments.

**Statut :** `accepted_and_integrated`.

### CP-AUD-004 — Exhaustivité et source de vérité de `CombatStateSnapshot`

**Constat :** les collections prévues couvrent acteurs, actions, opérations, ressources, cooldowns, effets, boucliers et extensions. Toutefois, certains états nécessaires à la reprise ne sont pas explicitement représentés ou leur mode de reconstruction n'est pas défini.

**Lacunes identifiées :**

1. **Snapshots offensifs :** `ActionStateSnapshot` peut référencer `OffensiveSnapshotId`, mais aucune collection ni règle de résolution des snapshots offensifs immuables n'est définie dans `CombatStateSnapshot`. Une action déjà engagée doit continuer à utiliser son snapshot, sans recalcul rétroactif (`MOD-010`, `MOD-023`).
2. **Progression des attaques Pal :** le snapshot doit préserver l'état de cadence individuel de chaque Pal, notamment la progression conservée lors d'un changement d'APS (`PAL-003`).
3. **Effets périodiques :** l'état d'effet doit préserver la phase et la prochaine échéance de tick, ou une donnée équivalente permettant de la reconstruire exactement (`MOD-018`).
4. **Générations :** les générations actives des effets et cooldowns doivent être présentes et cohérentes avec les échéances encore en file (`CORE-011`, `MOD-017`).
5. **État des actions :** les états, compteurs d'opérations, relations parent/enfant, références de snapshots, décisions de ciblage capturées et identifiants de configuration doivent être restaurables sans inférence.
6. **État des opérations :** les opérations non terminales doivent conserver leur identité, origine, échéance, phase, génération, préconditions, état d'exécution et raison d'annulation éventuelle.
7. **Acteurs et ressources :** tous les acteurs encore référencés par une action, opération, relation de propriété, effet ou réaction en attente doivent être représentés, y compris les tombstones nécessaires ; les ressources et cooldowns doivent être associés sans ambiguïté à leur acteur et à leur définition.
8. **Boucliers :** capacité restante, priorité d'absorption, ordre d'application, échéance, génération et état de cycle de vie doivent être conservés (`DMG-013` à `DMG-015`).

**Recommandation :** définir `CombatStateSnapshot` comme la fermeture transitive de tous les objets runtime nécessaires à l'exécution future, et non comme une simple liste des objets actifs visibles. Chaque référence obligatoire doit résoudre vers un objet immuable durable ou un objet inclus dans le snapshot.

Pour les statistiques dérivées, éviter deux sources de vérité : conserver les contributions et révisions autoritatives puis reconstruire les agrégats de façon déterministe, avec vérification de leur empreinte ; les snapshots offensifs déjà engagés restent, eux, immuables et doivent être préservés comme données ou références durables.

`DomainExtensionState` ne doit pas devenir un conteneur opaque : chaque extension doit déclarer un type, une version de schéma, un codec déterministe et des règles de restauration. Une extension inconnue ou non compatible invalide le checkpoint, sauf migration explicitement autorisée.

**Statut :** `accepted_and_integrated`.

### CP-AUD-005 — Scheduler et curseur de reprise

**Constat :** `SchedulerSnapshot` contient l'horloge, la phase, un curseur, les opérations en attente, les générations et les compteurs déterministes. Il ne définit pas le sens exact du curseur ni l'état de la clôture réactive locale.

**Lacunes identifiées :**

- absence explicite de `CurrentReactionChainId` alors que le `CombatClock` du GDD le prévoit ;
- sémantique indéfinie de `PhaseCursor` : prochaine opération, dernière opération committée ou phase clôturée ;
- ordre des `PendingOperationRef` non relié explicitement à la clé totale `ScheduledOperationOrderKey` ;
- chevauchement potentiel entre `SchedulerSnapshot.PendingOperations` et `CausalQueueSnapshot.PendingCausalOperations` ;
- absence de règle sur les identifiants présents dans plusieurs files ;
- portée indéfinie de `DeterministicSequenceCounters`.

**Recommandation :**

1. définir le curseur comme un point de reprise non ambigu : timestamp logique courant, phase courante, état de phase (`NOT_STARTED`, `IN_PROGRESS`, `CLOSED`) et position immédiatement après le dernier travail durablement committé ;
2. inclure `CurrentReactionChainId` et préserver la file locale des réactions immédiates admises mais non résolues ;
3. définir `PendingOperations` comme la file des opérations planifiées ordinaires/différées et `PendingCausalOperations` comme la file des réactions immédiates admises ; ces deux files sont disjointes au niveau des identifiants d'opération ;
4. préserver l'ordre canonique de chaque file selon les contrats SCHED et vérifier que chaque référence pointe vers un état d'opération existant ;
5. préserver les générations nécessaires pour invalider les anciennes échéances ; les entrées physiques déjà obsolètes peuvent être omises si leur absence ne modifie ni les compteurs ni l'ordre futur ;
6. définir les compteurs comme l'ensemble des séquences déterministes dont la prochaine valeur ne peut pas être reconstruite sans ambiguïté depuis les données durables (actions, opérations, événements, effets, composants et autres espaces effectivement séquencés).

Le checkpoint ne peut être capturé au milieu d'une transaction d'impact ou d'une AoE. Il peut en revanche être capturé après le commit complet d'un impact, alors qu'une réaction immédiate admise attend encore sa résolution : dans ce cas, le curseur et la file causale doivent permettre de reprendre exactement avant la prochaine opération indépendante.

**Statut :** `accepted_and_integrated`.

**Complément du 18 décembre 2026.** [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) fixe `LogicalTimeUs` à l’origine logique du combat, `CurrentPhase` à `EXPIRE_EFFECTS` (phase 0), `PhaseState` à `NOT_STARTED` et `PhaseStepOrdinal` à `0` pour GENESIS. `CurrentReactionChainId` est absent et `PendingImmediateReactions` vaut explicitement `[]`. La file ordinaire conserve toutes les opérations en attente dans l’ordre canonique. `NextOperationId` pointe vers la première opération indépendante échue et admissible à cet instant dans cette phase, ou reste absent. Aucune conversion automatique de l’ancien `OPEN` ni aucune réinitialisation de la chaîne à `POST_COMMIT` n’est autorisée par cet arbitrage.

### CP-AUD-006 — Décisions RNG : registre durable et rattachement transactionnel

**Constat :** `CommittedRandomDecisionRef` contient `DecisionId`, `DecisionKey`, `ResultReference` et `CommittingEventOrdinal`. Le rattachement à un ordinal d'événement est insuffisant pour prouver quel commit a consommé la décision : une transaction peut produire plusieurs événements, et l'événement n'est pas l'identité de la transaction.

Par ailleurs, `SCHED-017` sépare `DomainEventLog` et `ResolutionTrace`. Une trace diagnostique ne peut donc pas être la seule source durable d'une décision RNG déjà consommée.

**Recommandation :**

- rattacher chaque décision committée à `CommittingTransactionId` et à la position de commit correspondante, plutôt qu'à un seul `CommittingEventOrdinal` ;
- conserver le résultat dans un registre de décisions RNG durable, validé atomiquement avec la transaction qui le consomme ; `ResolutionTrace` peut en être une projection diagnostique, jamais l'autorité ;
- préserver la clé complète de décision stable et la référence vérifiable du résultat ; la graine et les versions sont obtenues via l'enregistrement de genèse et le `VersionEnvelope` ;
- remplacer, si nécessaire, la liste complète non bornée de toutes les décisions par un curseur et un engagement d'intégrité du registre ; les actions/opérations encore en attente conservent leurs propres références `DecisionId` lorsqu'un résultat déjà committé leur est nécessaire ; le registre durable reste consultable pour l'audit et la vérification.

Aucun état de générateur global séquentiel n'est requis par `KEYED_DETERMINISTIC_RNG`. La clé stable et la version de l'algorithme sont essentielles ; un résultat déjà committé ne peut toutefois pas être remplacé par un nouveau résultat lors de la reprise.

**Statut :** `accepted_and_integrated`.

### CP-AUD-007 — Curseur des commandes externes

**Constat :** `InputCommandCursor` ne contient que le dernier ordinal appliqué et un identifiant de commande optionnel. Il ne référence pas le flux immuable de commandes ni son intégrité.

**Risque :** une commande acceptée mais non encore appliquée pourrait être perdue ou appliquée deux fois après restauration si la source de commandes n'est pas durablement identifiable.

**Recommandation :** ajouter une référence au `CommandStreamId` et à son empreinte/position vérifiable. Le curseur doit distinguer :

- les commandes durablement acceptées dans le flux ;
- les commandes déjà appliquées à l'état représenté par le checkpoint ;
- les commandes acceptées mais restant à appliquer après reprise.

`LastAppliedCommandOrdinal` doit être optionnel pour représenter l'absence de commande appliquée, sans valeur sentinelle. Si ordinal, identifiant et empreinte de dernière commande sont tous présents, ils doivent désigner le même enregistrement. Les commandes acceptées mais non appliquées restent dans le flux durable et sont rejouées selon leur ordre logique, pas selon leur heure d'arrivée système.

**Statut :** `accepted_and_integrated`.

### CP-AUD-008 — Versionnement déterministe

**Constat :** `VersionEnvelope` comprend les versions moteur, schéma, mode, règles, configuration et RNG. `SCHED-018` référence également une `EventOrderingPolicyVersion`, absente du schéma actuel.

**Recommandation :** ajouter explicitement `EventOrderingPolicyVersion`. Clarifier également que `SchemaVersion` désigne la version du schéma de checkpoint ou du contrat de données concerné, et non la version du ruleset. `CanonicalizationVersion` reste dans le manifeste d'intégrité, car elle gouverne la représentation canonique du contenu haché.

Toute version nécessaire à la restauration/relecture doit être présente ou résolue via une référence immuable vérifiable. Aucune mise à jour silencieuse vers la version courante n'est autorisée. Une compatibilité ou migration ne peut être appliquée que par une politique versionnée et explicitement admise.

**Statut :** `accepted_and_integrated`.

### CP-AUD-009 — Manifeste d'intégrité et référence de payload

**Constat :** `ContentHash` et `PayloadReference` sont présents, mais la portée du hash et la relation entre données inline et payload externe ne sont pas spécifiées.

**Recommandation :** définir que l'empreinte couvre une représentation canonique versionnée de l'identité du checkpoint, de sa frontière de capture, de son `VersionEnvelope` et de l'intégralité du contenu logique du snapshot. Le champ `ContentHash` lui-même est exclu du calcul afin d'éviter une référence circulaire. Le manifeste doit identifier l'algorithme et la canonicalisation utilisés.

La représentation physique doit être non ambiguë : données inline ou payload externe durable, sans deux copies faisant autorité. Si `PayloadReference` est utilisé, le contenu référencé doit être immuable, disponible et vérifiable avant publication du checkpoint. La publication (`CheckpointPublish`) ne rend le checkpoint utilisable qu'après durabilité du payload, du manifeste, de la frontière et de leurs empreintes.

La validation de l'empreinte du checkpoint et celle du préfixe du journal sont deux contrôles distincts ; leur cohérence doit être liée par la frontière de commit déclarée.

**Statut :** `accepted_and_integrated`. L'algorithme cryptographique et la canonicalisation exacte restent hors périmètre de cette décision.

---

## 5. Structure logique consolidée de `CombatCheckpoint` draft 0.3

Cette vue reprend le [schéma de données 1.4, §3.2](SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md). La représentation de `PhaseState` intègre IS-DEC-010. Les conditions de présence à GENESIS sont précisées sous CP-AUD-005 et dans le schéma principal.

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

Les décisions `CP-DEC-01` à `CP-DEC-08` et `IS-DEC-010` sont intégrées dans leur périmètre. La revue globale du schéma 0.3 reste requise.

## 6. Invariants de checkpoint approuvés

Les invariants `CP-INV-001` à `CP-INV-012` du draft initial sont conservés dans leur intention. Les invariants complémentaires ci-dessous ont été explicitement approuvés par le propriétaire :

| ID | Invariant complémentaire approuvé |
|---|---|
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

---

## 7. Arbitrage propriétaire — décisions approuvées

Le propriétaire a explicitement répondu le 16 décembre 2026 : « Je valide les décisions. » Les huit décisions ont été acceptées sans réserve.

| ID | Décision | Statut |
|---|---|---|
| `CP-DEC-01` | `CombatId` est l'identifiant unique de l'instance runtime ; aucun `CombatInstanceId` alias. | `approved` |
| `CP-DEC-02` | Référence immuable aux entrées déterministes initiales, dont la graine, l'état initial, la configuration, les opérations initiales et le flux de commandes. | `approved` |
| `CP-DEC-03` | `CommitSequence` distinct de l'ordinal d'événement ; frontières `GENESIS` / `POST_COMMIT` et positions `EMPTY` / `EVENT_PREFIX` explicites. | `approved` |
| `CP-DEC-04` | Snapshots offensifs immuables, progression Pal et phases de ticks préservés ; statistiques dérivées reconstruites depuis les contributions versionnées. | `approved` |
| `CP-DEC-05` | Opérations programmées et réactions immédiates admises séparées ; `CurrentReactionChainId` et curseur de phase reprenable préservés. | `approved` |
| `CP-DEC-06` | Registre durable de décisions RNG lié aux transactions ; curseur d'intégrité dans le checkpoint, sans duplication d'historique non borné. | `approved` |
| `CP-DEC-07` | Flux durable de commandes référencé ; commandes acceptées et appliquées distinguées. | `approved` |
| `CP-DEC-08` | `EventOrderingPolicyVersion` inclus ; portée du hash et représentation inline/externe définies. | `approved` |

Les invariants `CP-INV-013` à `CP-INV-025` sont également approuvés et intégrés dans le schéma draft 0.2.

## 8. Statut après arbitrage et intégration

| Élément | Statut |
|---|---|
| Structure contractuelle `CLF-016-R01` à `R07` | `approved` |
| Modèle B et séparation `ABORTED` / `CombatOutcome` | `approved` |
| Décisions transactionnelles TX-01 à TX-05 | `approved` |
| Décisions `CP-DEC-01` à `CP-DEC-08` | `approved` |
| Invariants `CP-INV-013` à `CP-INV-025` | `approved` |
| Recommandations `CP-AUD-001` à `CP-AUD-009` | `accepted_and_integrated` |
| [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) | `approved` pour les états de phase et le curseur GENESIS |
| Schéma `CombatCheckpoint` draft 0.3 | `pending_coherence_review` |
| Autres schémas | Voir le [tableau de suivi CLF-016](../README.md) |
| Contrat global CLF-016 | `pending_validation` |
| Implémentation | `not_started` |
| Tests | `not_executed` |
| Publication GitHub | Branche de travail CLF-016 uniquement |

La décision propriétaire n'approuve ni la technologie de stockage, ni l'algorithme cryptographique concret, ni la matrice de compatibilité, ni la cadence de checkpoint. Ces éléments restent explicitement ouverts.

- `DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md`

## 9. Sources documentaires

- `gdd__chapitres__13_shared_combat_engine_contrats_transversaux.md`
- `gdd__annexes__SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md`
- `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md`
- `SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md`
- `DECISION_SYS-002.D.13.7_CLF-016_FRONTIERES_TRANSACTIONNELLES_APPROUVEES.md`
- `DECISION_SYS-002.D.13.7_CLF-016_STRUCTURE_7_CLAUSES_APPROVED.md`