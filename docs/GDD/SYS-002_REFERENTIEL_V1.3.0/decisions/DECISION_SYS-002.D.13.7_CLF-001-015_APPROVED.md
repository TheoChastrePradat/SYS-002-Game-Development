# Décisions approuvées — SYS-002.D.13.7 Combat Lifecycle

**Référentiel de travail au moment des décisions :** SYS-002 GDD v1.2.0  
**Version de publication :** SYS-002 GDD v1.3.0  
**Statut du document :** décisions de conception approuvées, contrats CLF non encore ratifiés  
**Portée :** décisions approuvées de `CLF-006` à `CLF-015`, clarification du profil `MAIN_CAMPAIGN_PVE`, clôture causale, politique de progression après double élimination causale, idempotence du règlement, absence de progression, cycle de vie et événements de mort, Pals non essentiels, cohérence de l’état entre opérations indépendantes, orchestration des combats individuels et collectifs, persistance des effets après la mort  
**Publication GitHub :** SYS-002 GDD v1.3.0 (15 décembre 2026)

## 1. Objet

Ce document consigne les décisions explicitement approuvées pendant l'audit de `SYS-002.D.13.7 — Combat Lifecycle`. Il ne ratifie pas à lui seul les vingt contrats CLF proposés et ne constitue pas une autorisation d'implémentation.

## 2. Profil `MAIN_CAMPAIGN_PVE` — acteurs essentiels

### 2.1 Joueur

Le personnage principal du joueur est l'unique acteur essentiel de son camp dans la campagne principale PvE.

La survie du camp joueur est donc déterminée par l'état de vie du personnage principal, et non par la présence d'entités auxiliaires dans la scène.

### 2.2 Pals

Les Pals sont des entités accessoires rattachées au joueur :

- ils ne possèdent pas de barre de vie indépendante ;
- ils ne sont pas ciblables ;
- ils ne comptent pas comme acteurs essentiels ;
- ils disparaissent à la mort effective du propriétaire.

### 2.3 Clones

Les clones issus de mécaniques telles que `Clone Strike` ou `Eye of Raven` sont des invocations temporaires distinctes des Pals :

- ils possèdent leurs propres PV ;
- ils peuvent recevoir des coups à la place du joueur ;
- ils ne comptent pas comme acteurs essentiels ;
- leur survie ne peut pas empêcher l'échec de la tentative si le personnage principal meurt effectivement.

**Invariant :** posséder des PV et pouvoir recevoir des dégâts ne confère pas le statut d'acteur essentiel.

## 3. Clôture causale — option A approuvée

Lorsqu'un impact létal atteint le joueur et qu'aucune protection contre la mort ne prévient finalement sa mort :

1. la transaction causale de l'impact en cours est menée à son terme ;
2. les réactions immédiates déjà admises terminent leur résolution ;
3. aucune nouvelle action ordinaire ne peut être engagée par l'acteur en `DEATH_PENDING` ;
4. après clôture de la chaîne causale, le moteur évalue la condition terminale ;
5. aucune opération offensive indépendante non commencée ne peut débuter après confirmation de la condition terminale.

La clôture ne coupe donc pas une réaction immédiate déjà admise, mais elle empêche le démarrage de nouvelles opérations indépendantes.

## 4. Priorité du résultat — option A approuvée

Pour le profil `MAIN_CAMPAIGN_PVE`, si le joueur est effectivement mort après clôture de la chaîne causale, le résultat de la tentative est `ATTEMPT_FAILED`, même si le boss est également éliminé pendant cette même chaîne causale.

Conséquences :

- la mort du boss demeure un fait de combat enregistré ;
- elle ne transforme pas la tentative en victoire lorsque le joueur est mort ;
- la survie éventuelle d'un clone ne change pas le résultat ;
- cette priorité est spécifique à `MAIN_CAMPAIGN_PVE` et ne remplace pas la politique générique de double élimination des autres modes.

La persistance éventuelle de la mort du boss dans la progression de campagne, ainsi que l'attribution de récompenses dans ce cas, restent à spécifier séparément.

## 5. `CLF-006` — séquence de finalisation approuvée

La séquence approuvée est la suivante :

1. terminer les réactions causales déjà admises ;
2. finaliser les morts en attente (`DEATH_PENDING` vers `DEAD`) ;
3. capturer un instantané immuable `TerminalStateSnapshot` ;
4. déterminer le résultat à partir de cet instantané ;
5. annuler les opérations indépendantes restantes qui ne sont pas commencées ;
6. effectuer le nettoyage logique des effets et charges ;
7. publier `COMBAT_FINALIZED`, puis geler le journal de domaine et calculer son empreinte définitive.

### 5.1 Invariants approuvés

- La causalité déjà admise est résolue avant la capture de l'état terminal.
- Le résultat est déterminé avant le nettoyage logique des effets et charges.
- Le nettoyage ne peut pas modifier rétroactivement l'instantané ni le résultat.
- Les opérations indépendantes non commencées sont annulées ; les faits et impacts déjà résolus sont conservés.
- `COMBAT_FINALIZED` est publié une seule fois et précède le gel définitif du journal qui inclut cet événement.

### 5.2 Éléments restant à spécifier

La structure exacte de `TerminalStateSnapshot` (schéma, champs, versionnement et sérialisation), les règles détaillées d'annulation et le contrat cryptographique du journal restent à formaliser dans les contrats concernés. Leur présence dans ce document ne vaut pas approbation d'un schéma de données détaillé.

## 6. Statuts et limites de cette approbation

| Élément | Statut |
|---|---|
| Clôture après résolution de la chaîne causale (option A) | Décision approuvée |
| Priorité à l'échec si le joueur meurt dans `MAIN_CAMPAIGN_PVE` (option A) | Décision approuvée |
| Joueur seul acteur essentiel du camp joueur | Clarification de profil approuvée |
| Pals non essentiels et retirés à la mort du propriétaire | Clarification de profil approuvée |
| Clones à PV indépendants mais non essentiels | Clarification de profil approuvée |
| Séquence de finalisation `CLF-006` | Décision approuvée |
| Architecture d’idempotence du règlement `CLF-008` | Décision approuvée |
| Politique par défaut d'absence de progression `CLF-009` | Décision approuvée |
| Irréversibilité de la mort et nouvelle incarnation `CLF-010` | Décision approuvée |
| Unicité et sémantique des événements de mort `CLF-011` | Décision approuvée |
| Pals non essentiels, disponibilité et nettoyage `CLF-012` | Décision approuvée |
| Cohérence de l’état entre opérations indépendantes `CLF-013` | Décision approuvée ; visibilité intra-AoE réservée |
| Ratification globale des contrats `CLF-001` à `CLF-020` | Non effectuée |
| Implémentation | `not_started` |
| Exécution des tests | `not_executed` |
| Publication GitHub | Non effectuée |

## 7. Scénarios d'acceptation à intégrer au registre de tests

Les scénarios suivants sont proposés comme conséquences directes des décisions, mais restent à incorporer au registre formel et à ratifier avec celui-ci :

