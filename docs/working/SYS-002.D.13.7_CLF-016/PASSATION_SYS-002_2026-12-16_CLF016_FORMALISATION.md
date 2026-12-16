# Passation — SYS-002 / Mush
## État après approbation des décisions `CombatCheckpoint` et lancement de l'audit `CombatAbortRecord`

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

## 2. Documents de travail dans le staging

- `decisions/DECISION_SYS-002.D.13.7_CLF-016_MODEL_B_ACCEPTED.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_ABORTED_SEPARATION_ACCEPTED.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_FRONTIERES_TRANSACTIONNELLES_APPROUVEES.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_STRUCTURE_7_CLAUSES_APPROVED.md`
- `specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md` — draft 0.2 ; CP-DEC-01 à CP-DEC-08 intégrées ; CombatCheckpoint en revue de cohérence, quatre autres schémas à auditer.
- `specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md` — draft 0.3 ; schéma fonctionnel checkpoint aligné.
- `specifications/AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md` — audit 0.2 ; CP-AUD-001 à CP-AUD-009 acceptés et intégrés ; CP-INV-013 à CP-INV-025 approuvés.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md` — décision propriétaire formalisée.
- `specifications/AUDIT_CLF-016_COMBATABORTRECORD_DRAFT.md` — audit 0.1 ; ABR-AUD-001 à ABR-AUD-008 et ABR-INV-011 à ABR-INV-022 proposés, non ratifiés.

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
| Schéma `CombatAbortRecord` draft 0.1 | `draft_under_review` |
| Recommandations ABR-AUD-001 à ABR-AUD-008 | `proposed_not_ratified` |
| Invariants ABR-INV-011 à ABR-INV-022 | `proposed_not_ratified` |
| Trois autres schémas | `pending_audit` |
| Tests T001–T046 | `proposed_not_ratified_not_executed` |
| Contrat global CLF-016 | `pending_validation` |
| Implémentation | `not_started` |
| Tests exécutés | `not_executed` |
| Publication GitHub | Non effectuée |

## 4. Prochaine action exacte

Arbitrage `CombatCheckpoint` terminé : les huit décisions sont approuvées. Le schéma draft 0.2 a été mis à jour et doit encore passer une revue de cohérence. L'audit suivant, `CombatAbortRecord`, est ouvert ; ses huit recommandations ABR-DEC-01 à ABR-DEC-08 attendent l'arbitrage du propriétaire.

## 5. Continuité et publication

La v1.3.0 reste immuable. Le dépôt `TheoChastrePradat/SYS-002-Game-Development` a été vérifié via le connecteur GitHub : branche par défaut `main`, commit `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`, droits `push` et `admin`. Les artefacts de travail restent dans le staging de la Library ; aucune publication GitHub n'a encore été effectuée. La publication éventuelle des drafts doit se faire sur une branche de travail distincte, sans modifier `main` ni prétendre à une nouvelle version canonique du GDD. Ne pas demander au propriétaire de répéter les décisions déjà consignées.