# Passation — SYS-002 / Mush
## État après approbation de FinalizationCandidate, FB-DEC-07 et IS-DEC-006 à IS-DEC-008 — audit InputSet en cours

**Date de dernière mise à jour :** 17 décembre 2026  
**Dépôt :** https://github.com/TheoChastrePradat/SYS-002-Game-Development  
**Branche principale :** `main`  
**Dernière version publiée vérifiée :** `v1.3.0`  
**Dernier commit `main` vérifié le 16 décembre 2026 :** `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`

## 1. Décisions propriétaire approuvées

1. Modèle B — `Recoverable Execution`.
2. `ABORTED` est exclusivement un statut de cycle de vie, exclu de `OutcomeKind` / `CombatOutcome` ; aucun `CombatResult` ni `COMBAT_FINALIZED` en cas d'abandon.
3. `CombatAbortRecord` est distinct du journal de domaine.
4. Les cinq décisions transactionnelles TX-01 à TX-05 : frontières distinctes, fallback checkpoint/rejeu, exclusion des doubles exécutions, admission causale atomique et candidat de résultat non publiable avant `FinalCommit`.
5. La structure contractuelle de CLF-016 en sept clauses `CLF-016-R01` à `CLF-016-R07` est approuvée. Cette approbation ne ratifie pas leur corps normatif détaillé.
6. Les huit décisions `CP-DEC-01` à `CP-DEC-08` de l'audit `CombatCheckpoint` sont explicitement approuvées sans réserve ; les invariants `CP-INV-013` à `CP-INV-025` le sont également.
7. Les sept décisions `TSS-DEC-01` à `TSS-DEC-07` de l'audit `TerminalStateSnapshot` sont explicitement approuvées sans réserve ; les invariants `TSS-INV-009` à `TSS-INV-023` le sont également.
8. Les décisions `FC-DEC-01` à `FC-DEC-07` de l'audit `FinalizationCandidate` sont approuvées sans réserve ; les invariants `FC-INV-009` à `FC-INV-028` le sont également.
9. Les clarifications FC-DEC-08 et FC-DEC-09 sont approuvées sans réserve : `TerminalStateSnapshotHash` copie exactement `TerminalStateSnapshot.PayloadHash` ; `CandidateId` est l'identité durable et la clé d'idempotence de `FinalizationCandidateCommit`, sans `CandidateCommitId` distinct. Les invariants FC-INV-029 et FC-INV-030 sont approuvés.
10. La clarification de périmètre `Molten Ruins` / `Blazing Cave — Lava Behemoth` est approuvée : il s'agit de deux activités distinctes. Cette décision corrige la conflation du référentiel de travail, sans approuver de schéma de résultat, de `OutcomeKind` ni de frontière d'orchestration.
11. Le périmètre produit V1 est approuvé : `Family Brawl` est inclus ; `Family Siege` / « Siège des ruines » est différé et exclu de V1. L'inclusion de Family Brawl ne ratifie pas ses mécaniques détaillées ni ses contrats ; ceux-ci restent à rechercher et à valider séparément. Family Siege reste documenté comme référence potentielle pour une version ultérieure.
12. FB-DEC-01 est approuvée sans réserve : Family Brawl est un événement PvP interserveurs opposant deux familles par confrontation quotidienne, organisé en trois voies (supérieure, centrale, inférieure), chacune résolvant une succession de combats 1v1 sur listes ordonnées ; une voie est gagnée lorsque l'adversaire n'a plus de participants, et la confrontation quotidienne est gagnée avec au moins deux voies sur trois. Les détails de réappariement, d'état conservé entre duels, de debuff de série, de départage, d'éligibilité et de scoring restent ouverts.
13. FB-DEC-02 est approuvée sans réserve : chaque voie maintient deux files ordonnées, une par famille ; le scheduler sélectionne le prochain participant éligible de chaque file pour un duel 1v1 ; le perdant est retiré de la séquence et le vainqueur est réinséré en fin de sa propre file ; la voie continue jusqu'à ce qu'une file n'ait plus de participant éligible. La cadence exacte du scheduler, la sélection simultanée ou séquentielle, les participants temporairement indisponibles et les cas sans vainqueur ordinaire restent à auditer. Aucun comportement de persistance des PV ou autres ressources n'est approuvé par cette décision.
14. FB-DEC-03 est approuvée avec réserve de vérification de version : le vainqueur conserve ses PV restants à la fin d'un duel comme état de PV pour son prochain duel dans la même voie ; sa réintégration dans la file ne déclenche pas une restauration complète des PV. Deux guides communautaires japonais de 2024 corroborent cette mécanique historique, mais son applicabilité à la version Global/Europe actuelle reste à vérifier. Aucun comportement concernant les boucliers, ressources, cooldowns, effets temporaires ou autres états n'est approuvé.
15. FB-DEC-04 est approuvée avec calibration numérique en attente : chaque participant dispose d'un compteur individuel de victoires consécutives dans sa séquence de voie, incrémenté à chaque victoire ; les seuils déclenchent un debuff temporaire ATK/DEF applicable aux combats suivants, sans effet rétroactif sur le duel déclencheur ; le palier le plus élevé remplace le précédent sans cumul additif ; un perdant quitte la séquence selon FB-DEC-02. Les seuils/pourcentages actuels Global/Europe, la réinitialisation entre journées/événements et le stade exact de calcul restent ouverts. La table historique 3/5/7/10+ = 30/50/80/99 % n'est pas normative.
16. FB-DEC-05 est approuvée sans réserve pour SYS-002 V1 : barème ATK/DEF de 3–4 victoires = 15 %, 5–6 = 25 %, 7–9 = 50 %, 10+ = 80 % ; 0–2 = 0 %. Le palier le plus élevé remplace le précédent sans cumul et s'applique aux combats suivants. Le compteur et le debuff sont réinitialisés au début de chaque confrontation quotidienne ; mercredi, jeudi et vendredi sont trois périmètres indépendants. Cette calibration est une décision de game design SYS-002 et ne prétend pas décrire la version Global/Europe actuelle de Legend of Mushroom.
17. MOD-FB-001 est approuvée sans réserve : les réductions Family Brawl ATK et DEF utilisent les groupes indépendants `FAMILY_BRAWL_ATTACK_DEBUFF` et `FAMILY_BRAWL_DEFENSE_DEBUFF`, avec l'opération `GROUP_MULTIPLIER` et des magnitudes en points de base (-1 500, -2 500, -5 000, -8 000 bps). Les groupes sont distincts des groupes globaux ordinaires, appliqués après les contributions statistiques ordinaires, sans mutation des statistiques de base. Le palier supérieur remplace le précédent.
18. MOD-FB-002 est approuvée sans réserve : le malus ATK affecte uniquement les actions offensives dont le `SourceActorId` est le personnage participant ; les attaques et combos Pal sont exclus et conservent la référence ATK effective ordinaire de leur propriétaire sans le groupe Family Brawl. Le malus DEF affecte uniquement le personnage participant lorsqu'il est la cible d'un impact, évalué dynamiquement à l'impact, y compris pour les attaques de Pals adverses. Les snapshots offensifs du joueur capturent l'ATK débuffée à l'engagement ; les actions Pal conservent leurs propres statistiques et snapshots offensifs sous D.13.6 ; la référence ATK du propriétaire utilisée par le calculateur de dégâts Pal exclut le groupe Family Brawl. D.7 indiquant que ce calculateur consomme des snapshots du personnage, la représentation exacte de cette référence contextuelle dans le snapshot/référentiel immuable consommé reste à auditer. Les snapshots existants restent immuables. L'état quotidien reste détenu par Family Brawl hors du `CombatInstance` ; les contributions sont compilées à la création du duel puis nettoyées à sa finalisation. Ces décisions fixent le comportement fonctionnel, mais pas les schémas de données, l'implémentation ni les tests.
19. MOD-FB-003 est approuvée sans réserve : le Modifier Engine reçoit un `StatResolutionContext` contenant `StatSubjectActorId`, `ActionSourceActorId`, `ActionOwnerActorId`, `ActionKind` et `ResolutionPurpose`. Les trois finalités sont `PLAYER_OFFENSE`, `PAL_OWNER_ATTACK_REFERENCE` et `TARGET_DEFENSE_AT_IMPACT`. L'éligibilité des modificateurs est évaluée à partir du contexte complet, sans confondre source et propriétaire. La référence ATK propriétaire utilisée par les dégâts Pal conserve les contributions ordinaires du propriétaire mais exclut `FAMILY_BRAWL_ATTACK_DEBUFF`. La DEF du participant est résolue dynamiquement à l'impact. Les caches statistiques doivent être isolés selon les dimensions contextuelles qui modifient l'ensemble des contributions éligibles ; aucun recalcul ne peut modifier un snapshot existant. Cette décision approuve le contrat fonctionnel de contexte, pas un schéma persistant, une technologie de cache, l'implémentation ou les tests.
20. CLF-016-IS-DEC-006 à IS-DEC-008 sont approuvées sans réserve : ModePolicyArtifactRef est un root immuable indépendant résolu par le modèle A (catalogue versionné non réaffectable) ; ImmutableDependencyManifest impose un manifeste canonique de dépendances directes et une fermeture transitive acyclique vérifiée ; le principe no-dangling-reference interdit la suppression d'un artefact requis par une racine durable conservée. IS-AUD-015 à IS-AUD-017 et les invariants IS-INV-018 à IS-INV-020 sont approuvés dans ces périmètres. Ces décisions n'approuvent ni le schéma InputSet complet ni MOD-FB-005.

