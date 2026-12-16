# Décision propriétaire — FC-DEC-03
## SYS-002.D.13.7 — CLF-016 / FinalizationCandidate

**Date de confirmation :** 16 décembre 2026  
**Périmètre :** audit 04 — FinalizationCandidate  
**Décision :** FC-DEC-03 acceptée sans réserve.

## 1. Enveloppe de versions approuvée

- `ModePolicyId` et `ModePolicyVersion` identifient la politique métier du mode.
- `OutcomeDeterminationPolicyVersion` est présente uniquement lorsque la politique de détermination du résultat est versionnée indépendamment de `ModePolicyVersion`.
- `RulesetVersion` identifie les règles de combat utilisées.
- `CalculationProfileVersion` identifie le profil algorithmique déterministe et ne se substitue à aucune version sémantique.
- Les références doivent résoudre vers des artefacts immuables.
- Les versions inconnues, indisponibles ou incompatibles bloquent le calcul, sauf contrat de compatibilité/migration explicitement versionné et approuvé.
- Les identités de configuration et autres versions déjà contenues dans le snapshot sont héritées par la référence exacte `TerminalStateSnapshotId` + `TerminalStateSnapshotHash` et ne sont pas dupliquées dans le candidat.
- Les mises à jour ultérieures de politiques ou profils ne modifient jamais rétroactivement un candidat committé.

## 2. Invariants approuvés

- `FC-INV-013` : calcul exclusivement depuis le snapshot committé et les versions immuables exactes référencées.
- `FC-INV-014` : les versions inconnues ou incompatibles bloquent le calcul, sauf contrat de compatibilité/migration explicitement versionné et approuvé.
- `FC-INV-024` : distinction explicite entre versions sémantiques et profil algorithmique.
- `FC-INV-025` : aucune évolution ultérieure de politique/profil ne modifie rétroactivement un candidat committé.

## 3. Limites

Cette décision n'approuve pas FC-DEC-04 à FC-DEC-07 ni FC-INV-015 à FC-INV-023. Elle ne choisit aucun format physique de stockage ou d'identifiant et ne spécifie pas les champs propres à chaque mode. L'implémentation reste `not_started` et les tests `not_executed`.