# Statuts, restrictions et périmètre non encore ratifié

## Sémantique des états

- `proposed` : proposition écrite sans approbation.
- `pending_validation` : ensemble de contrats soumis, non encore accepté.
- `functionally_specified` : comportement normé dans le GDD, pas de code livré.
- `calibration_pending` : valeur ou comportement chiffré à confirmer.
- `provisional` : profil accepté comme hypothèse temporaire ; il ne s'agit pas d'une mesure confirmée.
- `not_started` : implémentation non commencée.
- `not_executed` : aucun résultat de test enregistré.
- `implemented` et `verified` : **réservés aux preuves ultérieures**, jamais inférés d'une validation documentaire.

## Historique des rectifications qui font autorité

| Ancienne formulation | Référence originale | Règle active | Source |
|---|---|---|---|
| Godot / GDScript | Début du projet | Unity 6 / C# | T076–T078 |
| Évasion portée `inherit` | T013 | Portée `expanded`, plafonds PvE 100 %, PvP 80 % | T014 |
| Croissance acolytes convexes / exponentielles | T049–T050 | Croissance linéaire constante | T051–T052 |
| Fusion candidats = `all_catalog_entries` | T064 | Carte débloquée par tirage préalablement | T065 |
| Profil passifs Warbringer `warrior_passives_patch_v0.1` (paliers 30/40/50/70/100, P4 à 60 %) | T117, T121–T122 | `warrior_passives_warbringer_v0.2` : P1 niv. 50 ; P2/P3 niv. 70 ; P4 80 % Warmonger / 160 % Warbringer éveillé ; P5 à l'Éveil | T151 |
| Débuff actif Warbringer `PATCH_REFERENCE` (-40 points) | T118 | +60 % de dégâts de contre-attaque subis pendant 8 s, avec `KNOCKUP` sur contre-attaque | T151 |

## Périmètre non validé

- `SYS-002.D.13.7.12.1`: `CLF-001` à `CLF-020` = `pending_validation`. Le dossier complémentaire D.13.7 consigne des décisions de conception approuvées, mais **ne ratifie pas globalement les vingt contrats**. Le nom du dossier CLF-001-015 et son champ « Portée » (CLF-006 à CLF-015) présentent une divergence de périmètre conservée à arbitrer. Prochain point d’audit : `CLF-016`.
- `SYS-002.D.13.8`: `not_started`.
- `SYS-002.D.12.3.25.1` (`T151`) : magnitude numérique de la Défense P2 Warbringer et coefficients AoE de Hache fracassante = `calibration_pending`; implémentation `not_started`; tests `not_executed`.
- Les données des catalogues et coefficients dont la source mentionne `catalog_pending`, `calibration_pending`, `defense_calibration_pending`, `damage_mode_calibration_pending` ou `unknown` restent ouvertes.
- Les résultats d'exécution de tests et l'implémentation Unity ne sont pas inférés du GDD.

La conversation originale est une **preuve historique**, non une seconde source normative active. Le document canonique est constitué des chapitres, des clauses contractuelles approuvées, et des rectifications datées.


## Décisions complémentaires postérieures à l’export historique

- `SYS-002.D.12.3.25.1` (`T151`) : rectification du profil Warbringer, conservée séparément de l’export historique.
- `SYS-002.D.13.7` : dossier de décisions de conception Combat Lifecycle conservé dans `decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md`. Il ne modifie pas l’export historique ni le CSV des contrats ratifiés ; les contrats CLF restent `pending_validation`.