## 2. Documents de travail dans le staging

- `decisions/DECISION_SYS-002.D.13.7_CLF-016_MODEL_B_ACCEPTED.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_ABORTED_SEPARATION_ACCEPTED.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FRONTIERES_TRANSACTIONNELLES_APPROUVEES.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_STRUCTURE_7_CLAUSES_APPROVED.md`
- `specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md` — draft 1.2 ; FC-DEC-01 à FC-DEC-09 et FC-INV-009 à FC-INV-030 intégrées ; mapping exact `TerminalStateSnapshotHash` → `TerminalStateSnapshot.PayloadHash` et identité de commit `CandidateId` formalisés ; la traçabilité des payloads de sortie propres aux modes reste à fermer. CP-DEC-01 à CP-DEC-08, ABR-DEC-01 à ABR-DEC-08 et TSS-DEC-01 à TSS-DEC-07 intégrées ; CombatAbortRecord et TerminalStateSnapshot ont passé leur revue de cohérence ; CombatCheckpoint reste à revoir.
- `specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md` — draft 0.4 ; schéma fonctionnel checkpoint aligné.
- `specifications/AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md` — audit 0.2 ; CP-AUD-001 à CP-AUD-009 acceptés et intégrés ; CP-INV-013 à CP-INV-025 approuvés.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md` — décision propriétaire formalisée.
- `specifications/AUDIT_CLF-016_TERMINALSTATESNAPSHOT_DRAFT.md` — audit 0.2 ; TSS-DEC-01 à TSS-DEC-07 approuvées sans réserve ; TSS-INV-009 à TSS-INV-023 approuvés et intégrés ; revue de cohérence logique passée.
- `specifications/AUDIT_CLF-016_FINALIZATIONCANDIDATE_DRAFT.md` — audit 1.0 ; FC-DEC-01 à FC-DEC-09 approuvées sans réserve ; FC-INV-009 à FC-INV-030 approuvés ; FC-AUD-008 et FC-AUD-009 résolus ; FC-AUD-010 reste ouvert (traçabilité des payloads de sortie par mode).
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FINALIZATIONCANDIDATE_FC-DEC-07_APPROVED.md` — décision propriétaire formalisée.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FINALIZATIONCANDIDATE_FC-DEC-08_09_APPROVED.md` — FC-DEC-08 / FC-DEC-09 approuvées ; FC-INV-029 / FC-INV-030.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_GAME_MODE_SCOPE_CLARIFICATION_APPROVED.md` — clarification approuvée : Molten Ruins et Blazing Cave / Lava Behemoth sont deux activités distinctes ; les contrats de résultat restent à définir.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_GAME_MODE_SCOPE_V1_APPROVED.md` — décision approuvée de périmètre produit V1 : Family Brawl inclus ; Family Siege / « Siège des ruines » différé hors V1.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-01_APPROVED.md` — structure fonctionnelle Family Brawl approuvée ; audit détaillé toujours ouvert.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-02_LANE_SURVIVOR_QUEUE_APPROVED.md` — modèle fonctionnel des deux files ordonnées approuvé ; détails du scheduler et cas limites encore ouverts.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-03_HP_CARRY_OVER_APPROVED.md` — conservation des PV restants du vainqueur approuvée ; applicabilité à la version Global/Europe actuelle à vérifier.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-04_CONSECUTIVE_WIN_DEBUFF_MECHANISM_APPROVED.md` — mécanisme de compteur individuel et debuff ATK/DEF approuvé ; calibration numérique et reset scope en attente.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-05_DEBUFF_CALIBRATION_AND_DAILY_RESET_APPROVED.md` — barème V1 15/25/50/80 % et reset quotidien du compteur/debuff approuvés sans réserve.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-001_INDEPENDENT_MULTIPLICATIVE_GROUPS_APPROVED.md` — groupes multiplicatifs indépendants Family Brawl, magnitudes en bps et ordre d'agrégation approuvés.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-002_ACTOR_SCOPE_PAL_EXCLUSION_AND_SNAPSHOT_APPROVED.md` — portée ATK/DEF, exclusion offensive des Pals, snapshots et cycle de vie quotidien approuvés.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-003_CONTEXTUAL_STAT_RESOLUTION_APPROVED.md` — contrat `StatResolutionContext`, finalités de résolution, éligibilité contextuelle et isolation des caches approuvés.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-004_PARTICIPANT_DAILY_STATE_AND_IDEMPOTENT_LANE_TRANSITIONS_APPROVED.md` — décision MOD-FB-004 approuvée : contrats logiques d'état quotidien participant, initialisation/reset atomiques et application exactement une fois des résultats de duel.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-006_MODE_POLICY_ARTIFACT_REFERENCE_APPROVED.md` — ModePolicyArtifactRef obligatoire, root séparé et catalogue immuable versionné (modèle A).
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-007_IMMUTABLE_DEPENDENCY_MANIFEST_APPROVED.md` — manifeste des dépendances directes, ordre canonique et fermeture transitive acyclique.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-008_NO_DANGLING_ARTIFACT_RETENTION_APPROVED.md` — garantie logique de conservation sans référence pendante.
- `specifications/PROPOSAL_SYS-002.D.13.7_CLF-016_MOD_FB-004_PARTICIPANT_DAILY_STATE_AND_IDEMPOTENT_LANE_TRANSITIONS.md` — proposition source conservée et marquée approuvée.
- `specifications/PROPOSAL_SYS-002.D.13.7_CLF-016_MOD_FB-005_FAMILY_BRAWL_COMBAT_INITIALIZATION_CONTRACT.md` — proposition MOD-FB-005 : payload initial immuable Family Brawl, liaison ParticipantId/FamilyQueueId/ActorId, capture des révisions et paliers ; la référence de roster a été corrigée dans le draft vers un type de payload immuable distinct d'ImmutableInputReference. La dépendance de cycle de vie est résolue par FB-DEC-07, mais la proposition reste non approuvée et sa revue de compatibilité CLF-016 dépend du contrat générique InputSet.
- `specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md` — audit 0.6 ; IS-DEC-001 à IS-DEC-008 approuvées ; IS-AUD-015 à IS-AUD-017 clôturés dans les limites des décisions ; les autres questions du contrat générique InputSet restent ouvertes.
- `specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md` — proposition 0.6 ; approbation partielle IS-DEC-001 à IS-DEC-008 ; les invariants IS-INV-018 à IS-INV-020 sont approuvés ; le schéma InputSet complet et MOD-FB-005 restent non approuvés.
- `specifications/AUDIT_FAMILY_BRAWL_RESEARCH_DRAFT.md` — audit de recherche draft 1.4 ; revue versionnée des sources Legend of Mushroom ajoutée au 17 décembre 2026. Les décisions FB-DEC-01 à FB-DEC-07 et MOD-FB-001/002/003/004 restent approuvées ; MOD-FB-005 reste non approuvée. Les nouvelles observations externes ne créent aucune règle SYS-002 : divergences de debuff selon région/version, interaction ATK des Pals, HP carry-over historique, scheduler, troisième voie et ressources persistantes sont tracés avec leur niveau de preuve.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FINALIZATIONCANDIDATE_FC-DEC-06_APPROVED.md` — décision propriétaire formalisée.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FINALIZATIONCANDIDATE_FC-DEC-05_APPROVED.md` — décision propriétaire formalisée.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FINALIZATIONCANDIDATE_FC-DEC-04_APPROVED.md` — décision propriétaire formalisée.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FINALIZATIONCANDIDATE_FC-DEC-03_APPROVED.md` — décision propriétaire formalisée.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FINALIZATIONCANDIDATE_FC-DEC-01_02_APPROVED.md` — décisions propriétaire formalisées.
- `specifications/AUDIT_CLF-016_COMBATABORTRECORD_DRAFT.md` — audit 0.5 ; ABR-DEC-01 à ABR-DEC-08 approuvées sans réserve ; ABR-AUD-001 à ABR-AUD-008 acceptés et intégrés ; ABR-INV-011 à ABR-INV-019 / ABR-INV-021 à ABR-INV-025 approuvés ; ABR-INV-020 hérite de CP-INV-023 approuvé. Revue de cohérence post-intégration passée le 16 décembre 2026.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATABORTRECORD_ABR-DEC_APPROVED.md` — décision propriétaire formalisée.

