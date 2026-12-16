# Décision propriétaire — CombatAbortRecord (ABR-DEC-01 à ABR-DEC-08)

**Référence :** SYS-002.D.13.7 / CLF-016  
**Date d'approbation :** 16 décembre 2026  
**Statut :** `approved`  
**Portée :** audit technique 02 — `CombatAbortRecord`

## 1. Décision explicite du propriétaire

Le propriétaire a répondu :

> « J'accepte les décisions. »

Les huit décisions `ABR-DEC-01` à `ABR-DEC-08` sont approuvées sans réserve, dans la formulation corrigée présentée lors de l'arbitrage. Les invariants complémentaires associés sont approuvés conformément à la section 3.

Cette approbation autorise leur intégration dans le schéma de données de travail. Elle ne vaut pas approbation de l'ensemble du contrat CLF-016, ne clôt pas la revue de cohérence post-intégration et n'autorise aucune implémentation ni exécution de tests.

## 2. Décisions approuvées

### ABR-DEC-01 — Identité et idempotence

- Au plus un `CombatAbortRecord` terminal par `CombatId`.
- `AbortCommitId` identifie l'opération logique idempotente.
- `AbortRecordId` identifie le dossier durable.
- Même `AbortCommitId` et même contenu canonique : restitution du record existant.
- Même `AbortCommitId` et contenu canonique différent : conflit d'intégrité.
- `CombatId` reste l'identifiant unique de l'instance ; aucun alias `CombatInstanceId` n'est introduit.

### ABR-DEC-02 — Commit terminal

- `AbortCommitId` et `AbortRecordId` sont deux identités distinctes.
- `AbortCommit` publie logiquement et atomiquement `CombatLifecycleStatus = ABORTED` et le `CombatAbortRecord` durable correspondant.
- Aucun état intermédiaire contradictoire ne peut être observé.
- Le mécanisme physique de coordination reste ouvert.

### ABR-DEC-03 — Dernier point durable vérifié

`LastVerifiedDurablePoint` distingue explicitement :

- `VerificationStatus = VERIFIED | NO_VERIFIED_POINT` ;
- `RecoveryBaseKind = CHECKPOINT | FULL_REPLAY | NONE` ;
- la référence exacte du checkpoint, si la base est un checkpoint ;
- `SourceRecoveryAttemptId`, qui rattache le point vérifié à l'unique tentative l'ayant établi ;
- la frontière `GENESIS | POST_COMMIT` ;
- la transaction et la séquence de commit, distinctes de l'ordinal d'événement ;
- la position de journal `EMPTY | EVENT_PREFIX`, avec ordinal et hash présents ensemble pour `EVENT_PREFIX`.

Les combinaisons de champs sont contraintes. `GENESIS` implique l'absence de transaction/commit et une position `EMPTY`. `POST_COMMIT` exige transaction et séquence de commit. `NO_VERIFIED_POINT` ne porte aucune référence de point prétendument vérifié.

### ABR-DEC-04 — Preuve des évaluations de checkpoints

Chaque évaluation contient :

- `EvaluationOrdinal` ;
- `RecoveryAttemptId` ;
- `CheckpointId` et `CheckpointSequence` ;
- `ValidationPolicyVersion` ;
- `DeclaredContentHash` et `ComputedContentHash`, optionnels uniquement lorsque la preuve correspondante n'est pas disponible ;
- `ValidationStatus` ;
- `RejectionCode`, obligatoire en cas de rejet.

Les évaluations sont ordonnées par ordinal strictement croissant et respectent le fallback par séquence de checkpoint décroissante. Une preuve absente est expliquée par le code de rejet et ne vaut jamais validation.

### ABR-DEC-05 — Tentatives de récupération

- Les chemins sont stables : `CHECKPOINT_RESTORE` et `FULL_REPLAY`.
- Chaque tentative possède un `RecoveryAttemptId` et un `AttemptOrdinal` strictement croissant.
- `CHECKPOINT_RESTORE` référence le checkpoint exact, sa séquence et la frontière cible dès qu'elle peut être déterminée ; si une tentative échoue avant de pouvoir établir cette frontière, elle peut rester absente à condition que l'échec soit explicitement codé.
- `FULL_REPLAY` part de `GENESIS`, référence l'ensemble d'entrées initiales immuable et fige le préfixe exact du `CommandStreamId` rejoué.
- `TerminalFailureAttemptId` désigne la dernière tentative `FAILED` qui établit l'absence de voie restante.
- Si aucune tentative ne peut être démarrée, aucune tentative fictive n'est créée ; `FailurePhase` et `AbortReasonCode` expliquent l'impossibilité préliminaire.

