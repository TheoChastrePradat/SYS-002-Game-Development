# Décisions propriétaire — FC-DEC-01 et FC-DEC-02
## SYS-002.D.13.7 — CLF-016 / FinalizationCandidate

**Date de confirmation :** 16 décembre 2026  
**Périmètre :** audit 04 — FinalizationCandidate  
**Décision :** FC-DEC-01 et FC-DEC-02 acceptées sans réserve.

## 1. FC-DEC-01 — Identité et idempotence

- Un seul candidat canonique et durable est autorisé par `FinalizationId`.
- `CandidateId` est stable pendant toute la durée de la finalisation.
- Une nouvelle tentative avec les mêmes identités de finalisation, snapshot et versions sémantiques/calcul restitue le candidat existant.
- La réutilisation d'une même identité avec un contenu canonique différent constitue un conflit d'intégrité.
- Un candidat committé ne peut pas être remplacé sous le même `FinalizationId`, sauf procédure de migration/recalcul distincte et explicitement approuvée.

Statut : `approved`.

## 2. FC-DEC-02 — Référence exacte au snapshot

- `FinalizationCandidate` conserve `TerminalStateSnapshotId` et ajoute `TerminalStateSnapshotHash`, copié du snapshot committé.
- Avant tout calcul, le moteur vérifie l'empreinte du snapshot et sa correspondance avec l'empreinte enregistrée dans le candidat.
- Le couple ID/hash identifie exactement l'entrée immuable consommée.
- Le candidat ne peut être réassocié à un autre snapshot ni à un état runtime postérieur.
- L'algorithme cryptographique et la canonicalisation restent gouvernés par le contrat global d'intégrité ; cette décision ne les redéfinit pas.

Statut : `approved`.

## 3. Invariants approuvés

- `FC-INV-009` à `FC-INV-011` : identité, unicité, idempotence et conflit de contenu.
- `FC-INV-012` : référence exacte au snapshot committé par son identifiant et son hash.

## 4. Limites

Ces décisions n'approuvent pas les décisions FC-DEC-03 à FC-DEC-07, les invariants FC-INV-013 à FC-INV-023, ni la revue de cohérence finale de `FinalizationCandidate`. L'implémentation reste `not_started` et les tests `not_executed`.