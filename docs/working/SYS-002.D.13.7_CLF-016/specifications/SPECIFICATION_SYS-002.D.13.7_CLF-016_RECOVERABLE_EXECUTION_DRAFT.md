# SYS-002.D.13.7 — CLF-016
## Recoverable Execution, cohérence transactionnelle et abandon technique

**Version du document :** draft 0.34\
**Date :** 29 décembre 2026\
**Référentiel de travail :** SYS-002 GDD v1.3.0 + décisions complémentaires de staging  
**Statut :** `draft_under_review` · structure R01–R07 approuvée  
**Contrat global CLF-016 :** `pending_validation`  
**Implémentation :** `not_started`  
**Tests :** `not_executed`

> Ce document formalise les décisions déjà approuvées et propose les clauses normatives détaillées de CLF-016. Les clauses formulées avec « DOIT » sont des exigences proposées pour ratification ; elles ne deviennent pas ratifiées par leur seule présence dans ce brouillon. Aucune implémentation ni exécution de test n'est autorisée par ce document.

---

## 1. Objet et périmètre

`CLF-016` définit le comportement du moteur lorsqu'une `CombatInstance` subit une interruption technique, doit restaurer son état, reprendre une exécution interrompue ou être déclarée irrécupérable.

Le contrat couvre :

1. la séparation entre cycle de vie métier et disponibilité technique de l'exécution ;
2. la distinction entre `ABORTED` et tout résultat de gameplay ;
3. les unités transactionnelles durables et leur idempotence ;
4. l'exclusion des écritures concurrentes ou obsolètes ;
5. l'intégrité des checkpoints, du journal et des décisions RNG ;
6. les stratégies de restauration et de rejeu ;
7. la récupération pendant `FINALIZING` ;
8. la création d'un enregistrement technique d'abandon ;
9. les frontières avec les récompenses, la progression et les effets externes.

### 1.1 Hors périmètre

CLF-016 ne définit pas :

- les résultats normaux propres à chaque mode de combat ;
- les conditions de victoire, défaite ou égalité déjà attribuées aux contrats de mode ;
- les politiques économiques de remboursement, de consommables, de tentatives ou de compensation après incident ;
- la politique de déconnexion, de forfait, d'abandon volontaire ou de timeout d'un mode ;
- la technologie de base de données, de stockage, de queue ou d'orchestration ;
- l'algorithme cryptographique final et les formats binaires de sérialisation.

Un événement externe tel qu'un forfait ou un abandon volontaire ne doit pas être assimilé automatiquement à une panne technique. Son traitement dépend du mode concerné.

## 2. Décisions propriétaire intégrées

Les décisions suivantes sont acquises et ne sont pas rouvertes par le présent audit :

| Référence | Décision | Statut |
|---|---|---|
| `CLF-016-DEC-MODEL-B` | Recoverable Execution : interruption, vérification, restauration si cohérence démontrée, sinon `ABORTED` | `approved` |
| `CLF-016-DEC-ABORTED` | `ABORTED` appartient à `CombatLifecycleStatus`, jamais à `CombatOutcome` ; aucun `CombatResult` en cas d'abandon | `approved` |
| `CLF-016-DEC-TX-01` | Frontières transactionnelles distinctes | `approved` |
| `CLF-016-DEC-TX-02` | Fallback checkpoint antérieur puis rejeu complet vérifiable | `approved` |
| `CLF-016-DEC-TX-03` | Un seul écrivain logique par `CombatId`, par mono-écrivain ou fencing | `approved` |
| `CLF-016-DEC-TX-04` | Admission causale atomique avec l'opération déclenchante | `approved` |
| `CLF-016-DEC-TX-05` | `FinalizationCandidate` non publiable avant le commit final | `approved` |

Les huit décisions `CP-DEC-01` à `CP-DEC-08` relatives au schéma `CombatCheckpoint` sont approuvées et intégrées. Les huit décisions `ABR-DEC-01` à `ABR-DEC-08` relatives à `CombatAbortRecord` ont été explicitement approuvées sans réserve le 16 décembre 2026 ; elles sont intégrées dans `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md` (draft 0.4). Les deux schémas restent soumis à leur revue de cohérence post-intégration.

## 3. Modèle de statut

### 3.1 Cycle de vie métier de `CombatInstance`

Le cycle de vie métier reste distinct de l'état technique de l'exécution :

```text
CombatLifecycleStatus
├── PREPARING
├── RUNNING
├── END_PENDING
├── FINALIZING
├── FINALIZED
└── ABORTED
```

`FINALIZED` et `ABORTED` sont terminaux et mutuellement exclusifs.

- `FINALIZED` signifie qu'un résultat de combat a été validé par le commit terminal.
- `ABORTED` signifie que l'instance n'a pas pu être menée à un résultat de gameplay cohérent.
- Une instance `ABORTED` ne peut pas être reprise sous le même `CombatId`.
- Une instance `FINALIZED` ne doit jamais être rejouée comme un combat actif.

Le traitement exact d'un échec de validation avant l'entrée en `RUNNING` demeure un point ouvert : il doit être distingué d'un incident de récupération d'une instance ayant commencé son exécution.

### 3.2 Disponibilité technique

```text
ExecutionAvailability
├── EXECUTING
├── INTERRUPTED
└── RECOVERING
```

Cette propriété technique ne constitue ni un résultat de combat ni un état de vie d'acteur.

Transitions proposées :

```text
EXECUTING → INTERRUPTED → RECOVERING → EXECUTING
                               └──────→ CombatLifecycleStatus = ABORTED
```

L'interruption temporaire ne modifie pas à elle seule `CombatLifecycleStatus`. La transition vers `ABORTED` n'est autorisée qu'après constat qu'aucune voie de restauration complète et vérifiable ne subsiste.

**Précision approuvée — [IS-DEC-025](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-025_CAPACITY_FAILURE_LIFECYCLE_APPROVED.md).** Pour les quatre séquences d'IS-DEC-024, après admission, l'épuisement seul n'interrompt pas les transitions légales sans allocation. Un dépassement de capacité d'une transition obligatoire entraîne son rejet atomique et l'interruption technique, sans modification du statut métier. La reprise et l'abandon suivent les conditions spécifiques ci-dessous.

Après un état terminal (`FINALIZED` ou `ABORTED`), `ExecutionAvailability` n'est plus un état d'exécution actif ; le statut métier terminal prévaut.

### 3.3 Séparation du résultat

- `ABORTED` est retiré de `OutcomeKind` et de `CombatOutcome`.
- Une instance `ABORTED` ne possède aucun `CombatResult` de gameplay.
- `ABORTED` ne publie aucun `COMBAT_FINALIZED`.
- Un `CombatAbortRecord` conserve les informations de l'incident dans un registre technique séparé.
- `CombatAbortRecord` n'est pas un événement de domaine et ne réécrit pas le `DomainEventLog`.
- Aucun résultat normal, règlement de victoire, récompense ou changement de progression ne peut être déduit du seul statut `ABORTED`.

## 4. Clauses contractuelles — structure approuvée, contenu détaillé en audit

Le propriétaire a explicitement approuvé le 16 décembre 2026 la structure en sept clauses `CLF-016-R01` à `CLF-016-R07`, leurs identifiants et leurs domaines respectifs. Cette décision approuve l'architecture documentaire et la répartition des responsabilités contractuelles.

**Limite normative :** cette approbation ne vaut pas ratification automatique de chaque exigence détaillée formulée ci-dessous. Le contenu normatif de chaque clause reste soumis à audit détaillé et à validation explicite avant que le contrat global CLF-016 puisse être déclaré `functionally_specified`.

### `CLF-016-R01` — Séparation de l'exécution technique et du cycle de vie métier

1. Une interruption temporaire DOIT être représentée par `ExecutionAvailability = INTERRUPTED`, sans créer un `CombatOutcome`.
2. La récupération DOIT utiliser `ExecutionAvailability = RECOVERING` et ne doit pas réinitialiser l'état métier durable.
3. Une récupération réussie DOIT rétablir `EXECUTING` à partir du prochain point durable cohérent.
4. Une interruption ne DOIT jamais être interprétée implicitement comme victoire, défaite ou égalité.
5. La disponibilité technique ne doit pas modifier rétroactivement les événements de domaine déjà validés.

### `CLF-016-R02` — Abandon technique distinct d'un résultat de gameplay

1. `ABORTED` DOIT exister uniquement dans `CombatLifecycleStatus`.
2. `ABORTED` NE DOIT PAS figurer dans `OutcomeKind` ni dans `CombatOutcome`.
3. Une instance `ABORTED` NE DOIT PAS produire de `CombatResult` ni de `COMBAT_FINALIZED`.
4. L'abandon DOIT être associé à un `CombatAbortRecord` distinct du journal de domaine.
5. L'enregistrement d'abandon NE DOIT ni supprimer, ni modifier, ni réordonner les faits de domaine déjà validés.
6. `ABORTED` DOIT être terminal. Toute nouvelle tentative éventuelle crée une nouvelle `CombatInstance` et suit la politique du mode.
7. Aucun règlement de récompense ni changement de progression ne doit être déduit du seul abandon technique.

### `CLF-016-R03` — Atomicité des unités transactionnelles et idempotence

Les frontières transactionnelles sont distinctes :

| Unité | Contenu indivisible |
|---|---|
| `ActionCommit` | validation finale, ressources, cooldowns, effets d'activation, snapshot offensif, identifiants, opérations planifiées et événements d'engagement |
| `SchedulerOperation` | validation de l'opération, résolution, mutations, événements, résultat terminal, RNG consommé, admission causale, files et curseurs |
| `AoEOperation` | ensemble des sous-impacts de toutes les cibles de l'opération AoE, réactions admissibles et état terminal de l'opération |
| `FinalizationStep` | une étape identifiée et durable de la séquence de finalisation |
| `FinalCommit` | `CombatResult`, `COMBAT_FINALIZED`, `FINALIZED` et métadonnées terminales du journal |

Exigences :

1. Chaque unité DOIT être validée intégralement ou ne laisser aucune mutation de domaine partielle durable.
2. Un commit déjà durable DOIT être reconnu à la reprise et ne doit pas être appliqué une seconde fois.
3. Une transaction non validée DOIT être rejouée depuis son début atomique.
4. Une même identité de transaction avec le même contenu canonique DOIT restituer le résultat déjà enregistré.
5. Une même identité de transaction avec un contenu différent DOIT être traitée comme un conflit d'intégrité ; elle ne doit pas être considérée comme une nouvelle opération.
6. Les identifiants de commit et d'opération doivent être déterministes et stables pendant le rejeu.
7. Une action complète ne doit pas être transformée en transaction unique : les impacts antérieurs validés restent acquis conformément à `LIFE-008`.

### `CLF-016-R04` — Écrivain logique unique et admission causale atomique

1. À tout instant, un seul écrivain logique DOIT pouvoir valider des mutations pour un `CombatId` donné.
2. Cette propriété peut être fournie par un mono-écrivain strict ou, si plusieurs workers peuvent être actifs, par un mécanisme de fencing avec jeton monotone.
3. Chaque écriture DOIT vérifier que le worker possède encore l'autorité d'écriture. Un worker obsolète DOIT être incapable de committer après reprise par un worker plus récent.
4. L'opération source DOIT valider dans la même transaction : l'événement déclencheur, l'évaluation d'admissibilité, les identifiants des réactions admises, leurs liens causaux et leur insertion ordonnée dans la file causale.
5. La résolution d'une réaction admise est une opération transactionnelle distincte.
6. Une réaction admise ne doit être ni perdue lors d'une interruption, ni admise ou exécutée deux fois.
7. La chaîne causale déjà admise DOIT conserver sa priorité sur l'opération indépendante suivante, conformément aux contrats de scheduler et de finalisation.

### `CLF-016-R05` — Checkpoints cohérents, journal vérifiable et stratégie de restauration

1. Un checkpoint DOIT être créé uniquement à une frontière transactionnelle durable.
2. Il DOIT référencer le `CombatId`, l'ordinal durable du journal et l'empreinte correspondante.
3. Il DOIT représenter le même état logique que le journal jusqu'à cet ordinal.
4. Un checkpoint invalide DOIT être écarté ; il ne justifie pas à lui seul un abandon si un checkpoint antérieur ou un rejeu complet reste vérifiable.
5. La récupération DOIT examiner les checkpoints du plus récent au plus ancien et retenir le premier checkpoint dont l'intégrité et la cohérence sont démontrées.
6. Si aucun checkpoint n'est utilisable, un rejeu complet depuis les entrées initiales est autorisé uniquement si l'ensemble des entrées, commandes, versions et faits durables nécessaires est complet et vérifiable.
7. Si aucune voie de restauration intégrale n'est démontrable, l'instance DOIT passer à `ABORTED`.
8. Les incompatibilités de moteur, schéma, règles, configuration ou RNG interdisent une reprise, sauf mécanisme de compatibilité/migration explicitement versionné et approuvé.