### ABR-DEC-06 — Taxonomie des causes et des échecs

Les dimensions sont distinctes :

- `RootCauseCode` : cause technique racine établie, si connue ;
- `AbortReasonCode` : classification terminale justifiant `ABORTED` ;
- `FailurePhase` : phase où l'irrécupérabilité est établie ;
- `RecoveryFailureCode` : motif propre à une tentative.

Aucun forfait, déconnexion, timeout ou abandon volontaire ne peut être inféré d'un incident technique. Les valeurs exhaustives des taxonomies restent à spécifier.

### ABR-DEC-07 — Versionnement déterministe et intégrité

- Le `VersionEnvelope` commun demeure l'unique enveloppe de versionnement.
- `VersionEnvelope.SchemaVersion` identifie le schéma du record.
- `VersionEnvelope.EventOrderingPolicyVersion` est conservé conformément à `CP-DEC-08` / `CP-INV-023`.
- Aucun champ redondant `RecordSchemaVersion` n'est ajouté.
- Un manifeste `Integrity` propre au record contient `CanonicalizationVersion`, `ContentHash` et `PayloadReference` optionnel.
- Le hash couvre la représentation canonique versionnée du dossier, en excluant son propre champ.

L'algorithme cryptographique concret et la canonicalisation physique restent ouverts.

### ABR-DEC-08 — Diagnostics et timestamps

- `WriterEpochAtFailure` est une métadonnée de provenance, jamais une autorisation d'écriture.
- `DiagnosticReference` est facultatif, soumis à confidentialité/rétention, et non requis pour restaurer/rejouer.
- `OccurredAtUtc` est remplacé par `IrrecoverabilityEstablishedAtUtc`.
- `RecordedAtUtc` désigne le premier instant où `AbortCommit` devient durable.
- `StartedAtUtc` et `FinishedAtUtc` restent informatifs.
- L'ordre logique des évaluations et tentatives repose sur les ordinals, jamais sur les timestamps.

## 3. Invariants approuvés

Les invariants suivants sont approuvés et intégrés :

| ID | Statut |
|---|---|
| `ABR-INV-011` à `ABR-INV-019` | `approved` |
| `ABR-INV-020` | `inherited_approved_from_CP-INV-023` |
| `ABR-INV-021` à `ABR-INV-025` | `approved` |

Les invariants `ABR-INV-001` à `ABR-INV-010` préexistants sont conservés. Les invariants complémentaires sont détaillés dans `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md`, section 4.4.

## 4. Limites explicites de l'approbation

Cette décision n'approuve pas :

- l'énumération exhaustive des codes `RootCauseCode`, `AbortReasonCode`, `FailurePhase` et `RecoveryFailureCode` ;
- un algorithme cryptographique ou un format physique de canonicalisation ;
- une technologie de stockage ou un protocole physique de coordination de `AbortCommit` ;
- une politique de confidentialité ou de rétention des diagnostics ;
- l'ensemble du contrat CLF-016, les autres schémas, leur implémentation ou leurs tests.

## 5. Conséquences sur le statut du travail

| Élément | Statut |
|---|---|
| ABR-DEC-01 à ABR-DEC-08 | `approved` |
| ABR-INV-011 à ABR-INV-019 et ABR-INV-021 à ABR-INV-025 | `approved` |
| ABR-INV-020 | `inherited_approved_from_CP-INV-023` |
| Audit `CombatAbortRecord` | `accepted_and_integrated` |
| Schéma `CombatAbortRecord` draft 0.4 | `coherence_review_passed` |
| Implémentation | `not_started` |
| Tests | `not_executed` |

## 6. Sources

- `AUDIT_CLF-016_COMBATABORTRECORD_DRAFT.md`
- `SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md`
- `DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md`
- `SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md`
