# Décision propriétaire — FC-DEC-06
## SYS-002.D.13.7 — CLF-016 / FinalizationCandidate

**Date de confirmation :** 16 décembre 2026  
**Périmètre :** audit 04 — FinalizationCandidate  
**Décision :** FC-DEC-06 acceptée sans réserve.

## 1. Canonicalisation

`FinalizationCandidate` porte un champ `CanonicalizationVersion` immuable et résoluble. Cette version identifie la règle déterministe de représentation canonique utilisée pour calculer et vérifier `CandidateHash`.

## 2. Couverture de CandidateHash

La préimage de `CandidateHash` couvre :
- l'identité : `CandidateId`, `CombatId`, `FinalizationId` ;
- le snapshot exact : `TerminalStateSnapshotId`, `TerminalStateSnapshotHash` ;
- l'issue : `OutcomeKind` et l'intégralité de `OutcomePayload` (`PayloadType`, `PayloadSchemaVersion`, `PayloadBody`) ;
- les versions sémantiques : `ModePolicyId`, `ModePolicyVersion`, `OutcomeDeterminationPolicyVersion` lorsqu'elle existe, `RulesetVersion` ;
- le calcul : `CalculationProfileVersion` ;
- la version de résultat : `ResultVersionCandidate` ;
- le contexte de canonicalisation : `CanonicalizationVersion`.

`CandidateHash` est exclu de sa propre préimage. `CreatedAtUtc` est exclu en tant que métadonnée technique d'audit ne déterminant pas le candidat.

## 3. Vérification

La représentation canonique est déterministe selon la `CanonicalizationVersion` déclarée. La vérification de `CandidateHash` est obligatoire avant que `FinalCommit` consomme le candidat. Toute divergence bloque la finalisation comme échec d'intégrité.

L'algorithme cryptographique est exclusivement défini par le contrat global d'intégrité ou explicitement identifié par celui-ci. FC-DEC-06 ne choisit ni ne redéfinit aucun algorithme.

## 4. Invariants approuvés

- `FC-INV-019` : représentation canonique déterministe identifiée par la `CanonicalizationVersion` immuable et résoluble, elle-même incluse dans la préimage du hash.
- `FC-INV-020` : vérification obligatoire de `CandidateHash` avant consommation par `FinalCommit`; toute divergence bloque la finalisation.

## 5. Limites

Cette décision ne choisit aucun algorithme cryptographique, format physique, encodage binaire ni bibliothèque. Elle n'approuve pas FC-DEC-07 ni FC-INV-021 à FC-INV-023. L'implémentation reste `not_started` et les tests `not_executed`.