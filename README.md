# SYS-002 — Idle RPG

Projet personnel de RPG mobile idle/AFK original, solo et hors ligne, conçu pour Android avec Unity 6 et C#.

Le dépôt sépare la spécification de conception, les décisions normatives et l'implémentation future. Les mécaniques générales peuvent s'inspirer de références du genre ; l'univers, les assets, les interfaces et le code du projet doivent rester originaux.

## État du projet

| Domaine | État |
|---|---|
| Spécification fonctionnelle | En cours de consolidation documentaire |
| Référentiel canonique | [GDD SYS-002 v1.3.0](docs/GDD/SYS-002_REFERENTIEL_V1.3.0/README.md) |
| Implémentation Unity | `not_started` |
| Tests d'exécution | `not_executed` |
| Branche principale | `main` |

Aucune validation documentaire ne constitue une preuve d'implémentation ou d'exécution de tests.

## Documentation

- [Référentiel GDD SYS-002 v1.3.0](docs/GDD/SYS-002_REFERENTIEL_V1.3.0/README.md)
- [GDD canonique intégral](docs/GDD/SYS-002_REFERENTIEL_V1.3.0/GDD_CANONIQUE_INTEGRAL.md)
- [Contrôle qualité et couverture](docs/GDD/SYS-002_REFERENTIEL_V1.3.0/CONTROLE_QUALITE_ET_COUVERTURE.md)
- [Statuts, restrictions et éléments en attente](docs/GDD/SYS-002_REFERENTIEL_V1.3.0/STATUTS_ET_RESTRICTIONS.md)
- [Méthode de maintenance documentaire](docs/GDD/SYS-002_REFERENTIEL_V1.3.0/CONTRIBUTION_ET_MAINTENANCE.md)

## Périmètre documentaire v1.3.0

- 14 chapitres structurés et reliés à l'historique source.
- 102 contrats explicitement ratifiés du Shared Combat Engine : `CORE`, `LIFE`, `SCHED`, `DMG`, `MOD` et `PAL`.
- 136 interventions décisionnelles suivies : 112 validations explicites, 20 prescriptions/corrections et 4 confirmations contextuelles, ces dernières conservant un niveau de preuve distinct.
- 2 dossiers de décisions complémentaires postérieurs à l’export historique : T151 (`SYS-002.D.12.3.25.1`) et le dossier de décisions de conception D.13.7, conservés séparément dans `decisions/`.
- 20 contrats `CLF-001` à `CLF-020` encore `pending_validation` ; les décisions de conception D.13.7 ne valent pas ratification globale.
- Le dossier D.13.7 porte le nom `CLF-001-015`, mais son champ « Portée » décrit explicitement `CLF-006` à `CLF-015` ; cette divergence est signalée sans inférence. Prochain point d’audit : `CLF-016`.
- `SYS-002.D.13.8` encore `not_started`.

La v1.3.0 conserve la rectification propriétaire T151 du profil Warbringer et ajoute le dossier de décisions de conception D.13.7. Les 20 contrats CLF restent non ratifiés. La v1.2.0 demeure l’instantané documentaire précédent ; la v1.1.1 est l’instantané historique antérieur. Le rapport de contrôle décrit les limites de la reconstruction : il vérifie la traçabilité et l'intégrité structurelle, pas la validité mathématique indépendante de chaque formule.

## Structure prévue

```text
.
├── docs/
│   └── GDD/
│       └── SYS-002_REFERENTIEL_V1.3.0/
├── unity/                 # Projet Unity à ajouter lors de l'implémentation
├── README.md
└── .gitignore
```

## Règles de versionnement

- Le Markdown est le format source des spécifications.
- Les versions publiées du GDD sont immuables ; toute décision approuvée produit une nouvelle version.
- Les décisions non approuvées, les calibrations en attente et les statuts d'implémentation restent explicitement identifiés.
- Les corrections supplantent les règles antérieures sans effacer leur trace historique.
- Chaque publication doit passer le contrôle `python outils/gdd.py verify` dans le dossier du référentiel.


Les décisions complémentaires T151 et D.13.7 sont conservées dans le dossier `decisions/` du référentiel ; l’historique source original demeure gelé.