- joueur mort, boss vivant : `ATTEMPT_FAILED` ;
- joueur et boss morts dans la même chaîne causale : `ATTEMPT_FAILED`, la mort du boss restant journalisée ;
- joueur vivant, boss mort : condition de victoire du boss satisfaite ;
- protection létale empêchant effectivement la mort : pas d'échec fondé sur la mort ;
- joueur mort avec un ou plusieurs clones encore vivants : `ATTEMPT_FAILED` ;
- joueur mort avec des Pals présents : `ATTEMPT_FAILED`, Pals retirés selon la politique de propriétaire ;
- nettoyage postérieur à la capture de `TerminalStateSnapshot` : aucun changement rétroactif du résultat.


## 8. `MAIN_CAMPAIGN_PVE` — persistance après mort simultanée du joueur et du boss

### 8.1 Décision A approuvée — échec intégral de la tentative

Lorsque le joueur et le boss sont tous deux effectivement morts au cours de la même chaîne causale, après résolution des réactions déjà admises :

- le fait de combat `BOSS_DIED` est conservé dans le journal de la tentative ;
- le résultat de la tentative reste `ATTEMPT_FAILED`, conformément à la priorité de mort du joueur ;
- la progression persistante de campagne n'enregistre pas la victoire du boss ;
- le boss demeure disponible pour une nouvelle tentative ;
- aucune récompense de victoire du boss n'est attribuée.

La mort du boss est donc un fait de combat réel, mais elle ne constitue pas une victoire de campagne lorsque le joueur est lui-même mort dans la même chaîne causale.

### 8.2 Frontière entre journal de combat et progression de campagne

Le journal de la tentative conserve les faits effectivement survenus. La progression persistante est mise à jour uniquement à partir d'un résultat de tentative éligible selon la politique `MAIN_CAMPAIGN_PVE`.

Ainsi, `BOSS_DIED` ne doit pas, à lui seul, déclencher la validation de la progression, la consommation définitive de la disponibilité du boss ou l'attribution d'une récompense de victoire.

### 8.3 Limites de l'approbation

Cette décision fixe le cas précis où le joueur et le boss meurent dans la même chaîne causale. Elle ne spécifie pas encore :
- le schéma transactionnel complet entre `CombatResult` et `CampaignProgression` ;
- les politiques de récompenses autres que la récompense de victoire du boss ;
- les règles de persistance des coûts, consommables ou autres mutations antérieures à la tentative ;
- les cas de mort du boss en dehors de la chaîne causale létale du joueur.

Ces sujets restent à auditer dans les contrats concernés.



## 9. `CLF-008` — Idempotence du règlement des récompenses

### 9.1 Décision approuvée

Le service de règlement des récompenses doit garantir un **effet appliqué au plus une fois** (*at-most-once effect*) pour une même opération de règlement, même si la demande est transmise plusieurs fois à la suite d’une reconnexion, d’une relance ou d’un incident réseau.

La clé d’idempotence proposée et approuvée est :

\[
K = (CombatId, ResultVersion, ResultHash, RewardPolicyId)
\]

Les quatre composantes identifient le combat concerné, la version du résultat, l’empreinte du résultat et la politique de récompense utilisée.

### 9.2 Invariants approuvés

- Une opération de règlement est identifiée par sa clé d’idempotence.
- Une nouvelle demande portant une clé déjà traitée retourne le résultat du règlement initial, sans appliquer une seconde fois les récompenses.
- Une même récompense ne peut pas être créditée deux fois pour une même opération de règlement.
- Un résultat non éligible ne déclenche aucun règlement de victoire ; en particulier, `ATTEMPT_FAILED` dans `MAIN_CAMPAIGN_PVE` est non éligible au règlement des récompenses de victoire.
- Le registre et les transactions de récompenses sont séparés du journal d’événements du combat. Ils ne réécrivent pas ce journal.

### 9.3 Frontière de responsabilité

Le moteur de combat produit un résultat de combat immuable et les éléments nécessaires à sa vérification. Le service de règlement vérifie l’éligibilité selon la politique de récompense applicable, applique les mutations de récompense et conserve son propre état de règlement.

Une répétition de demande ne doit pas provoquer une nouvelle application d’effet. Le résultat déjà enregistré doit être retourné à l’appelant.

### 9.4 Points techniques restant à spécifier

La décision approuve le principe et les invariants fonctionnels, mais ne ratifie pas encore :

- le schéma exact de la transaction atomique entre l’enregistrement d’idempotence et l’application des récompenses ;
- le comportement en cas de réutilisation d’une même clé avec un contenu de demande différent ;
- les états intermédiaires, les reprises après panne et les politiques de réconciliation ;
- le format, la rétention et l’audit du registre de règlement ;
- les catégories de récompenses autres que les récompenses de victoire et leurs critères d’éligibilité.

Ces points doivent être spécifiés avant l’implémentation et les tests. La présente décision ne constitue ni une implémentation ni une preuve d’exécution.


## 10. `CLF-009` — Politique par défaut en cas d'absence de progression

### 10.1 Décision approuvée

`NO_PROGRESS_DETECTED` est un état de diagnostic distinct d'un résultat de combat. Il ne constitue pas, à lui seul, une victoire, une défaite ou une égalité.

En l'absence d'une politique explicitement définie par le mode de combat, le moteur signale `COMBAT_INTEGRITY_FAILURE`. Il ne convertit pas implicitement l'absence de progression en issue normale.

### 10.2 Critères d'absence de progression

Le diagnostic peut être déclenché lorsque :

- aucun acteur actif ne possède d'action légalement exécutable susceptible de modifier l'état du combat ;
- aucune opération future valide n'est planifiée ;
- aucune échéance ou transition future autorisée ne peut faire progresser le combat.

La présence d'un cooldown, d'un étourdissement temporaire ou d'un effet différé doté d'une échéance future valide exclut le diagnostic d'absence de progression tant que cette échéance peut produire une transition de jeu.

### 10.3 Invariants approuvés

- `NO_PROGRESS_DETECTED` ne doit pas être assimilé automatiquement à `DRAW`.
- L'absence d'une action immédiatement exécutable ne suffit pas si une échéance future valide peut modifier l'état.
- Sans politique de mode explicite, l'état conduit à `COMBAT_INTEGRITY_FAILURE`, et non à une victoire, une défaite ou une égalité inventée.
- Le diagnostic d'absence de progression reste distinct du résultat de combat et de l'interruption technique ; leur articulation opérationnelle détaillée reste à spécifier dans les contrats concernés.

### 10.4 Points restant à spécifier

La décision fixe la politique par défaut et les exclusions fonctionnelles principales. Elle ne définit pas encore :

- l'algorithme complet de détection et ses conditions de réévaluation ;
- la durée éventuelle d'observation avant émission du diagnostic ;
- le comportement d'un mode qui choisit explicitement de traiter l'absence de progression comme une condition terminale ;
- l'articulation exacte entre `COMBAT_INTEGRITY_FAILURE`, `ABORTED` et `TECHNICAL_FAILURE`.

Ces éléments doivent être audités, notamment en relation avec `CLF-016`, avant l'implémentation et les tests.

## 11. `CLF-010` — Irréversibilité de la mort et nouvelle incarnation en campagne

### 11.1 Décision approuvée

Les quatre règles suivantes sont approuvées :

