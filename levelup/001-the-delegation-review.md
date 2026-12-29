# 001 — The Delegation : analyse et première amélioration

**Statut :** Conception initiale  
**Source :** https://github.com/arturitu/the-delegation  
**Projet cible potentiel :** Chapeau de Paille  
**Dernière mise à jour :** 2026-12-29

## 1. Ce qui a été observé

La documentation publique de The Delegation décrit un environnement 3D destiné à explorer, concevoir et manipuler des systèmes d'agents IA.

Fonctionnalités annoncées dans son README :
- équipes préconfigurées et éditeur de flux d'équipe basé sur React Flow ;
- attribution de modèles par agent (la documentation consultée met Gemini en avant) ;
- sorties multimodales annoncées : texte, image, musique et vidéo ;
- suivi des tokens et des coûts ;
- validation humaine des propositions, avec option d'auto-approbation ;
- journaux techniques pour les appels LLM, outils et réponses structurées ;
- représentation 3D avec agents/NPC, postes de travail, déplacements et états d'activité ;
- visualiseur d'équipe, inspecteur d'agent, Kanban et journal d'actions.

La page de démonstration consultée était dans un état vide : aucun brief actif, aucune tâche et aucune consommation de tokens. Les capacités ci-dessus sont donc celles annoncées par la documentation, pas une validation indépendante de leur fonctionnement réel.

## 2. Lecture stratégique

L'intérêt principal n'est pas de remplacer le moteur d'orchestration de Chapeau de Paille. C'est de rendre un système multi-agents plus compréhensible et observable.

Trois idées méritent d'être étudiées :
1. **Espace de travail vivant :** visualiser les équipes et l'activité sans transformer l'interface en simple animation décorative.
2. **Graphe organisationnel :** montrer les rôles, les relations, les missions et les dépendances entre agents.
3. **Observabilité :** rendre visibles les statuts, les actions, les validations, les coûts et les journaux.

## 3. Première amélioration proposée — LEVELUP-001

### Nom
**Vue opérationnelle vivante de Chapeau de Paille**

### Objectif
Ajouter une couche de visualisation claire au-dessus du système existant afin que l'utilisateur comprenne rapidement qui travaille, sur quelle mission, avec quel modèle, à quel coût et avec quel résultat.

### Périmètre fonctionnel envisagé
- Vue équipe : rôles et relations entre agents.
- Vue missions : file d'attente, en cours, en attente de validation, terminées et en erreur.
- Fiche agent : rôle, fournisseur/modèle choisi, mission courante et dernières actions.
- Journal d'activité : événements horodatés et traçables.
- Coûts : tokens/coûts par mission et par agent lorsque les données sont disponibles.
- Contrôle humain : approbation explicite avant toute action sensible ou dépense non autorisée.

### Contraintes non négociables
- Conserver le choix manuel du fournisseur et du modèle par mission.
- Ne pas lancer spontanément des agents ou des missions.
- Ne pas introduire un système d'auto-approbation par défaut.
- Ne pas remplacer le backend d'orchestration existant.
- Ne pas inventer d'état d'activité : l'interface doit refléter les événements réellement enregistrés.
- Prévoir une interface utile sur mobile et ordinateur ; la 3D reste facultative et ne doit pas dégrader les performances.

### Découpage de réalisation
1. **Audit du modèle existant :** identifier les entités, statuts, événements, données de coûts et API réellement disponibles dans Chapeau de Paille.
2. **Vue 2D fiable :** construire d'abord une vue équipe/missions et un journal d'activité à partir des données existantes.
3. **Inspecteur :** ajouter le détail d'un agent et d'une mission.
4. **Indicateurs :** relier coûts et tokens aux données réelles, sans estimation présentée comme mesure.
5. **Couche spatiale optionnelle :** seulement après validation de la vue 2D, expérimenter une représentation 3D légère.

### Critères d'acceptation
- Chaque statut affiché correspond à une donnée réelle du backend.
- Une mission peut être suivie de sa création à son résultat.
- Le fournisseur et le modèle choisis restent visibles.
- Les coûts affichés sont traçables et leur absence est signalée.
- L'utilisateur garde le contrôle des validations et des actions.
- La vue n'empêche pas l'usage normal du tableau de bord, notamment sur mobile.

## 4. Licence et réutilisation

Le README consulté indique :
- code source sous licence MIT ;
- assets 3D et modèles sous licence CC BY-NC 4.0.

Conséquence : ne pas intégrer les assets 3D dans un produit commercial sans autorisation explicite. Toute réutilisation de code doit respecter la licence MIT et ses obligations. Préférer une implémentation indépendante des idées d'interface.

## 5. Prochaine action enregistrée

Auditer le dépôt Chapeau de Paille pour cartographier :
- les modèles de données agent/mission/conversation ;
- les endpoints et événements disponibles ;
- les statuts et transitions réellement implémentés ;
- les données de coûts/tokens ;
- les composants UI réutilisables.

**Ne pas commencer une refonte 3D avant cet audit.**
