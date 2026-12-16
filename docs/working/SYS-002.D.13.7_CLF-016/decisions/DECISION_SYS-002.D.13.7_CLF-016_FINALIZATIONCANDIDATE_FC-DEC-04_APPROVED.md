# Décision propriétaire — FC-DEC-04
## SYS-002.D.13.7 — CLF-016 / FinalizationCandidate

**Date de confirmation :** 16 décembre 2026  
**Périmètre :** audit 04 — FinalizationCandidate  
**Décision :** FC-DEC-04 acceptée sans réserve.

## 1. OutcomePayload strictement discriminé

`OutcomePayload` est un payload typé, strictement discriminé et versionné, comportant explicitement :
- `PayloadType: OutcomePayloadType` ;
- `PayloadSchemaVersion: VersionId` ;
- `PayloadBody: TypedPayload`.

Le discriminateur et le schéma doivent être cohérents avec `OutcomeKind`, `ModePolicyId`, `ModePolicyVersion` et `OutcomeDeterminationPolicyVersion` lorsqu'elle est présente.

Chaque contrat de mode définit les champs requis, les types autorisés, les contraintes de validation, les règles de canonicalisation et le traitement des champs inconnus ou absents. L'absence d'un champ obligatoire, un champ inconnu/incompatible ou une relation invalide entre discriminateur et schéma bloque la validation du candidat. Aucune valeur par défaut implicite ne peut modifier le résultat.

`ABORTED` reste exclusivement un statut de cycle de vie et demeure interdit comme `OutcomeKind`.

## 2. Invariants approuvés

- `FC-INV-015` : conformité du discriminateur, du schéma et du corps du payload au mode, à l'issue et aux versions de politique applicables.
- `FC-INV-016` : aucun défaut implicite modifiant le résultat ; champs obligatoires absents ou incompatibles bloquent la validation.
- `FC-INV-017` : `ABORTED` n'est jamais un `OutcomeKind`.
- `FC-INV-026` : type de payload et version de schéma explicites et immuables.
- `FC-INV-027` : toute incompatibilité payload/issue/mode/politique bloque la validation.
- `FC-INV-028` : canonicalisation déterministe conforme au schéma et au contrat du mode.

## 3. Limites

Cette décision ne définit aucun champ propre à un mode de jeu ; ceux-ci restent définis par les contrats de mode concernés. Elle ne choisit aucun format de sérialisation physique. Elle n'approuve pas FC-DEC-05 à FC-DEC-07 ni FC-INV-018 à FC-INV-023. L'implémentation reste `not_started` et les tests `not_executed`.