**IS-DEC-025, portée limitée.** Pour une transition obligatoire bloquée par la capacité, une restauration complète exige en plus une continuation vérifiable permettant cette transition. Un checkpoint valide reste valide. Conserver la frontière durable, évaluer les voies de récupération autorisées et exclure tout retour en arrière visant à récupérer de la capacité. Aucun abandon sur la seule base d'un compteur épuisé.

### `CLF-016-R06` — Finalisation reprenable et commit terminal unique

1. La récupération pendant `FINALIZING` DOIT reprendre la séquence approuvée de `CLF-006` sans la recommencer depuis un état antérieur ni sauter une étape.
2. Chaque étape de finalisation DOIT posséder une identité stable, un état durable et un comportement idempotent.
3. `TerminalStateSnapshot` DOIT être immuable dès sa capture.
4. Le résultat calculé depuis ce snapshot DOIT rester un `FinalizationCandidate` interne jusqu'au commit terminal.
5. `FinalizationCandidate` n'est ni un `CombatResult` publié, ni une source de règlement ou de progression.
6. `FinalCommit` DOIT associer atomiquement le `CombatResult` immuable, l'événement unique `COMBAT_FINALIZED`, le passage à `FINALIZED`, l'ordinal terminal et l'empreinte du journal incluant l'événement terminal.
7. Si le commit final a réussi mais que l'accusé de réception est perdu, la reprise DOIT restituer le résultat existant sans produire un second résultat ni un second événement.
8. Si la finalisation devient irrécupérable avant `FinalCommit`, l'instance peut devenir `ABORTED` et ne produit aucun `CombatResult`.

### `CLF-016-R07` — Traçabilité de l'abandon et isolation des effets externes

1. Un abandon DOIT produire ou mettre à jour un `CombatAbortRecord` corrélé de manière unique au `CombatId`.
2. Ce record DOIT être conservé hors du `DomainEventLog` et ne doit pas être publié comme fait de gameplay.
3. Il DOIT contenir les informations nécessaires pour diagnostiquer l'incident et démontrer le dernier point durable reconnu.
4. Les systèmes externes ne doivent être sollicités qu'après validation durable de l'unité de domaine qui les autorise.
5. Les demandes de récompense DOIVENT provenir d'un `CombatResult` `FINALIZED` et respecter l'idempotence de `CLF-008`.
6. Les diagnostics peuvent être incomplets sans modifier le résultat du combat ; ils ne doivent jamais influencer le RNG ni l'ordre de domaine.
7. Les coûts, consommables, tentatives et compensations après `ABORTED` restent régis par des politiques externes explicitement définies ; aucun remboursement ou débit implicite n'est ajouté par CLF-016.

## 5. Frontières transactionnelles détaillées

### 5.1 Transaction `ActionCommit`

Le passage `REQUESTED → COMMITTED` est atomique conformément à `LIFE-004`.

Le commit comprend :

1. validation finale de l'éligibilité sur l'état courant ;
2. consommation des ressources ;
3. engagement des cooldowns applicables ;
4. application des effets d'activation ;
5. capture du snapshot offensif après les effets d'activation (`LIFE-007`, `MOD-010`) ;
6. attribution des identifiants déterministes requis ;
7. création et insertion des opérations planifiées ;
8. écriture des événements d'engagement et du `ActionCommitRecord`.

**Crash avant commit :** aucune ressource, aucun cooldown, aucun effet d'activation et aucune opération planifiée ne subsistent comme faits durables de ce commit. La demande peut être réévaluée conformément aux règles de décision.

**Crash après commit, accusé de réception perdu :** le système retrouve le même `CommitId`/`ActionId`, retourne le commit existant et ne consomme rien à nouveau.

**[IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) — preuve de SCHED-006 à la reprise.** La limite d’une activation ordinaire par acteur et par instant logique est déjà approuvée. Identifier chaque succès par le combat, l’acteur exécutant, `CommittedAtUs`, `CommitId` et `ActionId`. Chaque Pal autonome est un acteur distinct. Vérifier la nature et l’origine de l’action selon sa définition figée. Une sélection, un rejet ou une tentative non validée ne consomme rien. Les combos enfants, réactions déclenchées et impacts n’utilisent pas cette autorisation. Reconnaître d’abord le rejeu vérifié et restituer le résultat existant. Pour un nouvel engagement, vérifier atomiquement l’éligibilité, la limite, le résultat et le curseur. Le second engagement ordinaire distinct au même instant ne peut aboutir et ne consomme ni coût, ni cooldown, ni ordinal d’engagement. Une annulation ultérieure ne supprime pas le succès initial. Préserver les preuves originales à la même frontière durable, avec couverture suffisante pour démontrer l’absence de succès. Si les enregistrements existants ne permettent pas cette preuve, conserver la preuve minimale atomiquement. Écarter un candidat invérifiable selon le repli existant. Aucun nouveau découpage transactionnel ou champ physique n’est imposé.

**[IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md) — ordre relatif en phase 1.** En 1B, pour les vérifications indépendantes à échéance et sous-phase identiques, appliquer l’ordre des catégories automatiques approuvées : compétence de classe, compétence active équipée, attaque normale du personnage, attaque normale autonome du Pal. Utiliser la politique figée et la clé d’ordre existante. En 1C, traiter les demandes effectivement sélectionnées selon cet ordre relatif vérifié, conserver les résultats sans sélection ou rejet ainsi que le préfixe terminé, et contrôler l’éligibilité sur l’état courant à chaque engagement. La reprise conserve les décisions durables, traite la chaîne causale déjà admise avant la prochaine opération indépendante et respecte SCHED-006. Un rejeu vérifié retrouve le résultat original ; aucun substitut ni réouverture de 1B. Aucun découpage transactionnel, priorité des autres catégories, liaison des producteurs ou champ physique nouveau n’est approuvé.

**[IS-DEC-034](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md) — preuve des vérifications d’activation.** En 1B, avant tout classement, lier chaque vérification indépendante couverte à un seul exécutant, une seule catégorie et son contexte producteur d'origine exact sous la politique figée : définition ou ensemble de candidats, occurrence source, canal et génération selon le cas. Dériver `ActionPriority` même lorsque la sélection est vide ; vérifier les références existantes et ne créer ni racine ni action fictive. Le Pal est son propre exécutant. Une séparation de producteur mixte exige une règle figée déterminant l'appartenance complète et l'ordre de création avant allocation, préservant éligibilité, choix exclusifs, limites de sélection, dépendances et RNG. Chaque vérification réelle a son identité et son ordinal existants ; compter une fois chaque vérification achevée, même vide, et zéro pour l'évaluation pure. Sinon laisser le producteur non résolu ; ne jamais scinder ni renuméroter à la reprise.

Si plusieurs demandes de même catégorie sont déjà permises, lier chaque contenu sélectionné à sa vérification et à sa position producteur originale, unique et déterministe indépendamment de l'ordre contrôlé (occurrence unique pour le singleton). Respecter l'ordre croissant des positions avec leurs lacunes, puis l'ordre vérifié des vérifications 1B entre groupes, sans nouveau compteur ni classement par identifiant ou ordinal d'engagement. À la frontière durable, couvrir toutes les vérifications terminées et leurs résultats, y compris sans sélection ; distinguer les opérations en attente, périmées et annulées. À l'entrée en 1C couvrir toutes les demandes sélectionnées, y compris la séquence vide. Vérifier la séquence d'origine, le préfixe traité, ses résultats et le suffixe restant à chaque reprise. Réutiliser la preuve complète vérifiée ou conserver atomiquement les faits manquants ; appliquer le mécanisme de repli existant si la preuve est manquante, dupliquée, supplémentaire, substituée ou réordonnée. Ne pas rouvrir 1B, répéter un tirage ni recréer une demande rejetée. Respecter la clôture causale, la réévaluation sur l'état courant, SCHED-006 par exécutant et instant, et la réutilisation du résultat durable lors du rejeu vérifié.

Cette décision ne choisit aucun producteur concret, priorité de compétence ou de slot, droit de sélection, clé RNG, champ physique, frontière transactionnelle, cadence, commande, migration ou disposition terminale. `PAL_SKILL` et les producteurs non couverts restent ouverts. GENESIS demeure strictement pré-exécution.

**[IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) — liaisons des producteurs avant allocation.** Pour chaque vérification indépendante couverte en 1B, résoudre dans le combat et la configuration figée l'exécutant candidat et son occurrence productrice d'origine : attribution effective de classe et définition ou ensemble de candidats applicable, occurrence équipée ou ensemble participant complet d'une vérification groupée existante (slot ou discriminant équivalent si nécessaire), échéance d'ouverture ou ultérieure du calendrier d'attaque normale du personnage et son canal, ou acteur Pal déployé, calendrier individuel, cycle local, canal et échéance originale. Conserver séparément le lien du propriétaire. Identifier l'émission lorsqu'elle peut se répéter. Ne jamais reconstruire l'ensemble original à partir des seuls candidats actuellement admissibles. Conserver le nombre réel de vérifications.

Résoudre la source, le corps d'opération et l'instant applicable selon IS-DEC-016. Pour chaque échéance remplaçable, comparer la génération capturée à celle du producteur et du canal faisant autorité selon IS-DEC-017. Vérifier séparément les dépendances de disponibilité. Ne partager une génération entre disponibilité et activation que si le contrat figé déclare ce même périmètre d'invalidation. Pour une échéance Pal, vérifier `PalActorId`, `AttackCycleId`, `ScheduleGeneration` et le lien applicable. Si ce lien désigne directement la vérification d'activation, vérifier le même corps une seule fois. S'il désigne une opération de disponibilité distincte dans une mécanique spécifique explicitement configurée, exiger une preuve distincte la reliant à la vérification résultante. IS-DEC-037 précise le lien direct pour les attaques normales Pal standards. Une absence de lien exige un état de planification compatible et une preuve indépendante suffisante de toute vérification réelle. Aucun travail, appartenance à la file ou pas supplémentaire implicite. Une échéance prouvée obsolète ne peut s'exécuter. L'absence de preuve ne démontre pas son obsolescence.

Préserver l'ordre établi entre événements de planification. Pour un événement créant plusieurs vérifications, établir la composition complète et l'ordre unique de création selon la règle figée et les occurrences d'origine avant toute nouvelle allocation de `OperationId` ou `OperationOrdinal`. Entre producteurs partageant une séquence, la règle fixe aussi leur ordre relatif et leur interclassement avec les autres allocations de cette séquence. Un singleton exige seulement une occurrence unique. Appliquer IS-DEC-019 et IS-DEC-023 aux nouvelles allocations réelles. Aucun ordre de repli par parcours de collection, numéro de slot, libellé d'identifiant, position de sortie, valeurs allouées ou file finale. Si la règle ne distingue pas les occurrences, laisser le producteur en attente d'arbitrage spécifique. Conserver les attributions originales en reprise et rejeu. Réutiliser les preuves complètes vérifiées ou conserver atomiquement les seuls faits d'origine manquants. Un candidat de reprise invérifiable suit le mécanisme de repli existant.

Aucune priorité de slot ou de compétence, droit de sélection, séparation obligatoire, nouveau producteur, timer universel, compteur local, phase, modification de la clé à sept composantes, cadence, RNG, commande, format physique, migration ou politique terminale n'est choisi. GENESIS demeure strictement pré-exécution. Les politiques d'émission ambiguës, les adaptateurs physiques et les catégories non couvertes dont `PAL_SKILL` restent ouverts.

**[IS-DEC-036](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036_EQUIPPED_SKILL_CHECKS_APPROVED.md) — cardinalité des vérifications équipées.** Pour la politique standard automatique du personnage, une vérification indépendante en 1B par occurrence équipée distincte admise à l'évaluation, avec zéro ou une demande pour cette occurrence. Préserver les mécaniques groupées ou exclusives explicites et le travail déjà programmé. Aucun ordre de slot ni priorité de départage n'est approuvé.

**[IS-DEC-037](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-037_PAL_BASIC_ATTACK_SCHEDULING_APPROVED.md) — programmation de l'attaque normale Pal.** Pour la politique standard automatique `PAL_BASIC_ATTACK`, lorsqu'une échéance d'attaque est programmée, `PalAttackScheduleState.ScheduledOperationId` référence directement son unique `ACTION_ACTIVATION_CHECK` indépendant en 1B. La vérification de disponibilité en 1A est dérivée et ne crée ni opération indépendante ni pas durable supplémentaire. Résoudre la vérification d'origine dans le combat par l'acteur Pal déployé, son cycle local, son canal de programmation, l'échéance applicable et la génération active, en conservant séparément le lien du propriétaire. Une modification d'APS conserve la progression acquise et l'identité du cycle, puis invalide l'échéance remplacée selon IS-DEC-017/020. En reprise et rejeu, conserver l'opération et ses résultats déjà établis, y compris l'absence de sélection, et vérifier le travail restant et la continuation originale selon IS-DEC-031/032/034/035. Une échéance prouvée obsolète ne peut s'exécuter. Les mécaniques spécifiques explicitement configurées et leurs contrats de planification restent préservés. Aucun nouveau champ, phase, ordre de slot, contrat `PAL_SKILL`, cadence, ciblage ou combo n'est décidé.