## 3. État de validation

| Élément | Statut |
|---|---|
| CLF-016-IS-DEC-001 à IS-DEC-008 | `approved_without_reservation` dans les périmètres explicites de chaque décision |
| IS-AUD-015 à IS-AUD-017 | `approved_and_closed_within_decision_scope` |
| InputSet audit 0.6 | `under_audit; partial_owner_approval` |
| InputSet proposal 0.6 | `proposed_for_owner_review; partial_owner_approval` |
| IS-INV-018 à IS-INV-020 | `approved` |
| `SYS-002.D.13.1` à `D.13.6` | `functionally_specified` |
| `SYS-002.D.13.7` | `under_audit` |
| Modèle B | `approved` |
| Séparation `ABORTED` / `CombatOutcome` | `approved` |
| Cinq décisions transactionnelles | `approved` |
| Structure des clauses CLF-016-R01 à R07 | `approved` |
| Corps normatif détaillé R01 à R07 | `pending_detailed_validation` |
| Décisions CP-DEC-01 à CP-DEC-08 | `approved` |
| Invariants CP-INV-013 à CP-INV-025 | `approved` |
| Schéma `CombatCheckpoint` draft 0.2 | `pending_coherence_review` |
| Décisions ABR-DEC-01 à ABR-DEC-08 | `approved` |
| Audit ABR-AUD-001 à ABR-AUD-008 | `accepted_and_integrated` |
| Invariants ABR-INV-011 à ABR-INV-019 et ABR-INV-021 à ABR-INV-025 | `approved` |
| ABR-INV-020 | `inherited_approved_from_CP-INV-023` |
| Schéma `CombatAbortRecord` dans les données draft 0.5 | `coherence_review_passed` |
| Décisions TSS-DEC-01 à TSS-DEC-07 | `approved` |
| Invariants TSS-INV-009 à TSS-INV-023 | `approved` |
| Schéma `TerminalStateSnapshot` dans les données draft 0.5 | `coherence_review_passed` |
| Audit `FinalizationCandidate` 1.0 | `owner_arbitration_complete; coherence_review_partial` |
| FC-DEC-01 à FC-DEC-09 | `approved` |
| Clarification de périmètre Molten Ruins / Blazing Cave | `approved` |
| Périmètre produit V1 — Family Brawl / Family Siege | `approved` |
| Family Brawl FB-DEC-01 — structure fonctionnelle | `approved` |
| Family Brawl FB-DEC-02 — Lane Survivor Queue | `approved` |
| Family Brawl FB-DEC-06 — Lane Sequence and Family Queue Identity | `approved_without_reservation` |
| Family Brawl FB-DEC-07 — Daily Confrontation Lifecycle | `approved_without_reservation` |
| FB-AUD-001 — detailed scheduler semantics | `partially_resolved; details_open` |
| FB-AUD-002 — winner HP carry-over | `approved_with_version_verification_caveat; current_version_unverified` |
| FB-AUD-003 — consecutive-win debuff | `owner_calibration_approved; daily_reset_approved; FB-DEC-07_lifecycle_admission_approved; MOD-FB-001_002_003_004_approved; MOD-FB-005_proposed_not_approved; initialization_and_cross_contract_review_open` |
| MOD-FB-001 — independent Family Brawl modifier groups | `approved` |
| MOD-FB-002 — actor/target scope, Pal exclusion and snapshots | `approved` |
| MOD-FB-003 — contextual stat resolution and cache isolation | `approved` |
| MOD-FB-004 — participant daily-state schema and idempotent lane transitions | `approved; lifecycle extended by FB-DEC-07` |
| MOD-FB-005 — Family Brawl combat initialization payload and participant/actor binding | `proposed_for_owner_review; not_approved; lane_queue_identity_resolved_by_FB-DEC-06` |
| Audit détaillé Family Brawl | `under_audit` |
| Family Brawl research audit draft 1.4 | `working_draft; version_aware_external_evidence_review_added; no_new_owner_decisions; MOD-FB-005_proposed_not_approved; current_Global_debuff_values_unverified; Pal_ATK_source_divergence_flagged; cross_duel_resource_persistence_open; completion_predicate_open` |
| FC-INV-009 à FC-INV-030 | `approved` |
| `FinalizationCandidate` draft 1.2 | `owner_decisions_approved; snapshot_hash_mapping_integrated; candidate_commit_identity_integrated; mode_payload_traceability_pending; coherence_review_pending` |
| `CombatResult` | `pending_audit` |
| Tests T001–T046 | `proposed_not_ratified_not_executed` |
| Contrat global CLF-016 | `pending_validation` |
| Implémentation | `not_started` |
| Tests exécutés | `not_executed` |
| Publication canonique GitHub | Non effectuée ; `main` intacte |
| Documents de travail GitHub | Commit/push sur branche dédiée |