1. **Prévention de mort avant transition :** les protections contre la mort (par exemple une monture, un artefact ou tout autre mécanisme admissible du profil) sont évaluées pendant la résolution de l’impact létal, avant toute transition de l’acteur vers `DEATH_PENDING`. Si une protection empêche effectivement la mort, la transition létale n’est pas déclenchée par cet impact.
2. **Irréversibilité de `DEATH_PENDING` :** une fois cet état atteint, il n’existe pas de transition vers `ACTIVE`. Un soin ordinaire ou un effet de résurrection ne peut pas réactiver l’acteur dans la même incarnation.
3. **Finalisation de la mort :** après la résolution des réactions immédiates déjà admises et la clôture causale, l’acteur passe à `DEAD`. L’événement `ACTOR_DIED` est publié une seule fois pour cette transition de vie.
4. **Réapparition en campagne :** après l’échec d’une tentative, la réapparition automatique crée une nouvelle incarnation pour une nouvelle tentative. Elle ne constitue pas une résurrection de l’acteur mort dans l’ancienne instance de combat.

### 11.2 Invariants approuvés

- La prévention de mort est résolue avant l’entrée dans `DEATH_PENDING` ; elle ne constitue pas une résurrection après cette transition.
- `DEATH_PENDING` est irréversible dans une incarnation donnée.
- Les réactions immédiates déjà admises peuvent se terminer avant la finalisation de la mort, conformément à la décision de clôture causale approuvée.
- `ACTOR_DIED` est publié au plus une fois pour la transition de vie concernée.
- Une nouvelle tentative de campagne utilise une nouvelle incarnation ; elle ne réécrit pas le cycle de vie de l’acteur mort dans l’instance précédente.

### 11.3 Limites de l’approbation

La décision fixe l’ordre fonctionnel de prévention, la non-réversibilité de `DEATH_PENDING`, la finalisation de la mort et la distinction entre résurrection et nouvelle incarnation. Elle ne spécifie pas encore :

- la liste exhaustive des sources de prévention de mort et leur ordre de priorité lorsqu’elles sont simultanément applicables ;
- le contrat détaillé de consommation, de recharge ou de réutilisation de ces protections ;
- le schéma d’identité et de versionnement des incarnations, ni la relation persistante entre un acteur logique et ses incarnations de combat ;
- les modalités techniques de création et d’initialisation de la nouvelle incarnation lors de la reprise de campagne.

Ces points restent à spécifier avant l’implémentation et les tests. La présente décision ne constitue ni une implémentation ni une preuve d’exécution.

### 11.4 Scénarios d’acceptation proposés

Les scénarios suivants sont proposés pour le registre de tests ; ils ne sont pas encore ratifiés ni exécutés :

- une protection applicable empêche effectivement la mort avant la transition : aucun `DEATH_PENDING` n’est déclenché par cet impact ;
- aucune protection ne prévient la mort : l’acteur entre dans `DEATH_PENDING` ;
- un soin ordinaire ou un effet de résurrection est présenté après l’entrée dans `DEATH_PENDING` : aucun retour à `ACTIVE` dans la même incarnation ;
- après clôture causale, l’acteur passe à `DEAD` et un seul `ACTOR_DIED` est publié ;
- une nouvelle tentative de campagne crée une nouvelle incarnation tandis que l’ancienne reste `DEAD`.

## 12. `CLF-011` — Unicité et sémantique des événements de mort

### 12.1 Décision approuvée

Les six règles suivantes sont approuvées :

1. **Événement d’entrée en mort en attente :** `ACTOR_DEATH_PENDING` est publié une seule fois lors de la transition `ACTIVE → DEATH_PENDING`.
2. **Événement de confirmation de mort :** `ACTOR_DIED` est publié une seule fois après la clôture causale et la transition `DEATH_PENDING → DEAD`.
3. **Absence de doublons :** les impacts supplémentaires visant un acteur déjà en `DEATH_PENDING` ou `DEAD` ne génèrent aucun nouvel événement de mort pour la même incarnation et la même transition de vie.
4. **Pas de nouvelle chaîne offensive depuis `ACTOR_DIED` :** `ACTOR_DIED` est un événement de confirmation et de traçabilité ; il ne constitue pas un nouveau déclencheur offensif. Les passifs offensifs liés à la mort doivent être admis pendant la transaction létale, et non lors de la publication tardive de `ACTOR_DIED`.
5. **Pals sans PV indépendants :** la mort du propriétaire ne génère aucun événement `ACTOR_DIED` artificiel pour les Pals. Leur indisponibilité et leur nettoyage sont gérés par leur relation au propriétaire.
6. **Clones avec PV indépendants :** chaque clone suit son propre cycle de vie et peut produire ses propres événements `ACTOR_DEATH_PENDING` et `ACTOR_DIED`. Cette autonomie de cycle de vie ne lui confère pas le statut d’acteur essentiel du camp joueur dans `MAIN_CAMPAIGN_PVE`.

### 12.2 Déclencheurs admissibles des passifs liés à la mort

Un passif offensif lié à la mort doit déclarer son point d’admission causal, notamment `ON_LETHAL_HIT` ou `ON_DEATH_PENDING`, conformément aux règles du système qui le définit.

Son admission intervient pendant la transaction létale et avant la clôture réactive. La publication de `ACTOR_DIED` ne peut pas créer spontanément une nouvelle chaîne offensive ni réouvrir une transaction causale déjà clôturée.

### 12.3 Invariants approuvés

- Au plus un `ACTOR_DEATH_PENDING` par transition d’entrée dans `DEATH_PENDING` d’une incarnation.
- Au plus un `ACTOR_DIED` par transition de finalisation vers `DEAD` d’une incarnation.
- Les événements de mort sont associés à l’identité de l’acteur et à l’incarnation concernée ; une nouvelle incarnation possède son propre cycle de vie.
- Un acteur en `DEATH_PENDING` ou `DEAD` ne génère pas de nouvelle transition mortelle à la suite d’impacts supplémentaires.
- `ACTOR_DIED` ne sert pas de déclencheur offensif tardif.
- Les Pals sans PV indépendants ne produisent pas d’événement de mort individuel du seul fait de la mort de leur propriétaire.
- Les clones disposant de PV indépendants conservent leur cycle de vie individuel, sans modifier la politique des acteurs essentiels.

### 12.4 Scénarios d’acceptation proposés

Les scénarios suivants sont proposés pour le registre de tests ; ils ne sont pas encore ratifiés ni exécutés :

| ID | Scénario | Résultat attendu |
|---|---|---|
| `CLF-011-T001` | Première transition `ACTIVE → DEATH_PENDING` | Un seul `ACTOR_DEATH_PENDING` |
| `CLF-011-T002` | Impacts supplémentaires sur un acteur en `DEATH_PENDING` | Aucun événement de mort supplémentaire |
| `CLF-011-T003` | Finalisation `DEATH_PENDING → DEAD` | Un seul `ACTOR_DIED` |
| `CLF-011-T004` | Nouveaux impacts sur un acteur `DEAD` | Aucun nouvel événement de mort |
| `CLF-011-T005` | Mort du propriétaire de plusieurs Pals sans PV indépendants | Aucun `ACTOR_DIED` pour les Pals |
| `CLF-011-T006` | Mort d’un clone disposant de PV indépendants | Événements de mort propres à l’incarnation du clone |
| `CLF-011-T007` | Passif offensif lié à la mort | Admission pendant la transaction létale ; aucun déclenchement offensif tardif depuis `ACTOR_DIED` |

### 12.5 Limites de l’approbation

