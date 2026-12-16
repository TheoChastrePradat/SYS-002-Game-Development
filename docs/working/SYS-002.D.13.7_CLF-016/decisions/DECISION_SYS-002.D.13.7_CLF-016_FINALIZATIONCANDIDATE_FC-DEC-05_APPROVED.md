# Décision propriétaire — FC-DEC-05
## SYS-002.D.13.7 — CLF-016 / FinalizationCandidate

**Date de confirmation :** 16 décembre 2026  
**Périmètre :** audit 04 — FinalizationCandidate  
**Décision :** FC-DEC-05 acceptée sans réserve.

## 1. Sémantique approuvée

`ResultVersionCandidate` désigne la valeur exacte de `ResultVersion` proposée pour le futur `CombatResult`. Elle ne représente ni la version du schéma `FinalizationCandidate`, ni un compteur de tentatives de calcul ou de récupération.

Règles normatives :
- La valeur est déterminée avant et fixée au commit du candidat canonique (`CandidateCommit`).
- Elle devient immuable après `CandidateCommit`.
- `FinalCommit` la copie sans modification dans `CombatResult.ResultVersion`.
- Une interruption, reprise, répétition ou retry ne peut pas incrémenter ni modifier cette valeur.
- Aucun résultat public, allocation de version publique ou effet externe n'est publié/autorisé avant `FinalCommit`.

## 2. Invariant approuvé

- `FC-INV-018` : `ResultVersionCandidate` est fixé et immuable à `CandidateCommit`, désigne la valeur exacte de `CombatResult.ResultVersion` et est copié sans modification par `FinalCommit`; une reprise ne peut pas l'incrémenter et aucune allocation/publication de version publique ni aucun effet externe n'intervient avant `FinalCommit`.

## 3. Limites

FC-DEC-05 ne définit pas la politique qui détermine la valeur numérique à proposer ni une éventuelle relation avec une version globale. Elle ne choisit aucun format physique de stockage. Elle n'approuve pas FC-DEC-06, FC-DEC-07 ni FC-INV-019 à FC-INV-023. L'implémentation reste `not_started` et les tests `not_executed`.