## 4. Prochaine action exacte

Arbitrage `CombatCheckpoint` terminé : les huit décisions sont approuvées ; le schéma draft 0.2 reste en revue de cohérence. Arbitrage `CombatAbortRecord` terminé : ABR-DEC-01 à ABR-DEC-08 sont approuvées sans réserve, l'audit 0.5 et le schéma de données draft 0.5 intègrent les décisions et invariants approuvés ; la revue de cohérence post-intégration est passée. Audit `TerminalStateSnapshot` clôturé au niveau du schéma logique : TSS-DEC-01 à TSS-DEC-07 approuvées sans réserve, TSS-INV-009 à TSS-INV-023 intégrés, revue de cohérence passée contre la séquence CLF-006 approuvée. Arbitrage `FinalizationCandidate` : FC-DEC-01 à FC-DEC-09 sont approuvées sans réserve ; FC-INV-009 à FC-INV-030 sont intégrés dans le schéma draft 1.2. La revue post-intégration a confirmé la continuité de `ResultVersionCandidate` vers `CombatResult.ResultVersion`, la résolution immuable de `CalculationProfileVersion`, l'alignement du commit candidat sur l'étape 4 de CLF-006 / R06, l'usage du contrat global d'intégrité, le mapping exact `TerminalStateSnapshotHash` vers `TerminalStateSnapshot.PayloadHash` et l'identité durable de commit portée par `CandidateId`. FC-AUD-008 et FC-AUD-009 sont résolus. La clarification propriétaire approuvée sur le périmètre de jeu établit que `Molten Ruins` (donjon PvE à cinq étapes de boss successifs) et `Blazing Cave / Lava Behemoth` (activité de boss associée à la famille, avec classement de dégâts et récompenses familiales) sont deux activités distinctes ; la référence erronée qui les fusionnait est abandonnée. FC-AUD-010 reste ouvert : cette clarification résout la conflation des références de jeu, mais les contrats de payload de sortie propres aux modes doivent encore être identifiés et vérifiés contre `OutcomePayload.PayloadType` et `PayloadSchemaVersion`, sans les confondre avec les entrées `ModeOutcomeInputs` du snapshot. Prochaine action exacte, mise à jour le 17 décembre 2026 : auditer et faire arbitrer le schéma générique InputSet et l'enveloppe ModeInitializationInputs avant d'intégrer une extension Family Brawl. FC-AUD-010 (payloads de sortie par mode), la cohérence finale de FinalizationCandidate et l'audit CombatResult restent des chantiers distincts à reprendre ensuite. Le périmètre produit V1 est également fixé : Family Brawl est inclus, Family Siege / « Siège des ruines » est différé hors V1 ; ne pas produire de contrats CLF-016 V1 pour Family Siege. L'audit fonctionnel Family Brawl est en cours après approbation de FB-DEC-01. Le draft 0.1 est enregistré. FB-DEC-02 a approuvé le modèle de deux files ordonnées : sélection du prochain éligible de chaque file, duel 1v1, élimination du perdant et réinsertion du vainqueur en fin de sa file. FB-AUD-001 reste partiellement résolu : cadence et détails de sélection du scheduler, indisponibilités et cas sans vainqueur ordinaire restent ouverts. FB-DEC-03 est approuvée avec réserve de vérification de version. FB-DEC-04 approuve le mécanisme de compteur individuel par participant et de debuff ATK/DEF sur les combats suivants. FB-DEC-05 est maintenant approuvée sans réserve pour SYS-002 V1 : 0–2 victoires = 0 % ; 3–4 = 15 % ; 5–6 = 25 % ; 7–9 = 50 % ; 10+ = 80 % sur ATK et DEF. Le palier supérieur remplace le précédent sans cumul. Le compteur et le debuff sont réinitialisés au début de chaque confrontation quotidienne ; mercredi, jeudi et vendredi sont des périmètres indépendants. Le draft Family Brawl est maintenant en 1.2, intégrant les décisions FB-DEC-01 à FB-DEC-06 et MOD-FB-001 à MOD-FB-004, la revue de cohérence inter-systèmes et la proposition MOD-FB-005 (non approuvée). FB-DEC-06 fixe un LaneSequenceId commun à la lane complète et deux FamilyQueueId distincts, un par famille. Le barème historique japonais 30/50/80/99 % et les divergences AppMedia restent documentés comme recherche sur Legend of Mushroom ; ils ne sont pas les règles de SYS-002. La version Global/Europe actuelle du jeu source et son reset quotidien restent non vérifiés, sans effet sur la décision propriétaire SYS-002. MOD-FB-001, MOD-FB-002, MOD-FB-003 et MOD-FB-004 sont maintenant approuvées. FB-DEC-06 est également approuvée sans réserve : `LaneSequenceId` identifie une lane complète, avec deux `FamilyQueueId` distincts. Les contrats fonctionnels des groupes de modificateurs, de la portée acteur/cible, de la résolution contextuelle, des snapshots, de l'état quotidien participant, du reset par nouveau périmètre quotidien et de l'application exactement une fois des résultats sont normatifs. Prochaine action exacte : spécifier et faire approuver le contrat générique InputSet avant l'arbitrage final de MOD-FB-005. FB-DEC-06 a résolu l'identité lane/file : un `LaneSequenceId` commun identifie la lane complète et ses deux `FamilyQueueId` distincts. FB-DEC-07 a résolu la transition `READY → IN_PROGRESS` et la condition d'admission des duels suivants. Restent à auditer et arbitrer le schéma complet de `InputSet`, le placement de `ModeInitializationInputs`, la séparation `InputSetSchemaVersion` / `PayloadSchemaVersion` / `ModePolicyVersion`, la portée de `InputSetHash` et le type de référence du roster. Si MOD-FB-005 est approuvée, intégrer la décision et ses invariants, puis auditer séparément le pont de snapshot immuable entre `PAL_OWNER_ATTACK_REFERENCE` et le snapshot du personnage consommé par D.7. Fermer ensuite la provenance des PV reportés, les réaffectations de voie, les résultats sans vainqueur et la causalité des actions réfléchies/détachées. Poursuivre FB-AUD-004 sur les autres ressources de combat (boucliers, énergie, cooldowns, invocations et effets temporaires). Terminer Family Brawl avant l'audit du catalogue V1. La revue de cohérence de `CombatCheckpoint` reste un point distinct à fermer avant validation globale.