La décision fixe l’unicité et la sémantique fonctionnelle des deux événements, ainsi que la distinction entre Pals et clones. Elle ne spécifie pas encore :

- le schéma technique complet des identifiants d’événements et de déduplication ;
- le format de stockage et de consultation des événements de mort ;
- la liste exhaustive des déclencheurs de passifs liés à la mort et leurs règles de priorité ;
- les détails de cycle de vie des différentes familles d’invocations temporaires au-delà de la distinction approuvée pour les clones ;
- les garanties de reprise et de déduplication en cas de rejeu ou de restauration du journal.

Ces points restent à spécifier avant l’implémentation et les tests. La présente décision ne constitue ni une implémentation ni une preuve d’exécution.

---


## 13. `CLF-012` — Pals non essentiels, disponibilité et nettoyage

### 13.1 Décision approuvée

Les six règles suivantes sont approuvées pour le profil initial :

1. **Absence de cycle de vie mortel indépendant :** un Pal sans PV indépendants ne possède pas de cycle de vie mortel individuel dans le profil initial. La mort de son propriétaire ne provoque pas une transition individuelle vers `DEATH_PENDING` ou `DEAD`.
2. **Exclusion des acteurs essentiels :** un Pal n'est jamais inscrit dans l'ensemble des acteurs essentiels d'une équipe. Sa présence, son activité ou son indisponibilité ne peut pas maintenir l'équipe en vie.
3. **Disponibilité dépendante du propriétaire :** la disponibilité opérationnelle d'un Pal dépend de l'état de son propriétaire et des règles déjà ratifiées dans le module Pal.
4. **Arrêt à `DEATH_PENDING` :** dès que le propriétaire entre dans `DEATH_PENDING`, aucune nouvelle attaque Pal ne peut être engagée. Les opérations Pal restantes sont annulées conformément à `PAL-007`, sans effacer les faits déjà produits.
5. **Absence de rétroactivité :** les attaques, dégâts, événements et effets effectivement résolus avant la mort du propriétaire ne sont pas annulés rétroactivement. La persistance des effets déjà appliqués reste déterminée par les politiques `MOD-019` et `MOD-020`.
6. **Aucun événement de mort artificiel :** la mort du propriétaire ne publie aucun `ACTOR_DEATH_PENDING` ni `ACTOR_DIED` pour un Pal sans PV indépendants. Son indisponibilité et son nettoyage relèvent de sa relation au propriétaire, pas d'une mort individuelle.

### 13.2 Disponibilité gameplay et persistance technique

La décision distingue deux dimensions qui ne doivent pas être confondues :

- **Disponibilité gameplay :** le Pal devient immédiatement indisponible lorsque son propriétaire entre dans `DEATH_PENDING`. Il ne peut plus engager de nouvelle attaque ni poursuivre une opération Pal non commencée.
- **Persistance technique :** l'enregistrement interne du Pal peut être conservé jusqu'à la phase de nettoyage prévue par `CLF-006`, afin de préserver les références, la provenance des opérations et la traçabilité du journal.

Le maintien temporaire d'un enregistrement interne ne signifie ni que le Pal reste présent comme combattant actif, ni qu'il peut maintenir l'équipe en vie.

### 13.3 Invariants approuvés

- Un Pal sans PV indépendants n'est pas un acteur essentiel.
- La disponibilité d'un Pal dépend de l'état de son propriétaire.
- La transition du propriétaire vers `DEATH_PENDING` interdit l'engagement de nouvelles attaques Pal.
- Les opérations Pal restantes sont annulées conformément à `PAL-007`.
- Les faits déjà produits et les effets déjà appliqués ne sont pas effacés rétroactivement.
- Un Pal sans PV indépendants ne produit aucun événement individuel `ACTOR_DEATH_PENDING` ou `ACTOR_DIED` du seul fait de la mort de son propriétaire.
- La conservation temporaire d'une représentation interne du Pal ne lui confère aucune disponibilité gameplay.
- La traçabilité et la provenance des opérations Pal restent consultables après le nettoyage logique.

### 13.4 Scénarios d'acceptation proposés

Les scénarios suivants sont proposés pour le registre de tests ; ils ne sont pas encore ratifiés ni exécutés :

| ID | Scénario | Résultat attendu |
|---|---|---|
| `CLF-012-T001` | Joueur vivant, tous les Pals indisponibles | Le camp joueur reste vivant |
| `CLF-012-T002` | Joueur mort, enregistrements Pal encore présents avant nettoyage | Le camp joueur est éliminé ; les Pals ne le maintiennent pas en vie |
| `CLF-012-T003` | Nouvelle attaque Pal demandée après `DEATH_PENDING` du propriétaire | Engagement rejeté |
| `CLF-012-T004` | Attaque Pal entièrement résolue avant la mort du propriétaire | Dégâts et faits déjà produits conservés |
| `CLF-012-T005` | Effet Pal déjà appliqué avant la mort du propriétaire | Persistance déterminée par `MOD-019` / `MOD-020` |
| `CLF-012-T006` | Mort du propriétaire de plusieurs Pals sans PV indépendants | Aucun `ACTOR_DEATH_PENDING` ni `ACTOR_DIED` artificiel pour les Pals |
| `CLF-012-T007` | Nettoyage logique des Pals après la mort du propriétaire | Provenance et références historiques conservées |

### 13.5 Limites de l'approbation

La décision fixe la non-essentialité des Pals, leur indisponibilité à la mort du propriétaire, l'annulation des opérations restantes, la non-rétroactivité des faits déjà produits et l'absence d'événements de mort artificiels. Elle ne spécifie pas encore :

- le détail du schéma de représentation interne conservé jusqu'au nettoyage ;
- l'ordre technique exact entre invalidation des opérations Pal, retrait de disponibilité et nettoyage des références ;
- les modalités de persistance de chaque catégorie d'effet Pal au-delà des politiques déjà définies par `MOD-019` et `MOD-020` ;
- les cas particuliers de familles d'invocations qui posséderaient des PV indépendants ou un cycle de vie distinct : ils ne sont pas couverts par cette décision relative aux Pals sans PV indépendants.

Ces points restent à spécifier avant l'implémentation et les tests. La présente décision ne constitue ni une implémentation ni une preuve d'exécution.

---

## 14. `CLF-013` — Cohérence de l’état entre opérations indépendantes

### 14.1 Décision approuvée

Les sept règles suivantes sont approuvées :

1. **Ordre séquentiel déterministe :** les opérations indépendantes sont résolues selon l’ordre total déterministe défini par le Combat Scheduler. Un timestamp identique ne rend pas les opérations simultanées.
2. **Lecture du dernier état validé :** chaque opération indépendante commence sa résolution à partir du dernier état de combat validé, comprenant notamment les PV, les boucliers, les états de vie, les effets actifs, les ressources, les charges, les disponibilités et les conditions d’éligibilité.
3. **Clôture avant l’opération indépendante suivante :** une opération termine sa résolution et les réactions immédiates admissibles qui lui sont rattachées avant le début de l’opération indépendante suivante. Les changements validés deviennent alors visibles pour cette opération suivante.
4. **Séparation snapshot offensif / état courant :** les données offensives capturées à l’engagement restent celles de l’action déjà engagée ; les défenses, immunités et boucliers de la cible sont évalués à l’impact. Un changement défensif validé par une opération indépendante antérieure peut donc affecter un impact indépendant ultérieur, tandis qu'une modification offensive postérieure à l'engagement ne réécrit pas le snapshot existant.
5. **Atomicité AoE :** une opération AoE reste atomique vis-à-vis des opérations indépendantes. Aucune opération indépendante ne peut s’intercaler entre ses sous-impacts. L’opération indépendante suivante observe l’état produit après la clôture complète de l’AoE et de ses réactions admissibles.
6. **Invalidation sans redirection implicite :** si une opération programmée devient inéligible à la suite d’un changement d’état antérieur, elle applique sa politique déclarée d’invalidation ou d’échec de cible. Le moteur n’invente ni poursuite avec un état obsolète, ni redirection vers une autre cible.
7. **Reproductibilité :** à état initial, commandes, versions de configuration, snapshots, politique RNG et ordre d’exécution identiques, le moteur produit le même état final et le même journal d’événements.

