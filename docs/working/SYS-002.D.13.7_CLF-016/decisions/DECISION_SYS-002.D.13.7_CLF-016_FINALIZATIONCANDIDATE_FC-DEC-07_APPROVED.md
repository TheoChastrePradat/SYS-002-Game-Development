# Décision propriétaire — FC-DEC-07
## SYS-002.D.13.7 — CLF-016 / FinalizationCandidate

**Date de confirmation :** 16 décembre 2026  
**Périmètre :** audit 04 — `FinalizationCandidate`  
**Décision :** acceptée sans réserve.

## 1. Frontière transactionnelle atomique

`FinalizationCandidateCommit` est une transaction logique atomique qui persiste ensemble :

1. le `FinalizationCandidate` complet et immuable ;
2. son identité durable de commit ;
3. le curseur/statut durable de finalisation indiquant que l'étape 4 de `CLF-006` est committée.

Avant le commit, aucun candidat partiel n'est autoritaire et le curseur/statut durable ne peut pas indiquer que l'étape 4 est terminée. Après le commit, le candidat, son identité de commit et le curseur/statut sont tous durables.

## 2. Idempotence, reprise et fencing

- L'opération est idempotente.
- Toute reprise après commit retourne le même candidat et ne répète pas la détermination de l'issue.
- Le candidat committé est immuable et n'est jamais recalculé depuis un état runtime postérieur au `TerminalStateSnapshot`.
- Le commit est fenced par l'epoch du writer actif. Un writer dont l'autorité a expiré ou a été remplacée ne peut pas committer le candidat.

## 3. Absence de publication prématurée

`FinalizationCandidateCommit` ne publie pas `COMBAT_FINALIZED`, n'établit pas `CombatLifecycleStatus = FINALIZED`, ne crée ni n'expose un `CombatResult` public, ne déclenche pas les récompenses, règlements ou mises à jour de progression, et n'autorise aucun effet externe. Ces opérations restent exclusivement sous la responsabilité de `FinalCommit`.

## 4. Invariants approuvés

- **FC-INV-021 :** le candidat complet et immuable, son identité de commit durable et le curseur/statut de finalisation de l'étape 4 de CLF-006 sont committés atomiquement.
- **FC-INV-022 :** un candidat committé est immuable ; une reprise/retry restitue ce même candidat et ne recalcule jamais l'issue depuis un état runtime postérieur au snapshot.
- **FC-INV-023 :** l'existence du candidat ne publie pas `COMBAT_FINALIZED`, n'établit pas `FINALIZED`, ne crée/expose aucun résultat public et ne déclenche aucun règlement, récompense, progression ou effet externe ; ces effets restent derrière `FinalCommit`.

## 5. Limites de la décision

Cette décision définit une atomicité logique et ne prescrit ni base de données, ni moteur transactionnel, ni format de stockage. Elle ne modifie pas les contrats aval de `FinalCommit`. L'implémentation reste `not_started` et les tests restent `not_executed`.