## 5. Continuité et publication

La v1.3.0 reste immuable. Le dépôt `TheoChastrePradat/SYS-002-Game-Development` a été vérifié via le connecteur GitHub : branche par défaut `main`, commit `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`, droits `push` et `admin`. Les artefacts de travail sont conservés dans le staging de la Library et dans la branche GitHub `docs/clf-016-recovery-drafts-2026-12-16`. Les documents de travail ont été commit/push sur cette branche ; `main` et la version canonique v1.3.0 restent inchangées. Aucun pull request ni nouvelle version canonique n'a été créé. Le tip courant est consultable sur la branche de travail ; le SHA n'est pas figé dans cette passation afin d'éviter une référence rapidement périmée. Ne pas demander au propriétaire de répéter les décisions déjà consignées.

## 6. Reprise du 17 décembre 2026 — FB-DEC-07

Le propriétaire a approuvé FB-DEC-07 sans réserve. La décision fixe `READY` comme état avant toute admission, puis impose que l'admission durable du premier duel — avec `InputSet` immuable, `InputSetHash` vérifié et checkpoint `GENESIS` utilisable — et la transition `READY → IN_PROGRESS` forment une frontière logique atomique et idempotente. En cas d'échec avant admission, le statut reste `READY`, sans mutation des files ni des séries. En `IN_PROGRESS`, des duels éligibles peuvent être admis dans les trois lanes, sans ordre global imposé ; dans une lane, le duel suivant utilise l'état de file résultant du dernier résultat committé et appliqué. Un incident après admission ne ramène pas la confrontation à `READY`. `COMPLETED` interdit les nouvelles admissions, mais son prédicat de terminaison et l'agrégation du résultat quotidien restent ouverts.