### 14.2 Frontière entre état courant et snapshot offensif

La décision conserve les responsabilités distinctes déjà établies par les contrats du Scheduler et du Modifier & Snapshot Engine :

- les statistiques offensives et coefficients capturés dans le snapshot d’une action engagée ne sont pas recalculés rétroactivement ;
- les défenses, résistances, immunités et boucliers de la cible sont évalués au moment de l’impact ;
- un changement défensif produit et validé par une opération indépendante antérieure peut influencer un impact indépendant ultérieur ;
- cette règle ne tranche pas la visibilité des mutations entre sous-impacts d’une même opération AoE.

Cette séparation est compatible avec `MOD-010` (snapshot offensif après les effets d’activation), `MOD-012` (défenses, immunités et boucliers évalués à l’impact) et `MOD-023` (aucun recalcul rétroactif des actions déjà engagées), ainsi qu’avec `SCHED-007` à `SCHED-010`.

### 14.3 Invariants approuvés

- Deux opérations indépendantes au même timestamp restent séquentielles selon l’ordre total du Scheduler.
- Une opération indépendante ne lit pas un état antérieur à celui validé par l’opération indépendante précédente et ses réactions admissibles.
- Les snapshots offensifs des actions déjà engagées restent immuables.
- Les défenses de la cible sont lues au moment de chaque impact, sous réserve de la question intra-AoE laissée ouverte ci-dessous.
- Une opération AoE ne peut pas être interrompue par l’intercalage d’une opération indépendante.
- Une opération devenue inéligible ne peut pas utiliser silencieusement un état obsolète ni changer implicitement de cible.
- Des simulations répétées avec les mêmes entrées et versions produisent le même état final et le même journal.

### 14.4 Scénarios d’acceptation proposés

Les scénarios suivants sont proposés pour le registre de tests ; ils ne sont pas encore ratifiés comme cas de test formels ni exécutés :

| ID | Scénario | Résultat attendu |
|---|---|---|
| `CLF-013-T001` | Deux opérations indépendantes partagent le même timestamp | Résolution selon l’ordre total déterministe |
| `CLF-013-T002` | Une première opération modifie les PV avant une seconde opération indépendante | La seconde opération lit les PV validés après la première |
| `CLF-013-T003` | Une première opération applique un débuff défensif avant un impact indépendant ultérieur | L’impact ultérieur évalue la défense courante affectée par le débuff |
| `CLF-013-T004` | Une statistique offensive change après l’engagement d’une action | Le snapshot offensif initial de cette action reste inchangé |
| `CLF-013-T005` | Une cible ou une opération devient inéligible avant le début de son exécution | Politique déclarée d’invalidation ou d’échec appliquée ; aucune redirection implicite |
| `CLF-013-T006` | Une opération AoE contient plusieurs sous-impacts | Aucune opération indépendante ne s’intercale dans l’AoE |
| `CLF-013-T007` | Deux simulations utilisent les mêmes entrées, versions et ordre d’exécution | Journaux d’événements et états finaux identiques |

### 14.5 Question explicitement réservée — visibilité intra-AoE

L’approbation de `CLF-013` ne détermine pas si un sous-impact d’une AoE doit lire les mutations d’état produites par les sous-impacts précédents de cette même AoE, ou si certains éléments d’état doivent être capturés au début de l’opération AoE.

La décision fixe uniquement que l’AoE est atomique vis-à-vis des opérations indépendantes et qu’aucune opération indépendante ne peut s’intercaler entre ses sous-impacts. La visibilité des changements d’état à l’intérieur du lot AoE reste à spécifier séparément, sans comportement par défaut implicite.

### 14.6 Limites de l’approbation

La décision fixe l’ordre séquentiel des opérations indépendantes, la lecture de l’état validé, la clôture des réactions avant l’opération indépendante suivante, la séparation entre snapshot offensif et état défensif courant, l’atomicité AoE vis-à-vis des opérations indépendantes, l’invalidation sans redirection implicite et l’exigence de reproductibilité. Elle ne spécifie pas encore :

- la règle de visibilité des mutations entre sous-impacts d’une même AoE ;
- la matrice exhaustive des politiques d’invalidation et d’échec de cible par type d’opération ;
- le schéma technique complet de l’état de combat validé et les mécanismes de commit associés ;
- les détails de sérialisation et de comparaison des journaux nécessaires à la vérification de reproductibilité.

Ces points restent à spécifier avant l’implémentation et les tests. La présente décision ne constitue ni une implémentation ni une preuve d’exécution.

---

**Fin du document — décisions de conception CLF-001 à CLF-013 approuvées, sans ratification globale des contrats CLF.**

## 15. `CLF-014` — Mort individuelle, survie de l'équipe et orchestration des événements

**Statut : décisions de conception approuvées par le propriétaire du projet.**  
**Ratification globale du contrat CLF-014 : non effectuée.**  
**Implémentation : `not_started`. Tests : `not_executed`.**

### 15.1 Clarification du domaine — modes solo et multijoueurs

La classification suivante reprend les précisions apportées par le propriétaire du projet. Elle décrit l'organisation des modes ; elle ne prétend pas définir les règles de score, de progression ou de récompense qui restent propres à chaque mode.

| Mode ou famille de modes | Organisation déclarée | Niveau de résolution retenu à ce stade |
|---|---|---|
| Campagne principale | PvE solo | Le joueur affronte l'environnement ; politique de survie propre au mode campagne |
| Donjons quotidiens : Lampe, Diamants, Or, Reliques | PvE solo | Participation d'un seul joueur face à l'IA |
| Épreuves de boss personnels | PvE solo | Participation d'un seul joueur face à l'IA |
| Arène classique | PvP solo, duel 1v1 | Combat individuel entre deux personnages |
| Arène interserveur | PvP solo, duel 1v1 | Combat individuel entre deux personnages |
| Parking | PvP solo, duel 1v1 | Combat individuel entre deux personnages |
| Boss de lave (*Molten Ruins*) | PvE multijoueur | Événement collectif autour d'un boss commun ; orchestration détaillée à spécifier |
| Raids de Famille | PvE multijoueur | Événement collectif ; orchestration détaillée à spécifier |
| Certains événements saisonniers | PvE multijoueur | Événement collectif pouvant réunir des membres d'une guilde pour combattre un boss commun ou comparer des scores |
| Bagarre de famille (*Family Brawl*) | PvP multijoueur | Trois duels individuels successifs dans le format 3v3 décrit ; chaque duel possède sa propre instance de combat |
| Siège des ruines | PvP multijoueur | Événement d'équipe ; structure interne des combats à spécifier |
| Guerres interserveurs | PvP multijoueur | Événement d'équipe ; structure interne des combats à spécifier |

