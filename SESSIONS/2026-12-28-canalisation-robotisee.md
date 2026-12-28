# Session — Détection et réparation robotisée des fuites de canalisations

Date de la discussion : 28 décembre 2026  
Statut : concept exploratoire — aucune validation expérimentale déclarée.

## Problème étudié
Détecter précisément les fuites dans les réseaux de canalisations d'eau et, si possible, intervenir sans devoir ouvrir de longues portions du réseau.

## Propositions formulées par l'utilisateur

1. **Localisation par pression** : comparer les pressions mesurées à différents points du réseau pour aider à localiser une fuite, avec représentation du réseau sous forme de plan/cartographie 3D.
2. **Robot extérieur** : envisager un petit robot cylindrique qui entoure le tuyau, se déplace le long de celui-ci et détecte la présence d'eau. Limite identifiée par l'utilisateur : les conduites enterrées dans le sol rendent ce déplacement extérieur difficile.
3. **Conduite à double paroi** : placer la conduite d'eau dans une enveloppe externe plus large, laissant un espace annulaire pour un robot. L'utilisateur a lui-même relevé qu'une réparation pourrait nécessiter de découper ou d'ouvrir l'enveloppe extérieure.
4. **Conception intégrée** : prévoir dès la fabrication des conduites des caractéristiques facilitant le déplacement ou l'intervention de robots.
5. **Robot intérieur** : explorer un robot circulant à l'intérieur de la conduite d'eau, éventuellement avec une géométrie adaptée, pour inspecter et appliquer un dispositif de colmatage.
6. **Cartographie et coordination** : disposer d'un poste de contrôle et d'une carte 3D du réseau, transmise au robot pour l'aider à s'orienter et guider les interventions.
7. **Architecture en équipe** : un robot d'inspection patrouille, repère et enregistre une fuite, puis sollicite des robots de réparation positionnés à intervalles le long du réseau (exemple évoqué : environ 10 m). Le terme « nanorobots » a été utilisé comme vision futuriste; une première réalisation réaliste devrait plutôt étudier des robots de petite taille.
8. **Déplacement** : l'utilisateur a évoqué un mouvement inspiré des poissons, puis a corrigé la formulation par « manchettes » (terme dicté vocalement, mécanisme exact à clarifier). Il a envisagé que le robot puisse être entraîné par le courant et éventuellement progresser contre celui-ci. Les roues en caoutchouc ont été une suggestion de l'assistant, pas une proposition de l'utilisateur.
9. **Guidage et alimentation** : l'utilisateur a évoqué des conducteurs/circuits intégrés au réseau et une carte préchargée. Une carte seule ne donne toutefois pas la position réelle du robot; il faut un moyen de localisation/odométrie ou des repères.
10. **Colmatage** : options explorées : manchon/sleeve en caoutchouc serré mécaniquement, puis patch adhésif étanche applicable sous l'eau. Les adhésifs sous-marins ne nécessitent pas tous de l'oxygène ou une combustion pour durcir; leurs propriétés doivent être testées.

## Contributions et analyses de l'assistant

- Distinguer détection, localisation précise, accès à la fuite et réparation : ce sont quatre fonctions différentes.
- Un capteur de présence d'eau ne suffit pas nécessairement à déterminer l'emplacement exact d'une fuite.
- Un robot dans une conduite potable doit être compatible avec l'eau destinée à la consommation, les pressions, les débits, les dépôts et les opérations de nettoyage.
- Un système de réparation doit considérer la géométrie de la fuite, l'état de surface, la pression, la tenue mécanique, la durée de polymérisation et la durabilité du patch.
- L'estimation d'une efficacité de réparation supérieure à 80 % reste une attente, non une performance démontrée.
- La propulsion, l'alimentation, la communication, la localisation, le franchissement des coudes/raccords et la récupération du robot restent à concevoir et tester.

## Risques et questions ouvertes

- Comment accéder à une conduite enterrée et connaître sa topologie réelle?
- Comment franchir vannes, coudes, réductions, raccords et dépôts?
- Comment maintenir une position précise malgré le courant et les changements de pression?
- Comment alimenter et communiquer avec le robot sur de longues distances?
- Comment empêcher qu'un robot ou un patch ne contamine l'eau potable?
- Comment intervenir sans aggraver la fuite ni réduire excessivement le diamètre utile?
- Comment vérifier que la réparation tient sous pression et dans le temps?
- Comment récupérer un robot bloqué?

## État de maturité

Concept d'architecture et pistes techniques. Les composants génériques (capteurs, robots d'inspection de conduites, cartographie, matériaux de colmatage) existent sous différentes formes, mais leur intégration dans le système proposé n'est pas démontrée ici. Aucune maquette, essai hydraulique ou validation terrain n'est documenté dans cette session.

## Attribution et intégrité du raisonnement

Les propositions listées comme venant de l'utilisateur sont distinguées des analyses et suggestions de l'assistant. En particulier, les roues en caoutchouc sont une suggestion de l'assistant et ne doivent pas être attribuées à l'utilisateur. Le terme « manchettes » demeure à clarifier sans lui inventer un mécanisme.