**[IS-DEC-038](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-038_CHARACTER_BASIC_ATTACK_SCHEDULING_APPROVED.md) — programmation de l'attaque normale du personnage.** Pour la politique standard automatique `BASIC_ATTACK` du personnage, chaque échéance d'attaque programmée référence directement un `ACTION_ACTIVATION_CHECK` indépendant en 1B. La vérification de disponibilité en 1A reste dérivée, sans opération indépendante ni pas durable supplémentaire. La programmation appartient à l'état d'attaque individuel de l'acteur exécutant, avec une identité productrice d'origine et une génération active vérifiables dans le combat et le canal de programmation selon IS-DEC-017/035. Préserver la progression acquise lors des modifications d'APS, la première attaque immédiate lorsque les conditions de combat existantes sont réunies et la suspension à vitesse nulle (D.5.1–2). Selon SCHED-006 et SCHED-011/012, un engagement refusé ne consomme pas la disponibilité acquise ; réévaluer au prochain instant logique admissible en vérifiant l'éligibilité courante, sans rouvrir une phase clôturée ni répéter un engagement ordinaire au même instant. Restaurer les opérations programmées d'origine, les résultats établis et la progression, y compris les informations nécessaires à l'accumulateur des intervalles fractionnaires, selon IS-DEC-031/032/034/035. Une échéance prouvée obsolète ne peut s'exécuter ; une preuve manquante suit le mécanisme de repli existant. La forme physique de l'état d'attaque du personnage, le mécanisme d'identification des cycles, le délai exact de réévaluation et le stockage restent ouverts. IS-DEC-037 reste limitée aux attaques normales Pal standards et sa politique d'ouverture est inchangée.