Dans les modes multijoueurs décrits, les combats individuels sont résolus automatiquement par le moteur. L'aspect collectif peut porter sur le placement stratégique, l'ordre des combats et l'agrégation des dégâts ou des scores. Cette caractéristique ne permet pas, à elle seule, de conclure que tous ces modes utilisent une instance de combat simultanée partagée.

### 15.2 Frontière architecturale approuvée — `CombatInstance` et orchestration collective

Deux niveaux de responsabilité sont distingués :

**`CombatInstance`** — unité autonome de résolution d'un combat individuel. Elle possède notamment :
- ses acteurs et ses équipes de combat ;
- son Scheduler et son ordre d'exécution ;
- ses états de vie, réactions causales et opérations ;
- son ensemble d'acteurs essentiels, défini par la politique de l'instance ;
- sa politique de résultat individuelle ;
- son journal d'événements et son `CombatResult`.

**`MatchSession` / `EventSession`** — niveau d'orchestration d'un match ou d'un événement collectif. Selon le mode, il peut notamment :
- enregistrer les participants et les équipes de l'événement ;
- ordonner et déclencher plusieurs `CombatInstance` ;
- recevoir et conserver les résultats individuels ;
- agréger les scores, dégâts ou autres contributions selon la politique versionnée de l'événement ;
- calculer le `MatchResult` ou le résultat d'événement.

Cette séparation ne préjuge pas de l'architecture réseau, du déploiement serveur ou de la distribution physique des composants. Elle fixe une frontière de responsabilité fonctionnelle.

### 15.3 Règles consolidées approuvées

Les règles initialement proposées pour CLF-014 sont conservées et réorganisées à la lumière de la distinction entre combat individuel et orchestration collective.

**CLF-014-R01 — Séparation du cycle de vie individuel et collectif**

La mort d'un acteur est d'abord traitée dans le cycle de vie de son `CombatInstance`. Elle ne termine pas automatiquement une `CombatInstance`, une `MatchSession` ou une `EventSession`. La terminaison de chacun de ces niveaux dépend de sa propre politique et de ses conditions terminales.

**CLF-014-R02 — Acteurs essentiels définis au niveau de l'instance**

Chaque `CombatInstance` possède son propre ensemble d'acteurs comptant pour la survie de chaque camp. La capacité `COUNTS_FOR_TEAM_SURVIVAL` est déterminée par la politique de l'instance. L'ensemble est fixé à l'initialisation, sauf modification explicitement prévue par une règle de scénario.

**CLF-014-R03 — Évaluation de la survie du camp dans l'instance**

Pour un camp `T` dans une instance donnée, soit `S_T` l'ensemble de ses acteurs essentiels. Dans un profil d'élimination fondé sur la survie des acteurs :

\[
TeamAlive(T)=\exists a\in S_T:\ Lifecycle(a)=ACTIVE
\]

Les états `DEATH_PENDING`, `DEAD` et `REMOVED` ne satisfont pas cette condition. Un profil fondé sur des objectifs ou une autre condition de victoire doit déclarer sa propre politique terminale ; la formule d'élimination ne doit pas lui être appliquée implicitement.

Pour `MAIN_CAMPAIGN_PVE`, la clarification déjà approuvée reste spécifique à ce mode : le personnage principal est l'unique acteur essentiel du camp joueur. Les Pals et les clones y sont non essentiels, même si les clones possèdent des PV. Cette règle de campagne n'est pas étendue automatiquement aux autres modes solo ou multijoueurs.

**CLF-014-R04 — Traitement local de la mort d'un acteur**

La mort d'un acteur est finalisée conformément aux contrats de causalité et de cycle de vie déjà approuvés : les réactions causales déjà admises terminent leur résolution ; l'acteur passe ensuite de `DEATH_PENDING` à `DEAD` et `ACTOR_DIED` est publié une seule fois. Les nouvelles actions ordinaires de cet acteur sont interdites. Les opérations en attente sont traitées selon leurs politiques explicites d'annulation ou de continuation ; aucune continuation ou redirection implicite n'est autorisée. La survie du camp est ensuite évaluée dans le contexte de la `CombatInstance`.

**CLF-014-R05 — Persistance des effets après la mort de leur source**

La mort ou le retrait logique de la source ne supprime pas automatiquement les effets déjà appliqués à une cible. Leur persistance, leur expiration et leur nettoyage suivent les politiques définies par le Modifier & Snapshot Engine, notamment `MOD-019` et `MOD-020`. La source peut être `DEAD` tandis qu'un effet précédemment appliqué demeure actif.

**CLF-014-R06 — Fin d'une instance distincte de la fin de l'événement**

La mort d'un acteur peut contribuer à terminer son `CombatInstance` si la politique de survie ou une autre condition terminale de cette instance est satisfaite. La fin de cette instance ne termine pas automatiquement la `MatchSession` ou l'`EventSession` qui l'a orchestrée. L'orchestrateur applique sa propre politique pour déterminer si un autre combat individuel doit être lancé ou si l'événement doit se poursuivre ou se terminer.

**CLF-014-R07 — Transmission des résultats, agrégation et traçabilité**

Chaque instance produit son propre `CombatResult`. Le résultat est transmis à l'orchestrateur, qui applique la politique versionnée du match ou de l'événement et produit, le cas échéant, un `MatchResult` ou un résultat d'événement. Le moteur individuel ne déduit pas une victoire collective d'une seule élimination et n'invente pas de règle d'agrégation. Les événements, résultats et identités nécessaires à la traçabilité restent associés à leur instance d'origine et référencés par l'historique de l'événement.

### 15.4 Cas explicitement établi — Bagarre de famille 3v3

Pour le format 3v3 de la Bagarre de famille, le propriétaire du projet a confirmé que les affrontements sont des duels individuels successifs, et non un combat simultané unique à six personnages.

Le modèle fonctionnel retenu est donc :

```text
MatchSession (Family Brawl 3v3)
├── CombatInstance 1 : Duel individuel A vs D
├── CombatInstance 2 : Duel individuel B vs E
└── CombatInstance 3 : Duel individuel C vs F
```

Chaque duel possède son propre cycle de vie, son Scheduler, son journal et son `CombatResult`. La `MatchSession` orchestre la succession et reçoit les résultats des duels. Le résultat collectif est calculé séparément selon une politique propre à la Bagarre de famille.

Le schéma ci-dessus illustre le format de trois duels successifs confirmé ; les identifiants A à F sont des placeholders explicatifs et ne définissent pas une règle d'affectation des joueurs.

### 15.5 Scénarios d'acceptation proposés

Les scénarios ci-dessous sont des propositions pour le futur registre de tests. Ils ne sont pas encore ratifiés comme cas de test formels et n'ont pas été exécutés.