La décision FB-DEC-07 a été créée dans `decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-07_DAILY_CONFRONTATION_LIFECYCLE_APPROVED.md`. MOD-FB-004, sa décision et sa proposition source ont été alignées ; MOD-FB-005 reste une proposition non approuvée et sa revue de compatibilité CLF-016 reste à conduire. L'audit Family Brawl passe en draft 1.3. Implémentation `not_started`, tests `not_executed`, GDD canonique v1.3.0 et branche `main` inchangés.


## 7. Reprise du 17 décembre 2026 — audit InputSet

L'audit CLF-016-IS-AUD-001 draft 0.1 et la proposition CLF-016-IS-PROP-001 draft 0.1 sont enregistrés sur la branche de travail. Le constat principal est que CLF-016 référence InputSetId, InputSetHash, InputSetSchemaVersion et CommandStreamId, mais ne définit pas encore le record InputSet complet. Le GDD canonique D.13.3.7 / SCHED-018 fournit déjà le socle DeterministicCombatInput ; CP-AUD-002 précise le minimum à préserver. La proposition matérialise ce socle, sépare le contenu initial immuable du CommandStream append-only, définit les dimensions de version et la cohérence attendue du checkpoint GENESIS, puis propose une enveloppe typée de payload d'initialisation par mode.

Dix constats IS-AUD-001 à IS-AUD-010 sont enregistrés. Une correction importante a été intégrée au draft MOD-FB-005 : ParticipantRosterSnapshotRef utilise désormais le type proposé ImmutableTypedPayloadReference, distinct d'ImmutableInputReference, qui est réservé à la référence InputSet et porte CommandStreamId. Le nom et le contrat définitifs de ce type restent soumis à l'approbation du contrat générique.

Aucune décision propriétaire n'a été créée pour ce nouvel axe. La proposition InputSet reste non approuvée, n'est pas intégrée dans SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md, et ne modifie ni le GDD canonique v1.3.0 ni main. MOD-FB-005 reste non approuvée. Implémentation not_started ; tests not_executed.


## 8. Reprise du 17 décembre 2026 — CLF-016-IS-DEC-001 et audit du groupe 2

Le propriétaire a approuvé sans réserve CLF-016-IS-DEC-001. La décision approuve : (1) `InputSetId` comme identité opaque, immuable et idempotente, avec conflit d'intégrité si un même identifiant reçoit un contenu canonique différent ; (2) la réutilisation de `CombatId` sans alias concurrent ; (3) la réutilisation du `VersionEnvelope` existant, avec égalité exacte des champs sémantiques entre InputSet et CombatCheckpoint, tandis que leurs `SchemaVersion` restent indépendantes. La décision ne valide pas le schéma InputSet complet.

La décision est enregistrée dans `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-001_INPUTSET_IDENTITY_AND_VERSION_ENVELOPE_APPROVED.md`. L'audit et la proposition sont mis à jour ; l'audit est en draft 0.3 et la proposition en draft 0.3 avec approbation partielle. Les autres éléments restent non approuvés.

Le groupe suivant porte sur `ConfigurationSnapshotRef` et `CombatRandomContext`. Les constats IS-AUD-012 à IS-AUD-014 sont ajoutés à l'audit draft 0.3 ; la proposition passe en draft 0.3. L'audit précise la nécessité d'un artefact de configuration immuable et closure-complete, la distinction entre `ConfigurationVersion` et `PayloadSchemaVersion`, ainsi que l'égalité `PayloadHash = VersionEnvelope.ConfigurationHash`. Il précise également la séparation du seed et de l'identité du registre RNG durable, le mapping vers `CombatRandomDecisionKey`, et la distinction entre `DecisionOrdinal` et `DecisionLedgerOrdinal`, ainsi que l'incohérence de nommage `StableDecisionKey` / `CombatRandomDecisionKey` à résoudre. La résolution immuable de l'artefact ModePolicy, l'empreinte du préfixe RNG vide à GENESIS et la politique de génération du seed restent ouvertes.

Statuts : implémentation `not_started` ; tests `not_executed`; GDD canonique v1.3.0 inchangé ; branche `main` inchangée ; MOD-FB-005 non approuvée.


## 9. Reprise du 17 décembre 2026 — approbation IS-DEC-002 à IS-DEC-005

Le propriétaire a approuvé sans réserve les quatre décisions du groupe 2 :

- **IS-DEC-002 — ConfigurationSnapshotRef :** réutilisation de la forme logique `ImmutableTypedPayloadReference`, égalité exacte `PayloadHash = VersionEnvelope.ConfigurationHash`, distinction entre version sémantique et version de schéma, fermeture transitive des dépendances immuables et exclusion du locator physique de `InputSetHash`.
- **IS-DEC-003 — CombatRandomContext :** capture immuable de `CombatSeed` et `DecisionLedgerId`, conservation exacte des octets de seed et gouvernance de leur interprétation par `RngAlgorithmVersion`.
- **IS-DEC-004 — Random Decision Ledger :** registre durable séparé de l'InputSet et du checkpoint, identité exactement liée au curseur GENESIS, préfixe committé vide à GENESIS et absence de `LastCommittedDecisionOrdinal`.
- **IS-DEC-005 — RNG Decision Key :** réutilisation directe de `CombatRandomDecisionKey` du GDD D.13.3, distinction entre `DecisionKey`, `DecisionId`, `DecisionOrdinal` et `DecisionLedgerOrdinal`, idempotence clé/résultat et attribution déterministe indépendante du logging et de l'ordre des callbacks.

