# LEVELUP — Archive d'améliorations

Ce dossier conserve les analyses de systèmes externes, les pistes d'amélioration, les décisions, les prototypes et leur progression.

## Règle de reprise
Quand l'utilisateur mentionne **« levelup »**, ouvrir d'abord ce dossier, lire le journal et les décisions, puis reprendre au dernier état enregistré. Ne pas recommencer l'analyse depuis zéro et ne pas considérer une piste comme validée sans décision explicite.

## Structure
- `001-the-delegation-review.md` — analyse de The Delegation et première piste d'amélioration.
- À venir : une fiche par amélioration, avec objectif, justification, architecture, risques, étapes, tests et statut.

## Principes
- Séparer faits vérifiés, interprétations et hypothèses.
- Préserver l'existant : toute amélioration de Chapeau de Paille doit être évaluée sans casser son moteur d'orchestration.
- Ne pas copier les assets de The Delegation : son README indique que le code est sous MIT, mais que les assets 3D et modèles sont sous CC BY-NC 4.0 et nécessitent une autorisation pour un usage commercial.
- Documenter les limites, dépendances, coûts et critères d'acceptation.
- Statuts : À étudier, Conception, En cours, À tester, Validé, Abandonné.

## État initial
- Première source étudiée : [The Delegation](https://github.com/arturitu/the-delegation).
- Première amélioration cadrée : une couche visuelle de travail vivante (organisation des équipes, activité des agents, flux de tâches et transparence), au-dessus du moteur d'orchestration existant.