| ID | Scénario | Résultat attendu |
|---|---|---|
| `CLF-014-T001` | Plusieurs acteurs essentiels appartiennent au même camp ; l'un passe à `DEAD` | Le camp reste viable si au moins un autre acteur essentiel est `ACTIVE` |
| `CLF-014-T002` | Le dernier acteur essentiel d'un camp passe à `DEAD` dans un profil d'élimination | Le camp est éliminé dans cette `CombatInstance` |
| `CLF-014-T003` | Un acteur meurt alors que des opérations dépendantes sont en attente | Les actions nouvelles sont interdites ; les opérations en attente suivent leur politique déclarée |
| `CLF-014-T004` | Des réactions causales ont été admises avant la finalisation de la mort | Elles terminent leur résolution avant la finalisation de la mort et le contrôle terminal |
| `CLF-014-T005` | Un acteur meurt après avoir appliqué un effet persistant | L'effet reste soumis à sa politique de persistance, indépendamment de la vie de sa source |
| `CLF-014-T006` | Une `CombatInstance` se termine alors qu'elle appartient à une session collective | La session applique sa politique d'orchestration ; elle n'est pas automatiquement terminée par la seule fin de l'instance |
| `CLF-014-T007` | Une instance transmet son résultat à une `MatchSession` | Le `CombatResult` est conservé comme résultat individuel et l'agrégation relève de la politique de session |
| `CLF-014-T008` | Une Bagarre de famille 3v3 est orchestrée | Trois duels individuels successifs sont représentés par trois `CombatInstance` distinctes dans une `MatchSession` |
| `CLF-014-T009` | Un acteur essentiel meurt dans `MAIN_CAMPAIGN_PVE` alors qu'un clone est encore actif | Le camp joueur est éliminé ; le clone ne maintient pas sa survie |
| `CLF-014-T010` | Deux modes collectifs utilisent des structures de résolution différentes | Chaque mode applique sa propre politique d'orchestration ; aucune simultanéité n'est inférée du seul qualificatif multijoueur |

### 15.6 Points explicitement réservés

L'approbation de cette architecture ne spécifie pas encore :

- l'ordre exact des duels dans la Bagarre de famille ;
- si un gagnant d'un duel peut continuer à affronter un autre participant ou si chaque participant ne combat qu'une seule fois ;
- la persistance, la restauration ou la réinitialisation de l'état d'un participant entre deux duels ;
- la formule d'agrégation des dégâts, scores, victoires et contributions ;
- les règles de départage et d'égalité propres à la Bagarre de famille ;
- la structure interne précise des Boss de lave, des Raids de Famille, du Siège des ruines et des guerres interserveurs ;
- la distinction de cycle de vie, de persistance et d'identité entre les objets `MatchSession` et `EventSession` ;
- la topologie réseau, le modèle serveur ou la distribution physique de ces responsabilités.

Ces points doivent être spécifiés par mode avant de définir leurs politiques détaillées. Aucune règle d'un mode ne doit être généralisée aux autres sans décision explicite.

### 15.7 Limites de l'approbation

La présente approbation fixe la frontière fonctionnelle entre `CombatInstance` et l'orchestration collective, le caractère individuel et successif des trois duels du format 3v3 de la Bagarre de famille, la séparation entre `CombatResult` et `MatchResult`, ainsi que les sept règles consolidées CLF-014-R01 à R07.

Elle ne constitue pas la ratification globale du contrat CLF-014, ne spécifie pas les règles détaillées des événements collectifs non encore audités, ne constitue pas une implémentation et ne prouve pas l'exécution des scénarios d'acceptation.

---

**Fin du document — décisions de conception CLF-001 à CLF-014 approuvées, sans ratification globale des contrats CLF.**

## 16. `CLF-015` — Persistance des effets après la mort

**Statut :** décision approuvée par le propriétaire du projet. Les huit règles `CLF-015-R01` à `CLF-015-R08`, la matrice de référence et le refus strict des définitions d'effets incomplètes sont approuvés. Cette décision s'appuie sur les contrats `MOD-013`, `MOD-019` et `MOD-020` du Modifier & Snapshot Engine.

**État d'exécution :** implémentation `not_started` ; tests `not_executed`. Les scénarios ci-dessous sont des propositions pour le registre de tests ; ils ne sont pas ratifiés comme cas de test formels et n'ont pas été exécutés.

### 16.1 Principe et portée

Une instance d'effet déjà appliquée possède son propre cycle de vie, distinct de celui de l'action qui l'a créée. La fin de l'action créatrice ne supprime donc pas automatiquement l'effet.

La mort de la source, du propriétaire ou du bénéficiaire constitue trois événements distincts. Le traitement d'un effet est déterminé par les politiques déclarées pour les rôles qu'il utilise :

- `SourceDeathPolicy` : comportement lorsque la source de l'effet meurt définitivement ;
- `OwnerDeathPolicy` : comportement lorsque le propriétaire dont dépend l'effet meurt définitivement ;
- `TargetDeathPolicy` : comportement lorsque le bénéficiaire de l'effet meurt définitivement.

Ces axes ne sont pas interchangeables. La mort d'une source ne suffit pas à supprimer un effet qui cible un autre acteur si sa politique autorise sa persistance. Inversement, la persistance après la mort de la source ne permet pas à un effet de rester actif sur un bénéficiaire définitivement mort lorsque sa politique de cible impose son retrait.

La présente décision précise les règles de mort et de nettoyage des effets dans le périmètre d'une `CombatInstance`. Elle ne crée pas de cycle de vie d'effet partagé entre plusieurs instances et ne modifie pas la frontière d'orchestration approuvée par `CLF-014`.

### 16.2 Règles consolidées approuvées

**CLF-015-R01 — Indépendance du cycle de vie des effets**

Une fois appliquée, une instance d'effet possède sa propre identité et son propre cycle de vie. La fin de l'action qui l'a créée ne provoque pas automatiquement sa suppression. Les faits déjà produits et les effets déjà appliqués ne sont pas effacés rétroactivement par la fin de l'action source.

**CLF-015-R02 — Déclaration obligatoire des politiques applicables**

Chaque `EffectDefinition` déclare explicitement les politiques de mort applicables à ses rôles de source, de propriétaire et de bénéficiaire. Une politique nécessaire à l'effet ne peut pas être déduite implicitement ni remplacée par une politique générique du moteur.

**CLF-015-R03 — Mort du bénéficiaire**

Lorsqu'un bénéficiaire meurt définitivement, les effets qui le ciblent sont traités selon leur `TargetDeathPolicy`. Un buff personnel ne reste pas actif sur un acteur définitivement mort lorsque sa politique impose son retrait. La présence d'un effet sur une cible morte ne peut pas être justifiée par la seule persistance de sa source.

**CLF-015-R04 — Mort de la source**

Lorsqu'une source meurt définitivement, ses effets déjà appliqués suivent individuellement leur `SourceDeathPolicy`. Avec `PERSIST_UNTIL_EXPIRY`, un effet déjà appliqué peut rester actif jusqu'à son expiration même si sa source est morte. Une opération ou un impact non encore résolu n'est pas un effet déjà appliqué et reste soumis aux contrats d'annulation du cycle de vie des actions.

**CLF-015-R05 — Mort du propriétaire**

Les effets dépendant d'un propriétaire suivent leur `OwnerDeathPolicy`. Les bonus hérités par les Pals et dépendant directement du propriétaire sont retirés lorsque cette politique l'exige. Les effets déjà appliqués par un Pal sur une cible externe restent soumis à leurs propres politiques ; la mort du propriétaire ne les supprime pas rétroactivement par défaut.

**CLF-015-R06 — Fin de la `CombatInstance`**