**[IS-DEC-039](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-039_CLASS_SKILL_CHECKS_APPROVED.md) — contrôles des compétences de classe.** Pour la politique standard automatique `CLASS_SKILL`, effectuer un `ACTION_ACTIVATION_CHECK` indépendant en 1B par attribution effective et distincte de compétence de classe admise à l'évaluation à cet instant de décision. Chaque vérification sélectionne zéro ou une demande d'activation pour son attribution. La disponibilité seule ne confère aucune admission. Relier l'acteur exécutant, l'attribution effective, la définition applicable, le profil versionné et l'occurrence de programmation d'origine à la configuration figée du combat selon IS-DEC-035. Une évolution qui remplace une définition antérieure, les extensions d'Éveil, les impacts multiples et les effets associés ne créent aucun contrôle d'activation supplémentaire par leur seule existence. Préserver les mécaniques explicitement groupées, exclusives ou particulières ainsi que leur travail réellement programmé. Aucun nouvel ordre de priorité ou de départage entre compétences de classe n'est choisi. En restauration, préserver les vérifications programmées d'origine, les résultats établis (y compris l'absence de sélection), les demandes sélectionnées et l'ordre vérifié selon IS-DEC-031/032/034/035, sans nouvelle sélection ni duplication. Toute nouvelle programmation suit les règles existantes d'ordre de création déterministe et SCHED-006. Aucune attribution de classe supplémentaire n'est autorisée. Les champs physiques et les politiques particulières de production restent ouverts.

**[IS-DEC-040](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-040_EQUIPPED_SKILL_CREATION_ORDER_APPROVED.md) — ordre de création des vérifications équipées.** Pour les vérifications standards automatiques `EQUIPPED_SKILL` d'un même personnage exécutant admises selon IS-DEC-036 et créées par un même événement de programmation pour une même échéance, utiliser l'ordre croissant des emplacements équipés d'origine comme règle métier explicite d'ordre relatif de création. Établir les occurrences d'origine, la composition et l'ordre des emplacements selon la politique figée avant toute attribution de `OperationId` et `OperationOrdinal` selon IS-DEC-035. Préserver l'ordre établi entre événements de programmation distincts et les ordinaux d'origine. Conserver la clé d'ordonnancement à sept composantes et la priorité entre catégories. La règle des emplacements détermine uniquement l'ordre relatif de création dans son périmètre et ne fixe pas l'interclassement avec des allocations étrangères à ce périmètre. Selon SCHED-006 et IS-DEC-032, au maximum un engagement ordinaire par acteur exécutant et instant logique réussit. Les demandes restantes suivent les règles existantes de vérification et de réévaluation. En restauration, vérifier les occurrences et emplacements d'origine, les attributions, les résultats établis et la continuation vérifiée sans réorganisation rétroactive. Préserver les mécaniques explicitement groupées, exclusives ou particulières et leurs règles figées. Toute ambiguïté hors du périmètre approuvé, notamment l'interclassement non résolu entre producteurs, reste soumise à un arbitrage spécifique selon IS-DEC-035. Aucune priorité absolue d'exécution par emplacement, nouveau champ d'ordre, nouvelle séquence d'allocation ou éligibilité n'est approuvée.

**[IS-DEC-041](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md) — ordre de création des vérifications standards.** Pour les nouvelles opérations indépendantes `ACTION_ACTIVATION_CHECK` standards automatiques admises par un même événement de programmation, établir leur ordre relatif de création entre catégories et exécutants par échéance logique croissante, puis priorité de catégorie approuvée par IS-DEC-033 (`CLASS_SKILL`, `EQUIPPED_SKILL`, `BASIC_ATTACK`, `PAL_BASIC_ATTACK`), puis rang stable de l'exécutant candidat selon IS-DEC-014 (le Pal lui-même, non son propriétaire), puis ordre spécifique du producteur selon sa règle figée. Appliquer IS-DEC-040 pour l'ordre croissant des emplacements équipés d'origine du même acteur et de la même échéance ; les égalités résiduelles, notamment plusieurs attributions de classe, exigent une règle spécifique unique. Établir la composition admise complète, les occurrences d'origine et l'ordre relatif unique avant toute nouvelle attribution de `OperationId` ou `OperationOrdinal` selon IS-DEC-035 ; préserver les contrôles atomiques de capacité d'IS-DEC-024. Conserver l'ordre établi entre événements de programmation distincts et toutes les attributions originales. Aucun départage par ordre mémoire, parcours de collection, identifiants ou ordinaux nouvellement attribués, résultats futurs ou tirage aléatoire. Restaurer les occurrences d'origine, preuves d'ordre, attributions et résultats établis sans recréer de travail ni consommer de nouvelles allocations. Seules les quatre catégories standards sont couvertes ; préserver les contrats particuliers et laisser l'interclassement avec les autres opérations utilisant les séquences partagées ainsi que les égalités résiduelles soumis à un arbitrage spécifique avant toute allocation ambiguë. Conserver la clé d'exécution Scheduler à sept composantes, l'admission causale et le FIFO d'IS-DEC-027/028, et SCHED-006 avec la continuation IS-DEC-031/032/033. Aucun nouveau comparateur, compteur, phase, éligibilité, calendrier ou liaison physique.

**[IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md) — ordre de création mixte des opérations.** Pour les nouvelles opérations indépendantes des sept types examinés (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_ACTIVATION_CHECK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) produites par un même événement de programmation, y compris en préparation si applicable, préserver l'historique des événements distincts, les attributions antérieures et les contrats particuliers figés. Établir la composition complète et toutes les contraintes de précédence avant allocation, dont l'ordre des producteurs d'origine et la sous-séquence d'activation IS-DEC-041 ; exiger un ordre figé unique au sein de chaque type lorsque nécessaire. Parmi les occurrences dont les prédécesseurs obligatoires sont déjà placés, choisir l'échéance logique la plus proche, puis la phase et la sous-phase applicables les plus prioritaires, et répéter pour les occurrences restantes. À échéance et contexte de phase égaux, si les contraintes existantes laissent un choix, créer `COOLDOWN_READY_CHECK` avant `RESOURCE_REGEN_TICK` en 1A et `ACTION_IMPACT` avant `EFFECT_TICK` en 3. Ces conventions concernent uniquement la création ; toute autre égalité non résolue requiert un arbitrage spécifique. Si un événement émet à la fois du travail indépendant et causal immédiat sans précédence mixte préexistante, attribuer les `OperationId` partagés aux opérations indépendantes dans l'ordre établi puis aux réactions immédiates dans l'ordre d'admission approuvé, au sein de la frontière atomique d'origine. Préserver toute précédence mixte imposée et exiger une complétion figée unique si elle est partielle. Ne pas comparer les opérations causales avec la clé d'exécution indépendante. Seules les opérations indépendantes consomment `OperationOrdinal` ; les admissions causales immédiates consomment leur `CausalAdmissionOrdinal` local à la chaîne selon IS-DEC-027/028 ainsi que `OperationId`. Les règles numériques et de capacité des quatre séquences IS-DEC-023/024 ne fixent ni encodage ni plage pour `OperationId`. Résoudre les rejeux et vérifier l'ordre complet et les capacités applicables avant publication. Une preuve manquante, un conflit, un cycle ou une égalité non résolue interdit toute allocation ambiguë. Aucun départage par ordre mémoire, parcours de collection, identifiants nouvellement attribués, résultats futurs ou RNG. Préserver les contrats d'échec existants. Conserver ou reconstruire à partir de preuves vérifiées la composition complète d'origine, l'ordre, les attributions, les résultats et la continuation, sans renumérotation, recréation ni nouvelle consommation. Préserver la clé d'exécution à sept composantes, le FIFO causal, SCHED-006 et les frontières transactionnelles. Aucun nouveau compteur, phase ou champ physique.

**[IS-DEC-043](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md) — ordre de création intra-type.** Pour les nouvelles occurrences indépendantes réelles des six types examinés (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) produites par un même événement de programmation, y compris en préparation si applicable, préserver les contraintes obligatoires des producteurs, les mécaniques particulières, IS-DEC-041/042, les attributions d'origine et l'historique des événements distincts. Vérifier la composition complète d'origine, l'occurrence du producteur, le périmètre, le canal ou l'emplacement applicable et l'émission individuelle selon les preuves propres à chaque type. Une référence, un rejeu vérifié et une vérification dérivée n'ajoutent aucun corps d'opération. Ne pas scinder le travail atomique. Appliquer IS-DEC-042 aux occurrences admissibles. En cas d'égalité intra-type résiduelle, exiger un ordre relatif d'émission explicite et figé ou un ordre unique reproductible à partir d'une règle métier figée et des faits d'origine. La règle doit couvrir tous les producteurs concurrents. Une position locale ne vaut que dans son périmètre déclaré. Un choix unique ne requiert aucun rang supplémentaire. Les rôles d'acteur et de racine, le libellé des identifiants, les générations, compteurs locaux, parcours physiques, ordre mémoire, résultats futurs, nouvelles allocations et tirages aléatoires ne confèrent aucune priorité implicite de création. Utiliser une position de source seulement si sa sémantique d'ordre est établie par la politique du producteur applicable. Prouver l'ordre complet avant allocation. Une précédence manquante, contradictoire, cyclique ou insuffisante interdit toute allocation ambiguë et exige un arbitrage spécifique. Préserver les contrôles de capacité applicables, l'atomicité et le mécanisme de repli en récupération. Vérifier la composition, l'ordre, les attributions, les résultats et la continuation d'origine sans réallocation ni nouveau tri du travail restant. Conserver la clé d'exécution à sept composantes, l'admission et le FIFO causaux, SCHED-006 et les frontières transactionnelles. Aucun nouveau compteur, champ physique, phase, éligibilité, calendrier, liste de priorités de configuration ou ratification globale. Les ordres concrets non dérivables restent soumis à arbitrage distinct.

**[IS-DEC-044](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-044_EFFECT_EXPIRATION_CREATION_ORDER_APPROVED.md) — ordre de création des expirations.** Pour les nouvelles occurrences indépendantes réelles `EFFECT_EXPIRATION` produites par un même événement de programmation, y compris en préparation si applicable, préserver l'historique des événements distincts, les attributions antérieures, les contrats particuliers et les précédences obligatoires des producteurs. Appliquer IS-DEC-042/043 avant de départager les égalités résiduelles à échéance identique en phase 0. Identifier chaque expiration logique une seule fois par son occurrence responsable d'origine, son périmètre et son échéance. Vérifier la responsabilité d'un effet ou d'un bouclier à expiration indépendante selon IS-DEC-017, établir la composition complète d'origine et identifier le bénéficiaire avant allocation. L'échéance portée par un effet utilise `EffectGeneration` ; celle portée indépendamment par un bouclier utilise son instance et `Generation`. Ne pas dupliquer une échéance partagée ni confondre des responsables distincts de même échéance. Parmi les expirations admissibles restant à égalité, utiliser le rang stable croissant du bénéficiaire `ActorSortKey`. Pour un même bénéficiaire, utiliser l'ordre logique des émissions d'origine qui établissent les échéances dans cet événement selon la politique figée couvrant tous les effets et boucliers indépendants concurrents. Pour un remplacement, utiliser l'émission programmant ce remplacement. Si une émission produit plusieurs échéances, exiger son ordre relatif de sortie déclaré lorsque nécessaire. Une position locale seule ne compare pas des producteurs distincts. Aucune priorité systématique entre effets et boucliers. Exiger l'ordre complet avant toute nouvelle attribution de `OperationId` ou `OperationOrdinal`. Une preuve ambiguë, contradictoire, cyclique ou un rang requis manquant impose un arbitrage spécifique avant allocation. Aucun départage implicite par ordre d'absorption, ancienneté d'application, libellé d'identifiant, valeur de génération, parcours de collection, résultats futurs ou RNG. Préserver les contrôles de capacité et l'atomicité. Restaurer les attributions, preuves d'ordre, générations, résultats et continuation d'origine vérifiée sans renuméroter le travail restant, recréer des opérations ou consommer de nouvelles allocations lors d'un rejeu vérifié. Une échéance dont l'obsolescence est démontrée ne peut s'exécuter ; une preuve de génération manquante invalide le chemin de vérification selon IS-DEC-017. Conserver le mécanisme de repli, l'exécution de phase 0, le FIFO causal, SCHED-006 et les frontières transactionnelles. Aucun nouveau compteur, champ physique, durée, éligibilité, politique d'absorption ou de cycle de vie.

**[IS-DEC-045](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-045_COOLDOWN_READY_CHECK_CREATION_ORDER_APPROVED.md) — ordre de création des contrôles de disponibilité de cooldown.** Pour les nouvelles opérations indépendantes réelles `COOLDOWN_READY_CHECK` d'un même événement de programmation, y compris en préparation si applicable, préserver l'historique distinct, les attributions antérieures, les contrats particuliers et les précédences obligatoires. Appliquer IS-DEC-042/043 avant les égalités résiduelles à échéance identique en 1A. Établir le groupe original complet et rattacher chaque occurrence au détenteur et au périmètre exact de son timer selon IS-DEC-014/016/017. Compter une seule fois les références partagées à une même opération; conserver les charges ou canaux programmés indépendamment. Les contrôles dérivés, références et tentatives vérifiées ne créent aucune allocation; aucun timer n'impose par principe une opération indépendante. Entre contrôles admissibles encore à égalité, utiliser l'ordre croissant du `ActorSortKey` stable du détenteur, sans modifier les précédences ni la clé d'exécution. Pour un détenteur dont la cohorte originale ENTIÈRE de contrôles 1A du même événement et de même échéance comprend uniquement des timers équipés individuels standard en correspondance bijective avec des emplacements d'équipement originaux distincts, appliquer l'ordre croissant de ces emplacements aux contrôles admissibles à égalité. Vérifier la cohorte avant allocation, sans reclasser une cohorte mixte après le départ de membres. Pour les groupes partagés, timers de classe, charges ou canaux indépendants, cohortes mixtes et autres cas, exiger un ordre logique unique, fixé par la politique versionnée, des émissions établissant les échéances couvrant toutes les sources concurrentes du détenteur; utiliser l'émission de remplacement pour un remplacement, et l'ordre relatif déclaré des sorties si une émission programme plusieurs contrôles. Un indice local ne compare pas des producteurs sans relation. Aucune priorité par emplacement minimal du groupe ni catégorie d'activation. Prouver l'appartenance complète et l'ordre avant tout nouvel `OperationId` ou `OperationOrdinal`; absence de rang requis, ambiguïté, conflit ou cycle exigent un arbitrage spécifique avant allocation. Aucun repli par identifiant, magnitude de génération, parcours de collection, résultat futur ou RNG. Préserver capacité et atomicité. Restaurer les preuves originales, attributions, générations, résultats de disponibilité et continuation sans reclassement des survivants, réapplication des réductions ni nouvelle allocation lors d'une tentative vérifiée. Préserver le repli existant, FIFO causal, clé à sept composantes, SCHED-006/011/012 et limites de phase et transaction. Aucune nouvelle durée de cooldown, politique de charge, sémantique de réduction, éligibilité, compteur ou champ physique.

**[IS-DEC-046](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-046_RESOURCE_REGEN_TICK_CREATION_ORDER_APPROVED.md) — ordre de création des ticks de régénération de ressources.** Pour les nouvelles occurrences indépendantes réelles `RESOURCE_REGEN_TICK` issues d'un même événement de programmation, y compris en préparation si applicable, préserver l'historique distinct, les attributions antérieures, les contrats particuliers et les précédences obligatoires des producteurs. Appliquer IS-DEC-042/043 avant les égalités résiduelles à échéance identique en 1A. Établir le groupe original complet et rattacher chaque occurrence à son détenteur, à la définition de sa réserve, à son emplacement exact si applicable, à son canal de programmation, à son producteur, à son échéance et à sa génération applicable. Compter une seule fois les références multiples à une même opération programmée. Conserver les émissions indépendantes distinctes même pour un seul solde et préserver le travail groupé atomique. Les contrôles dérivés et les tentatives vérifiées ne consomment aucune nouvelle allocation. Entre ticks admissibles encore à égalité, utiliser l'ordre croissant du `ActorSortKey` stable du détenteur et réexaminer l'admissibilité après chaque sélection logique. Préserver les prédécesseurs obligatoires et la clé d'exécution. Pour un même détenteur, exiger un ordre relatif unique entre concurrents restants selon la politique versionnée des émissions ayant établi les échéances. Utiliser l'émission de remplacement en cas de remplacement. Une position de sortie déclarée ne vaut que dans son périmètre. Exiger une preuve commune couvrant les réserves, emplacements et canaux concurrents. Un choix unique ne nécessite aucun rang supplémentaire. Aucune priorité implicite par emplacement d'équipement, libellé d'emplacement ou catégorie de ressource. Préserver les preuves originales de programmation indépendamment du gain ultérieur. Appliquer la suppression à la limite d'évaluation applicable selon le contrat versionné. Préserver l'expiration en phase 0, les soldes existants et l'absence de rattrapage sous Sacred Hunter. Un gain nul ne prouve à lui seul ni annulation, ni suspension, ni remplacement, ni nouvelle génération, ni étape achevée. Prouver l'appartenance complète et l'ordre avant tout nouvel `OperationId` ou `OperationOrdinal`. Tout rang requis manquant, toute ambiguïté, contradiction ou dépendance cyclique exige un arbitrage spécifique avant allocation. Aucun repli par identifiant, magnitude de génération, parcours de collection, gain futur ou RNG. Préserver capacité et atomicité. Restaurer les preuves originales, attributions, générations applicables, résultats validés durablement, soldes et continuation exacte sans reclassement des survivants, réapplication des crédits ni nouvelle allocation lors d'une tentative vérifiée. Préserver le repli existant, FIFO causal, la clé à sept composantes, SCHED-006/011/012 et les limites transactionnelles. Aucune nouvelle cadence, topologie des réserves, formule de crédit, politique de programmation sous suppression, compteur ou champ physique.

**[IS-DEC-047](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-047_ACTION_IMPACT_CREATION_ORDER_APPROVED.md) — ordre de création des impacts d'action.** Pour les nouvelles occurrences indépendantes réelles `ACTION_IMPACT` issues d'un même événement de programmation, y compris en préparation si applicable, préserver l'historique distinct, les attributions existantes, les contrats particuliers et les précédences obligatoires des producteurs. Appliquer IS-DEC-042/043 avant les égalités résiduelles à échéance, phase et sous-phase identiques. Établir le groupe original complet et rattacher chaque impact indépendant à son action originale, sa racine effective, son exécutant, son occurrence, son échéance et les preuves applicables d'émission, de canal ou de projectile. Respecter les limites d'allocation d'identité existantes. Compter une seule fois les références à une même opération. Conserver les projectiles indépendants distincts, préserver les lots atomiques de cibles et les composants. Les références, tentatives vérifiées et réactions causales immédiates n'ajoutent aucune allocation d'impact indépendant. Entre impacts admissibles encore à égalité, comparer successivement `ActionPriority`, `RootActionSequence`, puis `ActorSortKey` de l'exécutant dans le sens du comparateur d'exécution versionné. Adopter explicitement ces rangs existants pour la création dans ce périmètre. Exiger des rangs originaux vérifiables et indépendants des allocations à décider. Réexaminer l'admissibilité après chaque sélection logique et préserver les prédécesseurs obligatoires. Pour les égalités restantes, exiger l'ordre unique des émissions originales selon la politique versionnée du producteur. Utiliser l'ordre relatif déclaré des projectiles ou sorties dans son périmètre défini. Une séquence obligatoire contraint l'admissibilité dès le départ. Un départage s'applique uniquement aux concurrents admissibles. Exiger une preuve commune pour des actions ou canaux partageant tous les rangs. Un choix unique ne nécessite aucun rang supplémentaire. Un indice local ne permet pas de déduire une précédence entre producteurs sans relation. Préserver la sélection et l'ordre interne des cibles selon le contrat applicable. Conserver l'atomicité des AoE, clôturer les réactions immédiates dans le FIFO causal avant l'impact indépendant suivant, puis réexaminer l'admissibilité, l'annulation et l'état terminal. Préserver la clôture des phases, les snapshots et les identités de décision RNG existantes. Aucune nouvelle règle de ciblage, redirection ou déclenchement de proc. Vérifier l'appartenance complète et l'ordre avant tout nouvel `OperationId` ou `OperationOrdinal`. Toute preuve requise manquante, dépendance conflictuelle, ambiguë, cyclique ou circulaire exige une résolution avant allocation. Aucun repli par identifiant, ordinal d'engagement, parcours physique, cible future, résultat de touche, dégâts, RNG ou valeur nouvellement allouée. Préserver les contrôles de capacité, les règles d'identité partagée et l'atomicité. Restaurer les preuves originales, attributions, résultats validés durablement, progression de l'action, chaîne causale et continuation indépendante exacte sans reclassement des survivants, réapplication des conséquences ni nouvelle allocation lors d'une tentative vérifiée. Préserver la clé d'exécution à sept composantes, le repli existant, SCHED-006 à SCHED-016 et les limites transactionnelles. Aucun nouveau compteur, champ physique, instant d'impact ni priorité générale de producteur.

**[IS-DEC-048](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-048_EFFECT_TICK_CREATION_ORDER_APPROVED.md) — ordre de création des ticks d'effets périodiques.** Pour les nouvelles occurrences indépendantes réelles `EFFECT_TICK` issues d'un même événement de programmation, y compris en préparation si applicable, préserver l'historique distinct, les attributions antérieures, les contrats particuliers et les précédences obligatoires des producteurs. Appliquer IS-DEC-042/043 avant les égalités résiduelles à échéance, phase et sous-phase identiques. Établir le groupe original complet et rattacher chaque occurrence au combat, à l'instance d'effet, au canal périodique, à l'acteur source, à la racine applicable ou à l'autonomie prouvée, à l'échéance, à la génération et à l'émission originale. Conserver les instances et canaux indépendants distincts. Compter une seule fois les références à une même opération programmée. Préserver les lots atomiques. Les programmations existantes, tentatives vérifiées et travaux causaux immédiats n'ajoutent aucune allocation de tick indépendant. Comparer successivement `ActionPriority`, `RootActionSequence` puis `ActorSortKey` de la source dans le sens du comparateur d'exécution versionné. Adopter explicitement IS-DEC-013 pour la création dans ce périmètre. Lorsque les rangs précédents sont égaux, une racine présente précède une racine légitimement absente. Deux absences prouvées conduisent au rang de la source. Exiger une priorité définie même pour un travail autonome. Une preuve requise manquante n'établit jamais l'autonomie. Valider tous les rangs requis indépendamment des allocations à décider et réexaminer l'admissibilité après chaque sélection logique. Pour les égalités résiduelles, exiger un ordre unique fixé par la politique versionnée couvrant les émissions originales ayant établi les échéances concurrentes entre instances et canaux. Utiliser l'émission de remplacement en cas de remplacement. Une séquence obligatoire contraint l'admissibilité dès le départ. Un départage déclaré s'applique seulement aux concurrents admissibles dans son périmètre. Un choix unique ne nécessite pas de rang supplémentaire. Aucune priorité implicite par destinataire, soins ou dégâts, ancienneté, libellé de canal ou compteur local de ticks validés. Préserver la phase des ticks lors d'un renouvellement par défaut. Appliquer un redémarrage ou une invalidation couplée uniquement selon la politique versionnée explicite. Conserver les travaux non affectés et les attributions originales. Seuls les remplacements réellement nouvellement programmés constituent de nouvelles occurrences. À la résolution, vérifier la génération, la durée de vie semi-ouverte, la persistance, l'annulation et les autres conditions d'admissibilité. Préserver les lots atomiques de cibles et terminer les réactions immédiates admises dans le FIFO causal avant de réexaminer l'opération indépendante suivante. Prouver l'appartenance complète et l'ordre avant tout nouvel `OperationId` ou `OperationOrdinal`. Toute preuve requise manquante ou dépendance ambiguë, conflictuelle, cyclique ou circulaire exige une résolution avant allocation. Aucun repli par identifiant, magnitude de génération, parcours de collection, résultat futur, RNG ou valeur nouvellement allouée. Préserver capacité, règles d'identité partagée et atomicité. Restaurer les preuves originales, attributions, ancre de phase ou équivalent sans perte, générations applicables, dernier ordinal validé du canal ou son absence, prochain travail dû ou absence justifiée, résultats, chaîne causale et continuation indépendante exacte. Ne jamais reclasser les survivants, réappliquer les crédits ou dégâts, avancer deux fois un tick validé ni allouer à nouveau lors d'une tentative vérifiée. Préserver la clé à sept composantes, le repli existant, SCHED-006 à SCHED-016 et les limites transactionnelles. Aucune nouvelle cadence, politique de redémarrage, persistance, ciblage, cumul, compteur ou champ physique.

**Ordre de création des vérifications de cycle de vie du combat — [IS-DEC-049](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-049_COMBAT_LIFECYCLE_CHECK_CREATION_ORDER_APPROVED.md) approuvée le 26 décembre 2026.** Couvrir les nouvelles occurrences indépendantes effectives de `COMBAT_LIFECYCLE_CHECK` d'un même événement de programmation, y compris la préparation le cas échéant. Préserver les historiques distincts, attributions antérieures, contrats particuliers et précédences obligatoires des producteurs. Appliquer IS-DEC-042/043 avant la résolution des égalités résiduelles d'échéance, phase et sous-phase. Établir le groupe original complet et lier chaque vérification à son combat, producteur original, version de politique, finalité, occurrence, échéance, sujet individuel et incarnation applicable ou portée globale explicite, et rôle de racine supporté. Conserver les vérifications distinctes, compter une seule fois les références au même corps et préserver les lots atomiques. Les prédicats dérivés, transitions internes, admissions causales, étapes de finalisation et tentatives vérifiées ne créent aucune vérification indépendante implicite. Comparer `ActionPriority`, `RootActionSequence`, puis `ActorSortKey` du sujet dans le sens du comparateur d'exécution versionné. Adopter explicitement IS-DEC-013 pour la création dans ce périmètre : un rang présent précède une absence légitime seulement après égalité des rangs précédents ; deux absences légitimes conduisent à la dimension suivante. Les vérifications système autonomes n'ont pas de racine, les globales n'ont pas de sujet. Exiger une priorité définie et valider tous les rôles avant allocation ; une preuve manquante n'établit ni autonomie ni portée globale. Résoudre séparément les variantes non couvertes. Réexaminer l'admissibilité après chaque sélection logique. Pour les égalités restantes, y compris plusieurs vérifications du même sujet ou plusieurs globales, exiger un ordre unique versionné des émissions originales couvrant tous les producteurs concurrents. Les séquences obligatoires limitent l'admissibilité dès le départ ; l'ordre local ne vaut que dans sa portée déclarée. Un choix unique ne nécessite pas de rang supplémentaire. Aucune priorité générale individuel/global ne prévaut sur des priorités différentes ou contraintes obligatoires. Préserver la prévention de mort, le FIFO et la clôture causale, les transitions uniques, la finalisation des morts en attente et la politique d'instance avant confirmation terminale. Une évaluation de survie dépendante doit observer toutes les transitions de mort requises. Vérifier que l'admissibilité effective à l'exécution et la clé Scheduler inchangée satisfont les dépendances ; sinon, résolution explicite avant allocation. Ne jamais déduire le vainqueur de l'ordre de création. Préserver l'arrêt terminal des offensives indépendantes non commencées, la séquence CLF-006, l'annulation, la persistance des effets et les frontières de mode. Prouver l'appartenance complète et l'ordre avant tout nouvel `OperationId` ou `OperationOrdinal`. Toute preuve requise manquante et toute dépendance ambiguë, conflictuelle, cyclique ou circulaire exige une résolution avant allocation. Aucun repli par identifiant, parcours de collection, camp, mort future, résultat, RNG ou valeur nouvellement allouée. Préserver capacité, identité partagée et atomicité. Restaurer les preuves originales, attributions, résultats, historique des transitions, chaîne causale et continuation indépendante ou de finalisation exacte à la frontière durable applicable. Préserver les snapshots et résultats validés. Ne jamais reclasser les survivants, rejouer les événements de mort, rouvrir le combat ni allouer à nouveau lors d'une tentative vérifiée. Préserver le repli existant, la progression de phase, la clé à sept composantes et les frontières transactionnelles. Aucune nouvelle cardinalité d'opérations, phase, politique de mort, règle de victoire, compteur ou champ physique. Voir la [matrice §8.22](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#822-combat-lifecycle-check-creation-order).

**Ordre de création des grants de classe multiples — [IS-DEC-050](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-050_CLASS_GRANT_CREATION_ORDER_APPROVED.md) approuvée le 28 décembre 2026.**

1. **A — Périmètre et appartenance originale.** Appliquer uniquement aux nouvelles vérifications indépendantes automatiques standard `CLASS_SKILL` d'un même événement de programmation, de même exécutant, échéance et contexte 1B applicable, lorsque IS-DEC-041/042 et les précédences obligatoires des producteurs laissent un choix résiduel. Établir la cohorte originale admise complète et lier chaque grant effectif distinct à son occurrence source originale, sa définition et son profil versionné. Préserver les attributions antérieures, les historiques distincts et la cardinalité IS-DEC-039. Une référence répétée désigne une seule vérification. Aucun grant implicite issu d'un ancêtre, d'une version remplacée, d'un Éveil, d'un passif, de plusieurs impacts, du nombre de cibles ou d'une compétence propre à un Pal. Préserver les mécaniques explicitement groupées ou exclusives.
2. **B — Priorité relative.** Exiger de la politique effective versionnée du producteur une priorité relative de création stricte et unique pour les occurrences de grants concurrentes, couvrant toutes leurs sources. Elle peut être dérivée d'une séquence ordonnée validée de grants ou d'un rang explicite croissant, si la sémantique et le périmètre d'ordre sont déclarés et les positions concurrentes uniques. Préserver les comparaisons antérieures IS-DEC-041 et les prédécesseurs obligatoires. Réexaminer les choix admissibles après chaque placement logique. Un choix unique ne nécessite aucun rang supplémentaire ; des positions locales ne départagent pas des sources distinctes sans ordre normatif commun. Aucun classement concret de grants, nouvelle valeur de priorité ou champ persistant.
3. **C — Preuves et échec.** Vérifier la cohorte complète et les preuves d'ordre applicables à partir des faits figés avant tout nouvel `OperationId` ou `OperationOrdinal`. Toute preuve manquante, ambiguë, conflictuelle, cyclique ou circulaire exige une résolution avant allocation. Aucun repli par origine de base, Ascension ou Fusion, libellé d'identifiant, niveau, ordre physique, disponibilité actuelle des survivants, résultat futur, RNG ou valeur nouvellement attribuée. Préserver les contrôles de capacité IS-DEC-024, l'allocation partagée IS-DEC-042 et les frontières atomiques originales.
4. **D — Exécution.** Préserver la clé Scheduler à sept composantes, l'`ActionPriority` effective versionnée et les contrats de traitement et sélection IS-DEC-033/034. La priorité de création s'applique au seul ordre résiduel de création ; elle peut affecter l'exécution via les ordinaux existants lorsque les rangs d'exécution précédents sont égaux. Toute précédence d'exécution requise doit être satisfaite par la clé effective et les dépendances d'admissibilité ; résoudre les incompatibilités avant allocation. Aucun nouveau droit de sélection ni dérogation à SCHED-006. Chaque vérification sélectionne zéro ou une requête ; les requêtes originales sélectionnées en 1B sont revalidées en 1C dans l'ordre vérifié. Un rejet est résolu selon les règles existantes sans nouvelle sélection.
5. **E — Reprise.** Restaurer la cohorte originale complète, les liaisons de grants, l'ordre relatif versionné, les attributions, les résultats établis et les requêtes sélectionnées à la frontière durable. Préserver les contrôles de génération applicables, la progression de phase, les preuves d'engagement et la continuation IS-DEC-031/032/034/035. Une tentative vérifiée retourne le résultat antérieur et ne consomme aucun nouvel identifiant, ordinal, requête ou engagement. Ne jamais reclasser les survivants ni rouvrir 1B. Appliquer le repli existant si la preuve est insuffisante.
6. **F — Limites.** Aucun nouveau grant de classe, priorité concrète, politique imposant un ou plusieurs grants, prérequis, délai, slot, phase, compteur, schéma physique, mécanique ou changement de mode. L'admissibilité future de l'Ascension/Fusion et les producteurs particuliers dont `PAL_SKILL` restent à auditer séparément. Préserver toutes les décisions antérieures. IS-AUD-019 reste ouvert et IS-AUD-020 partiellement résolu en attente de preuves concrètes des producteurs.

Voir la [matrice §8.23](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#823-multiple-class-grant-creation-order).

### 5.2 Transaction `SchedulerOperation`

Une opération indépendante est traitée comme une unité transactionnelle distincte.

Elle comprend :

- validation de l'identité, de l'échéance, de la génération et des préconditions ;
- lecture de l'état durable produit par les opérations antérieures ;
- résolution déterministe ;
- mutations d'acteurs, ressources, effets et opérations ;
- événements de domaine correspondants ;
- résultat d'opération (`EXECUTED`, `SKIPPED`, `CANCELLED` ou `STALE`) ;
- décisions RNG consommées ;
- admission atomique des réactions causales ;
- mise à jour des compteurs, files et curseurs.

Une opération déjà committée n'est jamais réappliquée. Une opération sans commit durable est reprise depuis le début de son unité atomique.

### 5.3 Transaction `AoEOperation`

Une AoE est une spécialisation de `SchedulerOperation` et reste atomique sur toutes ses cibles, conformément à `SCHED-008`.

1. La liste des cibles est construite au moment de l'impact.
2. L'ordre des cibles est stabilisé selon la règle déjà définie.
3. Les sous-impacts sont résolus dans cet ordre.
4. Les mutations intermédiaires d'une cible peuvent être visibles aux sous-impacts suivants de la même AoE, selon la sémantique de `SCHED-008`.
5. Les réactions admissibles sont enregistrées, mais leur résolution intervient après clôture du lot AoE, conformément au scheduler.
6. Tous les sous-impacts, événements, admissions causales et états de l'opération sont validés ensemble.

**Crash avant commit AoE :** aucun sous-impact partiel n'est durable ; l'opération AoE est rejouée entièrement.

**Crash après commit AoE :** tous les sous-impacts et toutes les réactions admises sont restaurés ; aucun sous-impact n'est rejoué.

L'atomicité AoE ne s'étend ni à l'action parente entière, ni aux autres opérations indépendantes futures.

### 5.4 Admission causale et résolution des réactions

L'admission causale n'est pas une transaction détachée de son événement déclencheur.

La transaction de l'opération source valide simultanément :

- l'événement déclencheur ;
- l'éligibilité de chaque réaction ;
- l’unique `OperationId` de chaque réaction immédiate admise correspondant à une opération, ainsi que son `CausalAdmissionOrdinal` dans la chaîne,
- les références `TriggerEventId`, `ParentActionId` et `RootActionId` requises ;
- l'ordre logique de la file causale ;
- l'état de déduplication propre à la mécanique.

Chaque réaction admise est ensuite résolue dans sa propre `SchedulerOperation` atomique. La reprise ne doit jamais créer une réaction orpheline, oublier une réaction admise ou répéter une réaction déjà committée.

**[IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) — portée approuvée.** L’identité de l’opération couvre le rôle précédemment appelé `ReactionId` pour cette correspondance un à un. Une admission durable laisse une opération en attente. Seule sa résolution durable établit son traitement. Lors d’une reprise, restituer les admissions ou le résultat déjà enregistré selon la transaction concernée, sans dupliquer les effets, les tirages ou les rangs.

Le rang commence à 1 par chaîne dans le combat et avance de 1 par nouvelle admission. Dans un lot atomique, suivre les `ExecutionOrdinal` croissants des événements déclencheurs, puis l’ordre déterministe fixé pour chaque événement. Selon [IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md), avant toute nouvelle allocation, trier les sorties immédiates distinctes et éligibles de chaque événement par rang de définition, rang d’occurrence du producteur puis position de sortie, dans l’ordre lexicographique croissant. Si une liaison requise manque, si les politiques se contredisent ou si deux sorties distinctes ont la même clé, rejeter l’unité atomique avant publication, sans abandon automatique. Vérifier la reprise sur les faits d’origine et la politique figée. Si la preuve est invérifiable, appliquer le repli existant. Résoudre en FIFO. Les descendants rejoignent la fin de la file sans interrompre une AoE. Conserver les liens causaux, les preuves de déduplication et la prochaine valeur à la même frontière durable. Les règles de capacité d’IS-DEC-024 à IS-DEC-026 ne s’étendent pas à ce rang.

**[IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) — preuve de l’ordre.** Pour chaque groupe non vide, conserver le contexte de l’événement d’origine, les liens causaux et la politique figée. Relier la définition, l’instance exacte du producteur et la position de chaque sortie à l’opération et à son rang. Ne recalculer une position que si les faits immuables d’origine la déterminent sans ambiguïté. Sinon, conserver la preuve minimale requise dans la transaction source, sur la base de l’ordre établi avant allocation.

À la reprise, vérifier le groupe initial complet, y compris les opérations résolues ou invalidées, puis la file restante. Un membre manquant, en double, ajouté ou remplacé invalide le candidat. Appliquer le repli existant sans réévaluer l’éligibilité sur un état ultérieur.

### 5.5 Opérations indépendantes

Les opérations indépendantes sont résolues séquentiellement selon l'ordre total existant (`SCHED-009`, `SCHED-010`). Une opération lit l'état produit par toutes les opérations précédentes déjà committées. Une interruption ne peut pas autoriser un traitement parallèle qui modifierait cet ordre logique.

### 5.6 Étapes de finalisation

La finalisation suit strictement `CLF-006` :

1. terminer les réactions causales déjà admises ;
2. finaliser les morts en attente ;
3. capturer `TerminalStateSnapshot` ;
4. déterminer le résultat candidat depuis ce snapshot ;
5. annuler les opérations indépendantes restantes qui ne sont pas commencées ;
6. effectuer le nettoyage logique des effets et charges ;
7. effectuer `FinalCommit`, publier `COMBAT_FINALIZED`, puis geler le journal et calculer son empreinte définitive.

Chaque étape antérieure à `FinalCommit` est durable et idempotente. Une reprise retrouve son résultat déjà validé et poursuit à l'étape durable suivante.

## 6. Identité, idempotence et exclusion des doubles exécutions

### 6.1 Identités transactionnelles

Les identifiants logiques ci-dessous sont proposés :

- `CommitId` pour `ActionCommit` ;
- `OperationId` pour chaque opération Scheduler/AoE/réaction ;
- `DecisionId` pour chaque décision RNG ;
- `FinalizationStepId` pour chaque étape de finalisation ;
- `FinalizationId` pour le commit terminal ;
- `AbortRecordId` pour l'incident technique.

Le format de génération reste déterministe et versionné ; aucun format binaire n'est imposé ici.

### 6.2 Règle de répétition

Pour toute identité idempotente :

| Situation | Comportement requis |
|---|---|
| Identité inconnue | La transaction peut être évaluée et committée si ses préconditions sont satisfaites |
| Identité connue, même contenu canonique | Retourner le résultat durable initial, sans réappliquer les effets |
| Identité connue, contenu différent | Conflit d'intégrité ; refuser le commit et diagnostiquer |
| Identité en cours sans commit durable | Après récupération du contrôle d'écriture, reprendre depuis le début atomique |
| Identité déjà terminale | Ne pas réexécuter l'opération |

### 6.3 Mono-écrivain et fencing

L'invariant est l'existence d'un seul écrivain logique actif par `CombatId`.

Deux implémentations conceptuelles sont admises :

- **Mono-écrivain strict :** une seule instance d'exécution est autorisée à écrire pour le combat.
- **Fencing :** chaque prise de contrôle reçoit un jeton/epoch monotone. Toute transaction vérifie ce jeton au commit. Une transaction issue d'un worker avec un jeton antérieur est refusée.

Une simple lease sans fencing de commit n'est pas suffisante si un worker ancien peut continuer à écrire après expiration ou perte de lease.

La durée des leases, le heartbeat et la stratégie d'élection ne sont pas fixés dans cette spécification.

## 7. RNG et reproductibilité de la reprise

Les décisions RNG restent fondées sur `SCHED-013` à `SCHED-016` :

1. chaque décision possède une clé déterministe composée des identifiants logiques de combat, action, impact ou événement déclencheur, du type et de l'ordinal de décision, ainsi que de la version RNG ;
2. une décision inéligible ne consomme aucun tirage (`SCHED-014`) ;
3. une décision déjà committée réutilise son résultat enregistré ;
4. une opération non committée peut recalculer le même résultat à partir de la même clé et des mêmes versions ;
5. la clé déjà connue avec des paramètres différents est une anomalie d'intégrité ;
6. les traces diagnostiques ne consomment aucun RNG et ne modifient aucun résultat.

Les résultats RNG consommés par une transaction sont persistés atomiquement avec cette transaction. Une interruption entre calcul local et commit ne rend pas la décision durable ; le rejeu utilise la même identité déterministe.

## 8. Checkpoint et journal de domaine

### 8.1 Autorité du journal

`DomainEventLog` reste la preuve ordonnée des faits de combat validés. `ResolutionTrace` et les diagnostics techniques restent séparés conformément à `CORE-008` et `SCHED-017`.

Un checkpoint est une projection de restauration. Il accélère le chargement, mais ne remplace ni le journal ni les entrées déterministes exigées par `SCHED-018`.

### 8.2 Conditions de création

Un checkpoint :

- DOIT être pris à une frontière transactionnelle durable ;
- NE DOIT PAS exposer une transaction partiellement validée ;
- DOIT identifier sa frontière transactionnelle (`GENESIS` ou `POST_COMMIT`) et sa position de journal (`EMPTY` ou `EVENT_PREFIX`) ;
- DOIT contenir l'ordinal `CombatEvent.ExecutionOrdinal` et l'empreinte du préfixe lorsque la position est `EVENT_PREFIX` ;
- DOIT être publié comme utilisable seulement lorsque son snapshot et ses métadonnées sont intégralement persistés ;
- DOIT préserver les versions et les curseurs nécessaires à la reprise.

### 8.3 Schéma fonctionnel minimal aligné sur les décisions `CP-DEC-01` à `CP-DEC-08`

```text
CombatCheckpoint
├── CheckpointId
├── CombatId
├── CheckpointSequence
├── CreatedAtUtc
├── CombatLifecycleStatus
├── CaptureBoundary
│   ├── BoundaryKind: GENESIS | POST_COMMIT
│   ├── LastDurableTransactionId?
│   ├── LastDurableCommitSequence?
│   └── JournalPosition
│       ├── PositionKind: EMPTY | EVENT_PREFIX
│       ├── LastEventExecutionOrdinal?
│       └── LastEventHash?
├── DeterministicInputReference
│   ├── InputSetId
│   ├── InputSetHash
│   ├── InputSetSchemaVersion
│   └── CommandStreamId
├── StateSnapshot
│   ├── ActorStates
│   ├── ActionStates
│   ├── OperationStates
│   ├── ResourceStates
│   ├── CooldownStates
│   ├── EffectInstances
│   ├── EffectTickSchedules
│   ├── ShieldInstances
│   ├── ModifierContributions
│   ├── OffensiveSnapshots
│   ├── PalAttackScheduleStates
│   └── DomainExtensionStates
├── SchedulerSnapshot
│   ├── LogicalTimeUs
│   ├── CurrentPhase
│   ├── PhaseResumeCursor
│   │   ├── PhaseStepOrdinal
│   │   ├── NextOperationId?
│   │   └── PhaseState: NOT_STARTED | IN_PROGRESS | CLOSED
│   ├── CurrentReactionChainId?
│   ├── PendingOperations
│   ├── OperationGenerations
│   └── DeterministicSequenceCounters
├── CausalQueueSnapshot
│   └── PendingImmediateReactions
├── RandomDecisionLedgerCursor
│   ├── DecisionLedgerId
│   ├── LastCommittedDecisionOrdinal?
│   └── LedgerIntegrityHash
├── InputCommandCursor
│   ├── LastAcceptedCommandOrdinal?
│   ├── LastAcceptedCommandId?
│   ├── LastAcceptedCommandHash?
│   ├── LastAppliedCommandOrdinal?
│   ├── LastAppliedCommandId?
│   └── LastAppliedCommandHash?
├── VersionEnvelope
│   ├── EngineVersion
│   ├── SchemaVersion
│   ├── ModePolicyId
│   ├── ModePolicyVersion
│   ├── RulesetVersion
│   ├── ConfigurationVersion
│   ├── ConfigurationHash
│   ├── EventOrderingPolicyVersion
│   └── RngAlgorithmVersion
├── WriterEpochAtCapture?
└── Integrity
    ├── CanonicalizationVersion
    ├── ContentHash
    └── PayloadReference?
```

`CombatId` est l'identifiant unique de l'instance runtime ; aucun champ `CombatInstanceId` ne lui fait doublon. `CommitSequence` est distinct de `CombatEvent.ExecutionOrdinal`. `GENESIS`/`POST_COMMIT` qualifie la frontière transactionnelle ; `EMPTY`/`EVENT_PREFIX` qualifie indépendamment la position du journal.

[IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) fixe le point de départ du Scheduler à `GENESIS`. À l’origine logique du combat, la phase 0 `EXPIRE_EFFECTS` est `NOT_STARTED` avec `PhaseStepOrdinal = 0`. `CurrentReactionChainId` est absent et `PendingImmediateReactions` vaut explicitement `[]`. La file ordinaire conserve toutes les opérations en attente dans l’ordre canonique. `NextOperationId` désigne la première opération indépendante échue et admissible pour cette phase et cet instant, ou reste absent. À `POST_COMMIT`, la reprise conserve le curseur durable, la chaîne et les réactions admises conformément à CP-INV-019 et CP-INV-020. La décision laisse ouvert le statut de cycle de vie à GENESIS.

**[IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) — progression par phase.** À chaque nouveau couple instant logique et phase du combat, initialiser `PhaseStepOrdinal` à zéro. Incrémenter atomiquement de un à la première validation durable de chaque unité de travail distincte de la phase, y compris une opération de réaction résolue séparément. Une AoE complète compte une fois. Les opérations `SKIPPED`, `CANCELLED` ou `STALE` avec leur propre résultat durable comptent une fois. L’admission au sein de l’opération source, les événements, les sous-impacts, les transitions seules, les checkpoints et les nouvelles tentatives n’ajoutent aucune étape. Conserver la valeur entre sous-phases et à la clôture, même à zéro pour une phase vide. Une tentative non committée préserve le point durable précédent. Ne jamais déduire le compteur de la file ou des ordinaux d’événement ou d’admission. Conserver l’état de phase et les preuves de la continuation exacte. Les liaisons logiques des sous-phases sont approuvées par [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md). En phase 1, `NOT_STARTED` conduit à 1A et `CLOSED` exclut la réentrée au même instant. En 1A, compter chaque opération autonome de disponibilité ou de régénération terminée durablement. En 1B, compter chaque opération autonome de vérification d’activation validée, y compris sans sélection. Conserver ses demandes ordonnées ou son résultat vide explicite. En 1C, revérifier l’éligibilité de la demande courante et compter chaque engagement distinct réussi. Un rejet ne reçoit aucun ordinal d’engagement et compte uniquement s’il termine sa propre opération Scheduler durable. Ne pas traiter un rejet durable comme une nouvelle demande à la reprise. Les calculs et transitions seuls ne comptent pas.

Préserver à la même frontière durable l’état de phase, la sous-phase courante, le préfixe terminé, la suite ordonnée et la prochaine unité ou la fin explicite de sous-phase. Conserver la chaîne causale active et la continuation suspendue. Si la preuve existante ne détermine pas une continuation unique, conserver atomiquement la preuve manquante. Reprendre le dernier point prouvé si un calcul spéculatif non validé est perdu. Écarter un candidat invérifiable selon le repli existant. Aucun nouveau découpage transactionnel ni champ physique n’est imposé.

Le registre RNG durable contient les décisions committées et leur transaction consommatrice ; le checkpoint conserve un curseur d'intégrité, pas une copie historique complète. Le flux de commandes est durable et append-only ; son curseur distingue les commandes acceptées des commandes appliquées. Les snapshots offensifs déjà capturés restent immuables ; les statistiques dérivées sont reconstruites depuis les contributions versionnées.

Ce bloc décrit la structure logique ; les types, cardinalités, encodage, compression et stockage restent à spécifier. Le schéma détaillé et ses invariants sont consignés dans `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md`.

### 8.4 Contrôles de cohérence obligatoires

Avant d'utiliser un checkpoint, le moteur DOIT vérifier au minimum :

1. correspondance exacte du `CombatId` et de l'identité de l'instance ;
2. compatibilité déclarée des versions moteur, schéma, règles, configuration, politique d'ordre des événements et RNG ;
3. cohérence de la frontière `GENESIS` / `POST_COMMIT` et de la position `EMPTY` / `EVENT_PREFIX` ;
4. intégrité du préfixe du journal jusqu'à `LastEventExecutionOrdinal` et égalité avec `LastEventHash` ;
5. cohérence entre le snapshot et l'état logique représenté par le journal ;
6. unicité des identifiants d'événements, commits, opérations, actions et décisions ;
7. absence de transaction partiellement durable ;
8. cohérence de la file Scheduler, de la file causale et des générations d'invalidation ;
9. absence d'opération terminale encore exécutable ;
10. cohérence des compteurs et invariants `CORE`, `LIFE`, `SCHED`, `DMG`, `MOD` et `PAL` applicables ;
11. cohérence du curseur et du préfixe du registre durable RNG ;
12. cohérence des commandes acceptées/appliquées et disponibilité des commandes non encore appliquées ;
13. présence et intégrité des snapshots offensifs, contributions de modificateurs, phases de ticks et progressions Pal ;
14. absence de commit final déjà validé qui serait contredit par l'état restauré.

### 8.5 Politique de fallback approuvée

Les sources de restauration sont essayées dans cet ordre :

1. checkpoint le plus récent qui passe tous les contrôles ;
2. checkpoint antérieur, en ordre décroissant, jusqu'au premier checkpoint entièrement vérifiable ;
3. rejeu complet à partir de l'état initial et des entrées/commandes déterministes, si le journal et les versions nécessaires sont complets et vérifiables ;
4. `ABORTED` uniquement si aucune voie de restauration intégrale ne peut être démontrée.

Un checkpoint corrompu est rejeté, mais sa corruption ne rend pas automatiquement le combat irrécupérable. Une restauration approximative, partielle ou fondée sur une supposition est interdite.

Pour le cas IS-DEC-025, appliquer également la vérification de la continuation obligatoire. La politique de fallback demeure inchangée : ne pas rejeter un checkpoint valide ni inventer de tentative pour démontrer un blocage déterministe.

## 9. Procédure de récupération

### 9.1 Séquence fonctionnelle

1. Détecter l'interruption et passer la disponibilité technique à `INTERRUPTED`.
2. Bloquer les nouvelles écritures de l'ancien worker.
3. Obtenir l'autorité d'écriture unique pour le `CombatId` (mono-écrivain ou nouveau fencing token).
4. Lire le statut métier terminal avant toute reprise :
   - `FINALIZED` : restituer le résultat durable existant ; ne pas rejouer ;
   - `ABORTED` : refuser toute reprise de cette instance ;
   - statut actif : poursuivre la procédure.
5. Passer `ExecutionAvailability` à `RECOVERING`.
6. Évaluer les checkpoints du plus récent au plus ancien.
7. Si aucun checkpoint n'est valide, évaluer la possibilité d'un rejeu complet.
8. Restaurer l'état et réconcilier le journal, les files, les compteurs, les identifiants, les décisions RNG et les commandes.
9. Pour chaque transaction sans commit durable, reprendre depuis le début de son unité atomique.
10. Pour chaque transaction déjà committée, réutiliser son résultat sans réappliquer ses effets.
11. Vérifier de nouveau les invariants globaux avant de réautoriser l'exécution.
12. Passer `ExecutionAvailability` à `EXECUTING` et reprendre le Scheduler au prochain point logique admissible.
13. Si aucune restauration complète n'est démontrable, enregistrer l'incident et passer la `CombatInstance` à `ABORTED`.

**Cas IS-DEC-025.** Avant le retour à `EXECUTING`, vérifier la capacité de la prochaine transition obligatoire. Si aucune continuation licite et vérifiable ne subsiste et que toutes les voies autorisées reproduisent nécessairement le blocage établi, utiliser `AbortCommit` selon les conditions de la décision. Le dernier point vérifié est conservé. Un résultat terminal ou abandon déjà durable reste inchangé.

### 9.2 Interdictions pendant la récupération

- Aucun worker obsolète ne peut écrire.
- Aucune opération indépendante ne peut contourner une chaîne causale durable en attente.
- Aucun événement de domaine déjà validé ne peut être supprimé ou réécrit.
- Aucun coût, cooldown, impact ou effet déjà committé ne peut être appliqué une seconde fois.
- Aucun tirage RNG déjà committé ne peut être remplacé.
- Aucun résultat candidat de finalisation ne peut être exposé comme résultat final.
- Aucune mutation externe non idempotente ne peut être déclenchée par le simple rejeu d'une transaction de domaine.

## 10. Finalisation récupérable

### 10.1 Séquence métier inchangée

La séquence `CLF-006` reste l'autorité :

1. clôture des réactions causales admises ;
2. finalisation des morts en attente ;
3. capture du `TerminalStateSnapshot` immuable ;
4. détermination du résultat depuis ce snapshot ;
5. annulation des opérations indépendantes restantes non commencées ;
6. nettoyage logique des effets et charges ;
7. commit final et publication de `COMBAT_FINALIZED`, puis gel du journal.

### 10.2 `TerminalStateSnapshot`

Le snapshot est une capture immuable de l'état terminal logique après clôture causale et finalisation des morts. Il doit être référencé par un identifiant et une version de schéma. Son contenu détaillé est à spécifier dans la suite de l'audit ; il ne peut pas être recalculé depuis un état postérieur au nettoyage.

### 10.3 `FinalizationCandidate`

```text
FinalizationCandidate
├── CandidateId
├── CombatId
├── TerminalStateSnapshotId
├── OutcomeKind
├── ModePolicyId
├── RulesetVersion
├── ResultVersionCandidate
└── CandidateHash
```

Ce modèle est une proposition logique. Le candidat :

- est interne à la finalisation ;
- ne constitue pas un `CombatResult` ;
- n'est pas éligible au service de récompenses ;
- ne modifie pas la progression persistante ;
- ne peut être publié que par `FinalCommit`.

### 10.4 Étapes de finalisation idempotentes

Chaque étape possède un identifiant stable et un résultat durable. Une reprise retrouve l'étape déjà validée ou recommence l'étape non validée depuis son début atomique.

Une étape de nettoyage déjà appliquée ne doit pas produire une seconde suppression, un second événement terminal d'effet ou une contribution statistique résiduelle, conformément aux politiques `MOD` et `CLF-015`.

### 10.5 `FinalCommit`

`FinalCommit` est une transaction terminale atomique qui associe :

- le `CombatResult` final et immuable ;
- l'unique événement `COMBAT_FINALIZED` ;
- `CombatLifecycleStatus = FINALIZED` ;
- l'identité/version du résultat ;
- l'ordinal terminal et l'empreinte du journal incluant `COMBAT_FINALIZED`.

`COMBAT_FINALIZED` demeure le dernier événement de domaine (`CLF-007`). Le résultat et l'événement terminal ne doivent jamais être visibles séparément comme deux commits indépendants.

Si le commit est durable mais que l'accusé de réception est perdu, la reprise interroge `FinalizationId`/`CombatId` et restitue le résultat existant. Elle ne crée ni second `CombatResult`, ni second `COMBAT_FINALIZED`.

## 11. `CombatAbortRecord`

### 11.1 Rôle

`CombatAbortRecord` est un enregistrement technique d'audit. Il n'appartient pas au `DomainEventLog`, n'est pas un `CombatOutcome` et n'est pas un `CombatResult`.

### 11.2 Contrat de données de `CombatAbortRecord`

Le schéma de données détaillé et ses contraintes normatives sont définis dans `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md`, section 4, révision 0.3. Cette section fonctionnelle ne définit pas un second schéma concurrent. La revue de cohérence post-intégration du schéma de données draft 0.4 a été passée le 16 décembre 2026.

Le contrat comprend notamment :

- les identités distinctes `AbortCommitId`, `AbortRecordId` et `CombatId` ;
- la preuve `LastVerifiedDurablePoint`, alignée sur les frontières `CaptureBoundary` ;
- les évaluations ordonnées des checkpoints et les tentatives `CHECKPOINT_RESTORE` / `FULL_REPLAY` ;
- le `VersionEnvelope` commun et le manifeste d'intégrité propre au record ;
- les métadonnées de diagnostic et timestamps non autoritaires.

**Publication terminale — `AbortCommit` :** l'opération logique `AbortCommit` rend durablement cohérents `CombatLifecycleStatus = ABORTED` et le `CombatAbortRecord` correspondant. `AbortCommitId` est la clé idempotente de cette opération ; `AbortRecordId` identifie le dossier produit. Une répétition avec le même identifiant et le même contenu canonique restitue le record existant ; un contenu différent sous la même identité est un conflit d'intégrité. Aucun état intermédiaire ne peut être observé. Cette atomicité logique ne prescrit aucun protocole physique de stockage ou de coordination.

L'approbation des décisions ABR ne vaut pas validation globale des clauses R01 à R07 ni du contrat CLF-016.

### 11.3 Taxonomie de motifs proposée

Les catégories suivantes sont candidates et nécessitent une ratification :

- `NO_VALID_CHECKPOINT_OR_REPLAY_BASE` ;
- `DOMAIN_JOURNAL_INTEGRITY_FAILURE` ;
- `UNSUPPORTED_EXECUTION_VERSION` ;
- `STATE_INVARIANT_VIOLATION` ;
- `TRANSACTION_IDENTITY_CONFLICT` ;
- `WRITER_FENCING_VIOLATION` ;
- `RECOVERY_POLICY_EXHAUSTED` ;
- `FINALIZATION_INTEGRITY_FAILURE`.

Un événement de mode tel qu'un forfait, une déconnexion ou un timeout ne doit pas être inséré dans cette taxonomie sans décision explicite du mode.

La classification et la preuve du blocage de capacité d'IS-DEC-025 sont approuvées dans [IS-DEC-026](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md) et détaillées dans la [matrice §7.7](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-capacity-failure-evidence). Les quatre valeurs sont intégrées à la section 4.6 du schéma de données draft 1.5. Une tentative bloquée malgré une restauration vérifiée est `FAILED` tout en préservant la validité du checkpoint et du point vérifié. Les champs de preuve, la taxonomie exhaustive et l'encodage physique restent ouverts.

## 12. Frontières avec les systèmes externes

1. Les mutations de domaine et leurs événements doivent être durables avant toute publication externe qui en dépend.
2. Si une publication externe ne peut pas partager la transaction de domaine, elle est différée par un mécanisme fiable de publication (outbox ou équivalent) et porte une identité idempotente.
3. Le service de récompenses n'accepte qu'un `CombatResult` `FINALIZED`.
4. L'idempotence de `CLF-008` reste :

   `K = (CombatId, ResultVersion, ResultHash, RewardPolicyId)`.

5. Un `ABORTED` ne déclenche pas le règlement normal.
6. Les politiques de progression et de campagne restent séparées du journal de combat ; `BOSS_DIED` ou tout autre événement isolé ne doit pas déclencher une progression qui contredirait le résultat de mode.
7. CLF-016 ne décide aucun remboursement ou prélèvement de coût, consommable ou tentative après abandon.

## 13. Invariants globaux proposés

| ID | Invariant |
|---|---|
| `CLF-016-INV-001` | `ABORTED` n'appartient qu'à `CombatLifecycleStatus`. |
| `CLF-016-INV-002` | `ABORTED` implique l'absence de `CombatResult` et de `COMBAT_FINALIZED`. |
| `CLF-016-INV-003` | Une instance `ABORTED` ne peut pas être reprise sous le même `CombatId`. |
| `CLF-016-INV-004` | Toute mutation de domaine validée possède un commit transactionnel identifiable. |
| `CLF-016-INV-005` | Une transaction est intégralement validée ou ne laisse aucune mutation de domaine partielle durable. |
| `CLF-016-INV-006` | Un identifiant déjà committé ne produit jamais un second effet. |
| `CLF-016-INV-007` | Un même identifiant avec un contenu différent constitue un conflit d'intégrité. |
| `CLF-016-INV-008` | Un seul écrivain logique peut valider les mutations d'un `CombatId`. |
| `CLF-016-INV-009` | L'événement déclencheur et l'admission de ses réactions sont atomiques. |
| `CLF-016-INV-010` | Chaque réaction admise est résolue au plus une fois. |
| `CLF-016-INV-011` | Une AoE est durablement validée sur toutes ses cibles ou sur aucune. |
| `CLF-016-INV-012` | Les opérations indépendantes conservent l'ordre total du Scheduler. |
| `CLF-016-INV-013` | Une décision RNG committée conserve le même résultat après reprise. |
| `CLF-016-INV-014` | Un checkpoint utilisable correspond exactement à un préfixe vérifié du journal. |
| `CLF-016-INV-015` | Un checkpoint invalide est écarté avant d'envisager `ABORTED`. |
| `CLF-016-INV-016` | Le rejeu complet est autorisé seulement si toutes les entrées nécessaires sont vérifiables. |
| `CLF-016-INV-017` | `TerminalStateSnapshot` est immuable après sa capture. |
| `CLF-016-INV-018` | `FinalizationCandidate` n'est pas publiable ni éligible aux récompenses. |
| `CLF-016-INV-019` | `FinalCommit` publie atomiquement résultat, événement terminal et statut `FINALIZED`. |
| `CLF-016-INV-020` | `COMBAT_FINALIZED` est le dernier événement de domaine et n'existe qu'une fois. |
| `CLF-016-INV-021` | `CombatAbortRecord` est séparé du journal de domaine. |
| `CLF-016-INV-022` | Aucun effet externe non idempotent n'est déclenché par une transaction non validée. |
| `CLF-016-INV-023` | Un résultat ou une progression ne sont jamais déduits du seul statut `ABORTED`. |

## 14. Registre de tests d'acceptation proposé

**Tous les tests ci-dessous sont spécifiés comme scénarios, mais ne sont ni ratifiés ni exécutés.** Les tests existants T001–T030 sont conservés et complétés par T031–T046.

### 14.1 Interruption, état et séparation du résultat

| ID | Scénario | Résultat attendu |
|---|---|---|
| `CLF-016-T001` | Interruption temporaire entre deux opérations durables | Exécution suspendue, aucun résultat créé, reprise au prochain point durable après validation |
| `CLF-016-T002` | Commit d'une opération réussi, accusé de réception perdu | Commit existant retrouvé ; aucun double effet |
| `CLF-016-T003` | Crash avant commit d'une opération | Aucune mutation partielle durable ; opération rejouée atomiquement |
| `CLF-016-T004` | Crash pendant une AoE non validée | Aucun sous-impact partiel durable ; AoE rejouée entièrement |
| `CLF-016-T005` | Interruption pendant une chaîne causale | File causale durable reprise avant toute opération indépendante |
| `CLF-016-T006` | Configuration ou version RNG incompatible | Reprise refusée ; abandon si aucune voie compatible n'existe |
| `CLF-016-T007` | Checkpoint courant incohérent avec le journal | Checkpoint écarté ; recherche d'un checkpoint antérieur ou d'un rejeu complet |
| `CLF-016-T008` | Décision RNG déjà committée rencontrée après reprise | Résultat existant réutilisé ; aucun nouveau tirage |
| `CLF-016-T009` | File Scheduler ou file causale incohérente | Checkpoint rejeté ; autre voie de restauration évaluée |
| `CLF-016-T010` | Interruption pendant `FINALIZING`, avant `FinalCommit` | Reprise idempotente des étapes depuis le dernier état durable |
| `CLF-016-T011` | Crash après `FinalCommit`, accusé perdu | Résultat `FINALIZED` existant restitué ; aucun second événement |
| `CLF-016-T012` | `NO_PROGRESS_DETECTED` sans politique de mode | `COMBAT_INTEGRITY_FAILURE` selon `CLF-009`, sans issue normale implicite |
| `CLF-016-T013` | Incident technique définitif | `ABORTED`, aucun `CombatResult` de gameplay |
| `CLF-016-T014` | Tentative de reprise d'une instance `ABORTED` | Refus ; nouvelle instance uniquement selon politique du mode |
| `CLF-016-T015` | Demande répétée de règlement après finalisation | Idempotence externe de `CLF-008` préservée |

### 14.2 Frontières transactionnelles et écrivain unique

| ID | Scénario | Résultat attendu |
|---|---|---|
| `CLF-016-T016` | Crash pendant `ActionCommit`, avant validation | Aucun coût, cooldown, effet d'activation ou opération planifiée partiellement durable |
| `CLF-016-T017` | `ActionCommit` durable, accusé de réception perdu | Commit existant retourné ; aucune double consommation |
| `CLF-016-T018` | Crash après commit d'une opération indépendante | État et événements existants conservés ; opération non réappliquée |
| `CLF-016-T019` | Crash au milieu d'une AoE non validée | Aucun sous-impact partiel durable ; AoE rejouée entièrement |
| `CLF-016-T020` | Crash après commit AoE | Tous les sous-impacts et réactions admises conservés |
| `CLF-016-T021` | Crash après admission causale, avant résolution de la réaction | Réaction retrouvée dans la file causale et résolue une seule fois |
| `CLF-016-T022` | Rejeu d'une décision RNG déjà validée | Résultat RNG existant réutilisé |
| `CLF-016-T023` | Ancien worker tente de committer après reprise par un worker plus récent | Écriture refusée par mono-écrivain/fencing |
| `CLF-016-T031` | Même `CommitId` et même contenu soumis deux fois | Résultat du commit initial retourné, aucun double effet |
| `CLF-016-T032` | Même `OperationId` avec contenu différent | Conflit d'intégrité, aucun commit concurrent |
| `CLF-016-T033` | Crash avant commit de l'opération source qui devait admettre une réaction | Ni événement source ni admission causale ne sont durablement visibles |
| `CLF-016-T034` | Crash après commit source et admission causale atomique | Événement source et réaction admise sont tous deux restaurés |
| `CLF-016-T035` | Deux workers revendiquent simultanément le même `CombatId` | Un seul obtient l'autorité d'écriture ; l'autre ne peut pas committer |

### 14.3 Checkpoints, journal et rejeu

| ID | Scénario | Résultat attendu |
|---|---|---|
| `CLF-016-T024` | Checkpoint courant corrompu, checkpoint antérieur valide | Restauration depuis le checkpoint antérieur puis rejeu du suffixe vérifié |
| `CLF-016-T025` | Tous les checkpoints invalides, journal et entrées complets | Restauration par rejeu complet déterministe |
| `CLF-016-T026` | Aucun checkpoint valide et journal incomplet/non vérifiable | `ABORTED`, aucun résultat de gameplay |
| `CLF-016-T036` | Checkpoint dont l'ordinal correspond mais dont l'empreinte diffère | Checkpoint rejeté |
| `CLF-016-T037` | Checkpoint avec génération d'opération obsolète encore exécutable | Checkpoint rejeté ou réparé uniquement par règle déterministe explicite ; jamais exécuté silencieusement |
| `CLF-016-T038` | Checkpoint d'un autre `CombatId` | Checkpoint rejeté |
| `CLF-016-T039` | Version de schéma non prise en charge | Reprise refusée sauf migration versionnée approuvée |

### 14.4 Finalisation et systèmes externes

| ID | Scénario | Résultat attendu |
|---|---|---|
| `CLF-016-T027` | Crash après `TerminalStateSnapshot`, avant nettoyage | Reprise de la finalisation sans recalcul rétroactif du snapshot |
| `CLF-016-T028` | Crash après commit final, avant accusé de réception | `FINALIZED` et résultat existant restitués ; aucun doublon |
| `CLF-016-T029` | Crash avant commit final, récupération impossible | `ABORTED`, aucun `CombatResult` ni règlement normal |
| `CLF-016-T030` | Publication externe répétée après finalisation | Effet externe appliqué au plus une fois selon `CLF-008` |
| `CLF-016-T040` | Reprise après une étape de nettoyage déjà validée | Étape reconnue ; aucun double retrait ou double événement d'effet |
| `CLF-016-T041` | `FinalizationCandidate` présent mais `FinalCommit` absent | Aucun `CombatResult` public, aucune récompense, aucune progression |
| `CLF-016-T042` | `FinalCommit` durable et accusé perdu | Résultat et événement terminal existants restitués |
| `CLF-016-T043` | Instance `ABORTED` examinée par le service de récompenses | Aucun règlement normal déclenché |
| `CLF-016-T044` | Instance `ABORTED` inspectée par le système de progression | Aucun résultat ou changement de progression inféré |
| `CLF-016-T045` | `COMBAT_FINALIZED` déjà présent dans une instance rechargée | Instance traitée comme `FINALIZED`, aucun rejeu du combat |
| `CLF-016-T046` | Tentative de publier `COMBAT_FINALIZED` pour une instance `ABORTED` | Publication interdite |

## 15. Questions restantes avant ratification complète

Les décisions propriétaires déjà approuvées ne sont pas rouvertes. Les éléments suivants nécessitent encore une spécification ou un arbitrage ciblé :

1. La revue de cohérence de `CombatCheckpoint` draft 0.3 reste ouverte après intégration du curseur initial. Le [tableau de suivi du dossier](../README.md) précise les statuts des autres schémas.
2. **Journal :** sérialisation canonique, calcul d'empreinte, chaîne de hachage, rétention et règles de vérification du suffixe.
3. **Versions :** matrice de compatibilité entre `EngineVersion`, `SchemaVersion`, `RulesetVersion`, `ConfigurationVersion`, `EventOrderingPolicyVersion` et `RngAlgorithmVersion`, y compris migrations autorisées.
4. **Persistance :** garantie transactionnelle concrète entre état de combat, journal, files et marqueurs de commit.
5. **Écrivain :** choix d'implémentation mono-écrivain ou fencing, sans changer l'invariant approuvé ; durée des leases et récupération d'un worker.
6. **Checkpoint :** cadence, taille, conservation, publication atomique et stratégie de compactage, sans introduire de seuil numérique arbitraire.
7. **Récupération :** critères opérationnels de fin de tentative et éventuelles limites de temps/nombre d'essais.
8. **Abandon :** valeurs exhaustives des taxonomies de codes, stockage/coordination physique, confidentialité et rétention de `CombatAbortRecord` ; l'unicité et la séparation des dimensions sont approuvées.
9. **Préparation :** distinction exacte entre rejet de préparation et `ABORTED` avant `RUNNING`.
10. **Effets externes :** schéma d'outbox ou équivalent, idempotence des consommateurs et réconciliation.
11. **Campagne/économie :** persistance des coûts, consommables, tentatives et compensations après abandon.
12. **Modes :** déconnexion, timeout, forfait et abandon volontaire.
13. **Tests :** ratification du registre T001–T046 et critères de preuve d'exécution.
## 16. Critères de sortie de l'audit CLF-016

CLF-016 ne pourra être proposé à ratification complète que lorsque :

- la structure des sept clauses `CLF-016-R01` à `CLF-016-R07` sera conservée ; leur contenu normatif détaillé aura été examiné et approuvé ;
- les cinq décisions architecturales déjà acceptées seront intégrées sans contradiction ;
- les schémas de données et leurs invariants seront suffisamment définis pour éviter les décisions implicites d'implémentation ;
- la procédure de récupération sera déterministe et vérifiable ;
- les cas `FINALIZED`, `ABORTED`, commit réussi avec accusé perdu, checkpoint corrompu et rejeu complet seront couverts ;
- les frontières avec récompenses, progression et événements externes seront explicites ;
- le registre d'acceptation sera complet, sans prétendre que les tests ont été exécutés.

## 17. État de validation

| Élément | Statut |
|---|---|
| Modèle B — `Recoverable Execution` | `approved` |
| Séparation `ABORTED` / `CombatOutcome` | `approved` |
| Principe `CombatAbortRecord` distinct | `approved` |
| Décisions transactionnelles TX-01 à TX-05 | `approved` |
| Structure des clauses `CLF-016-R01` à `CLF-016-R07` | `approved` |
| Contenu normatif détaillé des clauses R01 à R07 | `pending_detailed_validation` |
| `CombatCheckpoint` — CP-DEC-01 à CP-DEC-08 | `approved_and_integrated_pending_coherence_review` |
| `CombatAbortRecord` — ABR-DEC-01 à ABR-DEC-08 | `approved_and_integrated_coherence_review_passed` |
| `TerminalStateSnapshot`, `FinalizationCandidate`, `CombatResult` | `pending_audit` |
| Compatibilité des versions et sérialisation | `pending_specification` |
| Tests T001–T046 | `proposed_not_ratified_not_executed` |
| Contrat global CLF-016 | `pending_validation` |
| Implémentation | `not_started` |
| Tests exécutés | `not_executed` |
| Publication GitHub | Documents de travail commit/push sur branche dédiée ; `main` inchangée |

Aucune ratification globale de `CLF-001` à `CLF-020` n'est effectuée par ce brouillon.

## IS-DEC-051 — PAL_SKILL recovery integration

Recovery preserves the complete original PAL_SKILL producer cohort and its pinned profile bindings, trigger occurrence and progress, consumed threshold events, timer anchor, cooldown state, owner event, original emissions, route/cardinality, generation, causal/root lineage, target policy, selections, outcomes, ordinary commitment evidence and exact phase/causal continuation. Restore the original order and completed prefix; do not recount, replay, rerank survivors, reopen phase 1, allocate duplicate identities, charge twice or replay an owner event. Strict GENESIS contains no pre-executed PAL_SKILL work or immediate queue entries. A retry reuses the established result. If the required producer or adapter evidence cannot be verified, apply the existing recovery fallback; do not invent a default mapping or exemption.

## CACTUS_BABY — [IS-DEC-052](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-052_CACTUS_BABY_BONUS_COUNTING_AND_RESOLUTION_APPROVED.md)

À la reprise, seul le premier succès éligible de chaque attaque normale de cette instance donne un crédit. Ni une attaque entièrement esquivée, ni les enfants combo, ni les projectiles suivants du parent crédité ne font progresser le compteur. Le troisième crédit déclenche la consommation de trois unités et la composante dépendante du même impact. Respecter l’atomicité existante et réutiliser le résultat acquis, sans rejouer les dégâts ni créer d’opération Scheduler. Si la preuve manque, appliquer le traitement de repli existant. Voir la [traçabilité](AUDIT_CLF-016_IS-AUD-020_CACTUS_BABY_REVIEW.md#6-technical-trace).

## CACTUS_BABY — reprise de l’éligibilité de la touche — [IS-DEC-053](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-053_CACTUS_BABY_HIT_ELIGIBILITY_APPROVED.md)

Une touche confirmée autrement éligible compte même en cas d’absorption intégrale, d’immunité ordinaire ou de dégâts effectifs nuls aux PV. Aucun crédit pour une esquive, une cible invalide ou un impact bloqué par invulnérabilité absolue. Aucun contournement implicite des protections. À la reprise, préserver la disposition originale, le parent crédité, l’impact, la consommation et le résultat acquis. Ne pas redéduire l’éligibilité des PV, rejouer un bonus absorbé ou créer une nouvelle opération ou frontière transactionnelle. Le traitement de repli existant s’applique en l’absence de preuve.