Les quatre décisions sont enregistrées individuellement dans `decisions/` et les documents de travail sont alignés. L'audit InputSet passe en draft 0.4 ; la proposition InputSet passe en draft 0.4 avec approbation partielle. Le schéma de données CLF-016 passe en draft 1.3 : `CommittedRandomDecisionRecord.DecisionKey` utilise désormais `CombatRandomDecisionKey`.

### Points explicitement ouverts

1. Fermeture de configuration : schéma/serialization exact du manifeste, garantie opérationnelle de rétention et placement de l'artefact immuable ModePolicy (dans la fermeture ou référencé séparément).
2. Représentation d'intégrité du préfixe RNG vide à GENESIS.
3. Politique de génération d'un nouveau `CombatSeed`.

Les autres points encore ouverts de la proposition demeurent également non approuvés : couverture complète du record InputSet, sous-structure initiale, cardinalité/présence du payload de mode, champ `PayloadBody`, mapping de cycle de vie GENESIS/PREPARING/RUNNING et des entrées invalides, canonicalisation globale, curseurs initiaux, schéma du command stream et représentation/stockage physiques. MOD-FB-005 reste non approuvée.

Statuts inchangés : implémentation `not_started` ; tests `not_executed` ; GDD canonique v1.3.0 inchangé ; branche `main` inchangée. Aucun schéma InputSet complet n'est encore intégré comme contrat normatif.


## 10. Reprise du 17 décembre 2026 — audit de la fermeture des dépendances et de ModePolicy

L'audit du premier axe de clôture de IS-DEC-002 a été poursuivi. L'audit InputSet passe en draft 0.5 et la proposition de schéma InputSet en draft 0.5. Aucun nouveau choix n'est encore approuvé par le propriétaire.

### Constat et recommandation

- `ConfigurationVersion` / `ConfigurationHash` et `ModePolicyId` / `ModePolicyVersion` sont des dimensions distinctes. Le contrat Family Brawl approuvé attribue la politique au `FamilyBrawlDailyConfrontation`, qui épingle le couple sémantique mais ne stocke actuellement pas de référence d'artefact.
- Inclure l'artefact ModePolicy dans la fermeture de `ConfigurationSnapshotRef` ferait dépendre `ConfigurationHash` des changements de politique métier et couplerait deux autorités/versionnements indépendants.
- La proposition draft 0.5 recommande donc un second root obligatoire dans `InputSet`, `ModePolicyArtifactRef: ImmutableTypedPayloadReference`, indépendant de `ConfigurationSnapshotRef`. Le contenu résolu doit déclarer exactement le même `ModePolicyId` / `ModePolicyVersion` que `VersionEnvelope` et la portée quotidienne/événementielle.
- Pour ne pas amender implicitement MOD-FB-004, la proposition prévoit un résolveur/catalogue immuable : chaque paire exacte `(ModePolicyId, ModePolicyVersion)` correspond à une seule référence d'artefact. Le InputSet capture cette référence ; la reprise n'interroge pas le catalogue courant. Si cette garantie n'est pas retenue, l'ajout du ref à `FamilyBrawlDailyConfrontation` exigera une décision d'amendement séparée.
- Chaque root immuable (configuration et ModePolicy) porte un manifeste de dépendances directes, canoniquement ordonné et hashé dans son contenu. La fermeture transitive est vérifiée récursivement ; les cycles et dépendances dynamiques/non épinglées échouent fermés.
- La rétention proposée interdit toute suppression tant qu'un root ou enregistrement durable conservé référence directement ou transitivement l'artefact. Les durées, SLA, réplication et tiers d'archivage restent des décisions opérationnelles distinctes.

### Nouveaux constats

- `IS-AUD-015` — identité et placement de l'artefact ModePolicy.
- `IS-AUD-016` — schéma logique du manifeste de dépendances et fermeture récursive.
- `IS-AUD-017` — garantie de rétention sans référence pendante.

Les décisions potentielles à faire approuver séparément sont : `IS-DEC-006` (ModePolicyArtifactRef et résolution), `IS-DEC-007` (manifeste et fermeture récursive) et `IS-DEC-008` (rétention sans référence pendante). Elles ne sont pas créées comme décisions approuvées à ce stade.

Statuts inchangés : implémentation `not_started` ; tests `not_executed` ; GDD canonique v1.3.0 inchangé ; branche `main` inchangée ; MOD-FB-005 non approuvée.


## 11. Reprise du 17 décembre 2026 — approbation IS-DEC-006 à IS-DEC-008

Le propriétaire a approuvé sans réserve les trois décisions du groupe 3 de l'audit InputSet :

- **CLF-016-IS-DEC-006 — ModePolicyArtifactRef :** ajout obligatoire d'un root immuable indépendant de ConfigurationSnapshotRef. Le modèle A est retenu : un catalogue/résolveur immuable et versionné associe chaque couple exact (ModePolicyId, ModePolicyVersion) à une seule ImmutableTypedPayloadReference non réaffectable. La portée quotidienne/événementielle résout ce couple lors de son initialisation ; chaque InputSet capture la référence exacte. La restauration et le rejeu utilisent la référence capturée et ne consultent jamais un catalogue courant. MOD-FB-004 n'est pas amendée.
- **CLF-016-IS-DEC-007 — ImmutableDependencyManifest :** chaque artefact typé immuable avec dépendances externes porte un manifeste embarqué de dépendances directes. Les entrées sont canoniquement ordonnées par la représentation en octets de DependencyKey ; le manifeste fait partie du contenu canonique et du PayloadHash du parent ; les dépendances sont vérifiées récursivement ; le graphe est acyclique ; les dépendances absentes, mutables, non versionnées, non supportées ou dont le hash diverge échouent fermés. ConfigurationSnapshotRef et ModePolicyArtifactRef restent deux roots indépendants.
- **CLF-016-IS-DEC-008 — No-Dangling-Reference Retention :** tout artefact immuable et toute sa fermeture transitive restent récupérables et vérifiables tant qu'un enregistrement durable conservé en dépend. La suppression/collecte est interdite tant qu'une racine conservée le référence directement ou indirectement. Les durées, tiers d'archivage, réplication, RPO/RTO et SLA restent des décisions opérationnelles distinctes.

