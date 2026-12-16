# Décisions propriétaire — FinalizationCandidate

**Référence :** SYS-002.D.13.7 / CLF-016  
**Décisions :** FC-DEC-08 et FC-DEC-09  
**Date d'approbation :** 16 décembre 2026  
**Statut :** `approved_without_reservation`  
**Portée :** clôture des incohérences de cohérence FC-AUD-008 et FC-AUD-009.

Le propriétaire a explicitement confirmé : « Oui j'accepte. » Les deux clarifications ci-dessous sont approuvées sans réserve. Elles précisent les contrats déjà acceptés ; elles ne rouvrent ni FC-DEC-01 à FC-DEC-07 ni FC-INV-009 à FC-INV-028.

## FC-DEC-08 — Mapping exact de l'empreinte du snapshot

**Décision : APPROVED sans réserve.**

- `FinalizationCandidate.TerminalStateSnapshotHash` est une copie exacte de `TerminalStateSnapshot.PayloadHash` du snapshot committé référencé par `TerminalStateSnapshotId`.
- Le couple `TerminalStateSnapshotId` / `TerminalStateSnapshotHash` identifie et épingle le snapshot immuable exact consommé pour le calcul.
- La vérification compare la valeur du candidat à la valeur `PayloadHash` portée par ce snapshot committé. Une divergence bloque la création ou la validation du candidat comme erreur d'intégrité.
- Le moteur ne recalcule pas cette empreinte sous la canonicalisation du candidat, ne substitue pas une autre empreinte et n'ajoute pas de champ d'empreinte redondant au schéma `TerminalStateSnapshot`.
- La canonicalisation du snapshot et son algorithme cryptographique restent gouvernés par le contrat global d'intégrité ; FC-DEC-08 ne les redéfinit pas.

## FC-DEC-09 — Identité durable de FinalizationCandidateCommit

**Décision : APPROVED sans réserve.**

- `CandidateId`, déjà défini comme identité stable du candidat, constitue également l'identité durable et la clé d'idempotence de `FinalizationCandidateCommit`.
- La transaction logique atomique associe sans ambiguïté cette identité au candidat complet et immuable ainsi qu'au curseur/statut durable marquant l'étape 4 de CLF-006 comme committée.
- Une répétition avec le même `CandidateId` et le même contenu canonique retourne le candidat et le commit existants ; une réutilisation de cette identité avec un contenu différent est un conflit d'intégrité.
- Aucun champ `CandidateCommitId` distinct n'est ajouté au schéma. L'identité de la transaction logique est portée par `CandidateId`.
- Les garanties d'atomicité, d'idempotence, de fencing par epoch du writer actif et d'absence de publication avant `FinalCommit` définies par FC-DEC-07 restent inchangées.

## Invariants approuvés

- **FC-INV-029:** `TerminalStateSnapshotHash` est strictement égal au `PayloadHash` du snapshot committé identifié par `TerminalStateSnapshotId` ; toute divergence bloque le candidat.
- **FC-INV-030:** `CandidateId` est l'identité durable et la clé d'idempotence de `FinalizationCandidateCommit` ; aucun `CandidateCommitId` supplémentaire n'est requis ou autorisé par ce contrat.

## Effet sur le statut

FC-AUD-008 et FC-AUD-009 sont résolus au niveau de la cohérence logique et de la spécification de schéma. FC-AUD-010 reste ouvert jusqu'à la traçabilité des schémas de payload de sortie propres aux modes. La revue de cohérence globale de `FinalizationCandidate` reste donc partielle ; aucune implémentation ni aucun test n'est déclaré.