Les effets portant `REMOVE_ON_COMBAT_END` sont retirés lors de la finalisation de leur `CombatInstance`, en respectant l'ordre de finalisation déjà approuvé par `CLF-006` : capture de l'état terminal et détermination du résultat avant le nettoyage logique final, puis publication de `COMBAT_FINALIZED` conformément à ce contrat. La fin d'une `CombatInstance` ne supprime pas les effets appartenant à une autre instance ni ne termine ou nettoie implicitement une `MatchSession` ou une `EventSession`.

**CLF-015-R07 — Nettoyage après résolution des réactions causales**

Aucun nettoyage ne doit intervenir pendant `DEATH_PENDING` s'il empêche une réaction létale déjà admise de se résoudre correctement. Les réactions admissibles terminent leur résolution avant la finalisation de la mort ; les effets sont ensuite nettoyés selon leurs politiques respectives. Cette règle préserve notamment les modificateurs nécessaires à une réaction déjà admise, telle que la réflexion du Warbringer.

**CLF-015-R08 — Idempotence du nettoyage**

Chaque instance d'effet ne peut connaître qu'une seule transition terminale. `EXPIRED` représente l'atteinte de l'échéance temporelle ; `REMOVED` représente une suppression pour une autre cause. Si plusieurs conditions de nettoyage sont satisfaites, elles ne produisent qu'une seule transition terminale et ne provoquent ni double retrait, ni double événement terminal, ni contribution statistique résiduelle, ni échéance devenue exécutable après le retrait.

### 16.3 Politiques de cycle de vie reconnues

Les politiques de nettoyage conservées depuis `SYS-002.D.13.5` sont :

| Politique | Comportement |
|---|---|
| `REMOVE_ON_TARGET_DEATH` | Supprimer l'effet lors de la finalisation de la mort de son bénéficiaire. |
| `REMOVE_ON_SOURCE_DEATH` | Supprimer l'effet lorsque sa source est définitivement morte. |
| `REMOVE_ON_OWNER_DEATH` | Supprimer l'effet lorsque le propriétaire requis est définitivement mort. |
| `PERSIST_UNTIL_EXPIRY` | Conserver l'effet jusqu'à son expiration, même si sa source meurt. |
| `REMOVE_ON_COMBAT_END` | Supprimer l'effet lors de la finalisation de son combat. |

Un effet peut être soumis à plusieurs causes de nettoyage, mais celles-ci doivent converger vers une seule transition terminale, conformément à `CLF-015-R08`.

### 16.4 Matrice de référence approuvée

La matrice suivante est approuvée comme référence initiale par catégorie. Les catégories indiquées « selon le profil » ne reçoivent pas de politique universelle supplémentaire : leur définition doit fournir la politique nécessaire.

| Catégorie d'effet | Politique de référence approuvée |
|---|---|
| Buff personnel du combattant | `REMOVE_ON_TARGET_DEATH` |
| Buff personnel d'Éveil | `REMOVE_ON_TARGET_DEATH` |
| Buff offensif hérité par les Pals | `REMOVE_ON_OWNER_DEATH` |
| Débuff temporaire appliqué à un ennemi | `PERSIST_UNTIL_EXPIRY` |
| Dégâts périodiques déjà appliqués à une cible | Selon le profil de l'effet |
| Bouclier sur une cible éliminée | `REMOVE_ON_TARGET_DEATH` |
| Charge P5 Darklord non consommée | Retrait à la mort du bénéficiaire ou à la fin du combat, selon les conditions de cycle de vie déclarées pour la charge |
| Effet permanent de classe | Retrait au changement de configuration ou à la fin du combat, selon sa définition |

Cette matrice ne dispense pas chaque définition d'effet de déclarer ses politiques applicables. Une catégorie ou une mécanique nouvelle ne reçoit aucune politique implicite par analogie.

### 16.5 Refus strict des définitions incomplètes — option A approuvée

Une `EffectDefinition` est invalide pour l'exécution si une politique de mort nécessaire à l'un de ses rôles déclarés est absente ou indéterminée.

Le moteur ne choisit pas de politique par défaut, ne déduit pas la politique depuis le seul nom de la catégorie et ne transforme pas une absence de configuration en persistance ou en suppression automatique. La définition incomplète doit être rejetée avant de pouvoir produire une instance d'effet exécutable.

Cette règle constitue un refus strict (« fail closed ») des configurations incomplètes. Elle n'impose pas de renseigner artificiellement une politique pour un rôle qui n'est pas utilisé par la définition ; elle impose que chaque politique effectivement nécessaire soit explicite.

### 16.6 Scénarios d'acceptation proposés

Les scénarios suivants sont proposés pour le futur registre de tests. Ils ne sont pas encore ratifiés comme cas de test formels et n'ont pas été exécutés.

| ID | Scénario | Résultat attendu |
|---|---|---|
| `CLF-015-T001` | Fin de l'action créatrice d'un effet actif | L'effet conserve son propre cycle de vie. |
| `CLF-015-T002` | Mort de la source avec `REMOVE_ON_SOURCE_DEATH` | L'effet est supprimé selon sa politique. |
| `CLF-015-T003` | Mort de la source avec `PERSIST_UNTIL_EXPIRY` | L'effet reste actif jusqu'à son expiration, sous réserve des autres causes de nettoyage déclarées. |
| `CLF-015-T004` | Mort du propriétaire d'un buff hérité par les Pals | Le buff est supprimé lorsque `OwnerDeathPolicy` le prescrit. |
| `CLF-015-T005` | Débuff Pal déjà appliqué avant la mort du propriétaire | Le débuff suit sa propre politique et n'est pas supprimé rétroactivement du seul fait de la mort du propriétaire. |
| `CLF-015-T006` | Mort du bénéficiaire d'un buff personnel | Le buff est supprimé selon `TargetDeathPolicy`. |
| `CLF-015-T007` | Mort en `DEATH_PENDING` avec réaction déjà admise | Aucun nettoyage prématuré n'empêche la réaction de se résoudre. |
| `CLF-015-T008` | Plusieurs conditions de nettoyage simultanées | Une seule transition terminale est produite. |
| `CLF-015-T009` | Finalisation de la `CombatInstance` | Les effets concernés par `REMOVE_ON_COMBAT_END` sont supprimés dans l'ordre de finalisation approuvé. |
| `CLF-015-T010` | Suppression d'une instance d'effet | Les contributions et échéances associées sont invalidées sans résidu ni exécution ultérieure. |

### 16.7 Limites de l'approbation

La présente approbation fixe l'indépendance du cycle de vie des effets déjà appliqués, la distinction entre source, propriétaire et bénéficiaire, les huit règles `CLF-015-R01` à `CLF-015-R08`, les politiques de nettoyage reconnues, la matrice de référence par catégorie et le refus strict des définitions d'effets incomplètes.

Elle ne ratifie pas globalement les vingt contrats CLF, ne constitue pas une implémentation et ne prouve pas l'exécution des scénarios d'acceptation. Les détails de validation du schéma `EffectDefinition`, la couverture exhaustive des catégories d'effets et les cas spécifiques non présents dans la matrice restent à formaliser dans les contrats concernés, sans politique implicite.

---

**Fin du document — décisions de conception CLF-001 à CLF-015 approuvées, sans ratification globale des contrats CLF.**
