# Passation — SYS-002 / Mush
## État après approbation de `FinalizationCandidate`

**Date :** 16 décembre 2026  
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
- `specifications/AUDIT_FAMILY_BRAWL_RESEARCH_DRAFT.md` — audit de recherche draft 0.2 ; FB-DEC-01/02/03 approuvées ; FB-AUD-001 partiellement résolu ; FB-AUD-002 approuvé avec vérification de version Global/Europe en attente ; FB-AUD-003 : existence du debuff ATK/DEF confirmée, mais barèmes contradictoires (capture UI 2024 : 3/5/7/10+ = 30/50/80/99 %, AppMedia : 90 % à 10, Kinoko Wiki : seuils 3/4/5, témoignage Global 2025 : 15/25 %) ; calibrage Global/Europe actuel et sémantique du compteur non validés.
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
| FB-AUD-001 — detailed scheduler semantics | `partially_resolved; details_open` |
| FB-AUD-002 — winner HP carry-over | `approved_with_version_verification_caveat; current_version_unverified` |
| FB-AUD-003 — consecutive-win debuff | `mechanic_confirmed; numeric_conflict; current_version_verification_pending` |
| Audit détaillé Family Brawl | `under_audit` |
| Family Brawl research audit draft 0.1 | `working_draft; owner_arbitration_pending` |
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

Arbitrage `CombatCheckpoint` terminé : les huit décisions sont approuvées ; le schéma draft 0.2 reste en revue de cohérence. Arbitrage `CombatAbortRecord` terminé : ABR-DEC-01 à ABR-DEC-08 sont approuvées sans réserve, l'audit 0.5 et le schéma de données draft 0.5 intègrent les décisions et invariants approuvés ; la revue de cohérence post-intégration est passée. Audit `TerminalStateSnapshot` clôturé au niveau du schéma logique : TSS-DEC-01 à TSS-DEC-07 approuvées sans réserve, TSS-INV-009 à TSS-INV-023 intégrés, revue de cohérence passée contre la séquence CLF-006 approuvée. Arbitrage `FinalizationCandidate` : FC-DEC-01 à FC-DEC-09 sont approuvées sans réserve ; FC-INV-009 à FC-INV-030 sont intégrés dans le schéma draft 1.2. La revue post-intégration a confirmé la continuité de `ResultVersionCandidate` vers `CombatResult.ResultVersion`, la résolution immuable de `CalculationProfileVersion`, l'alignement du commit candidat sur l'étape 4 de CLF-006 / R06, l'usage du contrat global d'intégrité, le mapping exact `TerminalStateSnapshotHash` vers `TerminalStateSnapshot.PayloadHash` et l'identité durable de commit portée par `CandidateId`. FC-AUD-008 et FC-AUD-009 sont résolus. La clarification propriétaire approuvée sur le périmètre de jeu établit que `Molten Ruins` (donjon PvE à cinq étapes de boss successifs) et `Blazing Cave / Lava Behemoth` (activité de boss associée à la famille, avec classement de dégâts et récompenses familiales) sont deux activités distinctes ; la référence erronée qui les fusionnait est abandonnée. FC-AUD-010 reste ouvert : cette clarification résout la conflation des références de jeu, mais les contrats de payload de sortie propres aux modes doivent encore être identifiés et vérifiés contre `OutcomePayload.PayloadType` et `PayloadSchemaVersion`, sans les confondre avec les entrées `ModeOutcomeInputs` du snapshot. Prochaine action exacte : auditer la traçabilité des schémas de sortie par mode, puis clôturer la cohérence de `FinalizationCandidate` avant l'audit de `CombatResult`. Le périmètre produit V1 est également fixé : Family Brawl est inclus, Family Siege / « Siège des ruines » est différé hors V1 ; ne pas produire de contrats CLF-016 V1 pour Family Siege. L'audit fonctionnel Family Brawl est en cours après approbation de FB-DEC-01. Le draft 0.1 est enregistré. FB-DEC-02 a approuvé le modèle de deux files ordonnées : sélection du prochain éligible de chaque file, duel 1v1, élimination du perdant et réinsertion du vainqueur en fin de sa file. FB-AUD-001 reste partiellement résolu : cadence et détails de sélection du scheduler, indisponibilités et cas sans vainqueur ordinaire restent ouverts. FB-DEC-03 est approuvée avec réserve de vérification de version. FB-AUD-003 a fait l'objet d'une recherche approfondie et le draft 0.2 est enregistré : l'existence d'un debuff ATK/DEF lié aux victoires consécutives est confirmée, mais les chiffres sont contradictoires. La capture de l'aide en jeu japonaise de 2024 indique 3/5/7/10+ victoires = 30/50/80/99 % ; AppMedia indique 90 % au seuil 10 ; Kinoko Wiki donne des seuils 3/4/5 ; un témoignage Global de juillet 2025 évoque 15 % à 3 victoires et 25 % à 4. Altema (mise à jour juillet 2026) confirme l'existence du debuff sans valeurs. La proposition FB-DEC-04 recommande d'approuver séparément le mécanisme (compteur par participant dans une séquence de voie, debuff ATK/DEF sur les combats suivants) et de laisser la calibration numérique en attente d'une vérification Global/Europe actuelle. Restent à arbitrer : tiers de remplacement ou cumul, frontière d'application, périmètre du compteur et réinitialisation entre journées. Aucune valeur numérique n'est normative. Terminer Family Brawl avant l'audit du catalogue V1. La revue de cohérence de `CombatCheckpoint` reste un point distinct à fermer avant validation globale.

## 5. Continuité et publication

La v1.3.0 reste immuable. Le dépôt `TheoChastrePradat/SYS-002-Game-Development` a été vérifié via le connecteur GitHub : branche par défaut `main`, commit `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`, droits `push` et `admin`. Les artefacts de travail sont conservés dans le staging de la Library et dans la branche GitHub `docs/clf-016-recovery-drafts-2026-12-16`. Les documents de travail ont été commit/push sur cette branche ; `main` et la version canonique v1.3.0 restent inchangées. Aucun pull request ni nouvelle version canonique n'a été créé. Le tip courant est consultable sur la branche de travail ; le SHA n'est pas figé dans cette passation afin d'éviter une référence rapidement périmée. Ne pas demander au propriétaire de répéter les décisions déjà consignées.