Les trois décisions sont formalisées individuellement dans decisions/. L'audit InputSet passe en draft 0.6 ; la proposition InputSet passe en draft 0.6 avec approbation partielle. IS-AUD-015 à IS-AUD-017 sont clôturés dans les limites explicites des décisions. Les invariants IS-INV-018 à IS-INV-020 sont approuvés. Le schéma InputSet complet reste non approuvé ; MOD-FB-005 reste non approuvée.

### Statuts et frontières inchangés

- Implémentation : not_started.
- Tests : not_executed.
- Scénarios d'acceptation InputSet : propositions non ratifiées comme tests et non exécutées.
- GDD canonique v1.3.0 : inchangé.
- Branche main : inchangée.
- Publication canonique : aucune.
- Branche de travail : docs/clf-016-recovery-drafts-2026-12-16.

### Prochaine action

Poursuivre l'audit des points génériques InputSet qui restent ouverts : couverture complète de l'état initial et mapping vers les schémas D.13.1–D.13.6, cardinalité et règle de présence du payload de mode, préimage complète InputSetHash/canonicalisation, contrat de CommandStream, curseurs GENESIS, et disposition des erreurs avant RUNNING. Ne pas approuver MOD-FB-005 avant clôture et revue de compatibilité de ce contrat générique.

La recherche Legend of Mushroom constitue un axe de travail distinct : ses observations restent des preuves externes versionnées/régionalisées et ne deviennent des règles SYS-002 qu'après arbitrage propriétaire explicite.


## 12. Reprise du 17 décembre 2026 — revue de recherche Legend of Mushroom

L'audit de recherche Family Brawl passe en draft 1.4. Une revue externe versionnée a été ajoutée à partir des sources Global/English et japonaises disponibles. Cette revue est non normative : elle ne crée ni ne modifie aucune décision propriétaire SYS-002.

### Faits et indices nouvellement documentés

- Le listing App Store Global/English UK/US affiche la version 2.0.89 au 17 décembre 2026 ; le snapshot App Store français retrouvé affichait 2.0.87 et peut être en retard. Le build exact installé sur un compte/appareil français reste à vérifier. Le listing japonais affiche 2.0.64 ; la dernière note Family Brawl spécifique visible est l'optimisation de l'explication des règles en 2.0.42 (26 août 2025). Les notes Global/English visibles ne signalent pas de changement Family Brawl spécifique ; cela ne prouve pas l'absence de changements serveur ou de règles non publiées.
- Le guide Altema mis à jour le 1er septembre 2026 confirme le seuil de 20 membres, la photographie d'appartenance au lundi 24:00, les combats du mercredi au vendredi de 20:00 à 22:00, trois voies et la victoire quotidienne à deux voies sur trois.
- Le guide de chef de clan japonais du 9 mars 2024 décrit des duels initiaux lancés à intervalles d'une minute, puis la poursuite immédiate de la séquence des survivants après le dernier duel initial. Cette cadence reste historique et non vérifiée sur Global/Europe actuel.
- Un guide japonais du 27 mars 2024 affirme explicitement que le vainqueur conserve ses PV courants pour le duel suivant. L'applicabilité à Global/Europe actuel et le reset entre journées ne sont pas confirmés.
- Les sources de debuff sont contradictoires : la capture d'écran historique de l'aide en jeu reproduite dans un guide japonais du 9 mars 2024 montre 3/5/7/10+ victoires = 30/50/80/99 % ; AppMedia donne 30/50/80/90 % ; le wiki japonais mis à jour en août 2025 donne 3/4/5 = 30/50/80 % ; un fil Reddit Global de juillet 2025 rapporte de façon anecdotique 15 % à 3 victoires et 25 % à 4. Les valeurs actuelles Global/Europe restent inconnues.
- Le résumé GameDB publié le 22 janvier 2025 pour la maintenance du 23 janvier indique qu'un ajustement de combat antérieur avait rendu les attaques Pal sensibles aux changements d'ATK du personnage propres au contenu ; la maintenance du 23 janvier a ensuite supprimé l'effet distinct de réduction des dégâts Pal causé par les debuffs en Family Brawl et Mushroom Parking. La note ne date pas la modification antérieure ni ne détaille son chemin de calcul. L'App Store japonais confirme indépendamment la suppression dans la version 2.0.34 du 14 février 2025. Cela suggère une interaction indirecte via l'ATK propriétaire, sans pénalité Pal spécifique supplémentaire, en divergence potentielle avec MOD-FB-002/003. Les décisions approuvées ne sont pas modifiées.
- Altema indique que gagner les trois voies rapporte plus de points que d'en gagner deux. Cela suggère que la troisième voie conserve une valeur après que la condition de victoire à deux voies est atteinte ; le prédicat COMPLETED et l'agrégation restent ouverts.
- Aucune source fiable n'établit la persistance entre duels des boucliers, énergie, cooldowns, invocations, effets temporaires, schedules Pal, ni les règles ordinaires de timeout/draw/abort.

### Prochaines questions à arbitrer séparément

1. Vérification actuelle Global/Europe du carry-over PV et des resets journaliers.
2. Calibration source du debuff (seuils, magnitudes, paliers, reset) et comparaison avec FB-DEC-05.
3. Décision éventuelle d'amendement ou de divergence assumée pour le traitement des attaques Pal sous Family Brawl ATK debuff, en tenant compte de MOD-FB-002/003.
4. Ressources et effets persistants entre duels et journées.
5. Complétion de la troisième voie, scoring et finalisation quotidienne.
6. Cadence exacte du scheduler et cas sans vainqueur.
7. Capacité actuelle des voies/familles et règles d'assignation automatique sur Global/Europe.

Les décisions déjà approuvées restent inchangées. Implémentation not_started ; tests not_executed ; GDD canonique v1.3.0 et branche main inchangés.
