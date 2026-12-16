# Décision propriétaire — TSS-DEC-01 à TSS-DEC-07
## SYS-002.D.13.7 — CLF-016 / TerminalStateSnapshot

**Date de confirmation :** 16 décembre 2026  
**Périmètre :** audit 03 — TerminalStateSnapshot  
**Décision :** sept décisions acceptées sans réserve.

## 1. Décisions approuvées

| ID | Décision | Statut |
|---|---|---|
| TSS-DEC-01 | Identité stable et idempotence ; un snapshot committé par FinalizationId ; conflit en cas de contenu divergent | approved |
| TSS-DEC-02 | Frontière source explicite GENESIS / POST_COMMIT ; SourceCommitSequence distinct de l'ordinal d'événement ; TerminalSnapshotCommitId distinct du commit source | approved |
| TSS-DEC-03 | Versions sémantiques complètes et immuables, sans duplication des références déjà garanties ; OutcomeDeterminationPolicyVersion seulement si distincte de ModePolicyVersion | approved |
| TSS-DEC-04 | Roster des acteurs outcome-relevant complet, unique, canoniquement ordonné ; état de vie distinct de l'état de participation | approved |
| TSS-DEC-05 | ModeOutcomeInputs strictement discriminé et versionné ; aucune valeur par défaut implicite | approved |
| TSS-DEC-06 | PayloadHash calculé sur représentation canonique identifiée par CanonicalizationVersion ; timestamps d'audit exclus ; algorithme non choisi ici | approved |
| TSS-DEC-07 | Commit atomique du snapshot, de son identité, de sa frontière source et du curseur de finalisation ; reprise idempotente et fencing | approved |

## 2. Invariants approuvés

Les invariants existants TSS-INV-001 à TSS-INV-008 sont conservés. Les invariants complémentaires TSS-INV-009 à TSS-INV-023 sont approuvés sans réserve et intégrés dans la spécification des schémas de données draft 0.5.

## 3. Limites de l'approbation

Cette décision approuve le schéma logique et ses invariants dans le périmètre défini. Elle ne choisit pas :
- la technologie de stockage ou la stratégie physique de transaction ;
- l'algorithme cryptographique concret, qui relève d'un contrat d'intégrité global unique ;
- les champs propres à chaque mode ;
- l'implémentation ou l'exécution des tests ;
- le schéma de FinalizationCandidate ou de CombatResult.

## 4. État

- TSS-DEC-01 à TSS-DEC-07 : approved.
- TSS-INV-009 à TSS-INV-023 : approved.
- TerminalStateSnapshot draft 0.5 : coherence_review_passed.
- FinalizationCandidate et CombatResult : pending_audit.
- CLF-016 global : pending_validation.
- Implementation: not_started.
- Tests: not_executed.