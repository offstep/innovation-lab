# Mémoire du projet — Innovation Lab

## Objectif

Construire un portefeuille d'idées et d'innovations pouvant être étudiées, prototypées, protégées si elles remplissent les conditions légales, puis éventuellement commercialisées (licence, prototype, cession ou savoir-faire).

## Règles de collaboration

- L'utilisateur est l'auteur des propositions qu'il formule. L'assistant doit distinguer explicitement ses propres suggestions de celles de l'utilisateur.
- Enregistrer les réponses et raisonnements importants de l'utilisateur, pas seulement le résultat final.
- Préserver l'ordre chronologique : idée initiale → objections → corrections → décision actuelle.
- Ne pas réécrire rétroactivement une idée pour la rendre plus convaincante.
- Lorsqu'une information manque, la marquer « à clarifier » plutôt que l'inventer.
- Lorsque l'utilisateur corrige l'assistant, enregistrer la correction et l'appliquer par la suite.
- À chaque session de conception significative, mettre à jour le journal de session et, si nécessaire, les fiches d'idées et décisions.
- Les notes sur 20 doivent être sévères, argumentées et cohérentes avec la grille dans `skills/score-20/SKILL.md`.

## Concept 1 — Distributeur automatique connecté par QR fixe

### Éléments proposés par l'utilisateur

- Le QR code est fixé sur le distributeur, pas généré sur un ticket.
- Le distributeur n'affiche qu'un seul QR code fixe, afin d'éviter d'avoir à l'équiper d'un écran important ou fragile.
- Le client utilise son téléphone pour scanner ce QR code, identifier le distributeur et accéder au parcours de commande.
- L'utilisateur a proposé des mécanismes de suivi physique du stock et de la distribution, notamment un poussoir mécanique, des capteurs de position et une détection du passage du produit.
- L'utilisateur a exploré un système de trappes/clapets et une détection pour éviter que plusieurs produits ne passent.
- L'utilisateur a questionné l'intérêt de protéger excessivement un produit déjà commandé mais non récupéré, estimant que son abandon peut être intentionnel et qu'une règle simple pourrait suffire.
- L'utilisateur a ensuite proposé de changer le modèle opérationnel : au lieu de « paiement puis livraison », adapter le parcours en « paiement à la livraison ».
- Le mécanisme exact de paiement à la livraison reste à clarifier. Ne pas présumer qu'il s'agit d'espèces, d'un paiement mobile hors ligne ou d'un terminal embarqué.

### Distinctions techniques

- Un QR fixe identifie la machine ou ouvre son parcours; il ne prouve pas à lui seul qu'un paiement a été effectué.
- Un compteur de stock ou un capteur de position du poussoir ne prouve pas nécessairement qu'un produit a été effectivement délivré.
- Un capteur de passage prouve le passage dans une zone donnée, pas forcément la récupération par le client.
- Il faut distinguer abandon volontaire, panne mécanique, blocage de trappe et coupure d'alimentation avant de décider du remboursement ou de la remise en stock.
- Un paiement électronique confirmé en temps réel par un prestataire nécessite un canal de communication; un scénario hors ligne exige un protocole spécifique et une gestion explicite du risque.

## Concept 2 — Flux Grid (réseau mondial de distribution énergétique sans fil)

### Origine et statut documentaire

Le 28 décembre 2026, dans un défi visant à repenser la batterie, l'utilisateur a partagé un document conceptuel intitulé « Architecture du système Flux Grid ». Le texte fourni contient aussi des formulations à la deuxième personne (« ton idée ») et des passages d'explication qui semblent être un commentaire antérieur de l'assistant. Pour éviter une attribution erronée, le dépôt conserve les éléments comme **concept présenté par l'utilisateur dans cette session**, sans prétendre que chaque terme ou détail technique a été inventé par lui seul. Les contributions de l'assistant sont identifiées séparément dans le journal de session.

### Architecture décrite dans le document présenté

1. **SOURCE — production énergétique**
   - Sources envisagées : solaire orbital, géothermie, énergie océanique et, à l'avenir, fusion nucléaire.
   - Des « Flux Converters » convertiraient l'électricité produite en un mode de transmission appelé dans le concept « Fluxons / champ résonant ».

2. **DIFFUSION — réseau mondial**
   - Satellites « FluxNet », tours terrestres et relais atmosphériques (drones ou stations haute altitude).
   - Une « nappe énergétique résonante » assurerait la diffusion.
   - Une IA « FluxNet AI » ajusterait la distribution selon la demande, la météo et les anomalies.

3. **RÉCEPTEUR — appareils compatibles**
   - Nano-antennes et convertisseur résonant pour capter et convertir l'énergie.
   - Micro-stockage de secours pour quelques minutes ou heures.
   - Usages envisagés : téléphones, véhicules, drones et maisons.
   - Identité d'appareil appelée « Flux ID ».

4. **SÉCURITÉ**
   - Authentification des appareils, quotas et plafonds de puissance.
   - Surveillance de l'exposition biologique et coupure automatique en cas de dépassement des seuils.
   - Détection d'anomalies, redondance et reroutage.
   - Micro-réseaux locaux et stockage tampon pour les zones mortes ou les pannes.

5. **Modèle économique**
   - Fournisseur énergétique mondial avec abonnement, consommation ou accès premium.

### Raisonnement et précisions de l'utilisateur

- L'utilisateur explique que l'objectif est de supprimer ou réduire la dépendance aux batteries conventionnelles en alimentant les appareils depuis un réseau énergétique distribué.
- Il compare explicitement le fonctionnement de Flux Grid à celui d'Internet.
- À la question de préciser cette comparaison, l'utilisateur confirme qu'il imagine que chaque relais reçoit l'énergie puis la transmet au relais suivant jusqu'à l'appareil récepteur.
- L'utilisateur ajoute une hypothèse de conception : si l'énergie devient abondante, les concepteurs pourraient créer des composants qui consomment beaucoup moins; selon son raisonnement, la rareté de l'énergie aurait historiquement incité à développer des appareils plus économes. Cette relation de causalité est une intuition à examiner, pas un fait démontré.
- L'utilisateur indique que l'idée n'est pas entièrement démontrable techniquement à ce stade.

### Analyses techniques de l'assistant — ne pas les attribuer à l'utilisateur

- Certaines briques sont des domaines techniques existants : transmission d'énergie sans fil par induction, radiofréquences/micro-ondes ou laser, réseaux électriques intelligents et solaire spatial.
- « Fluxons » et « champ résonant » ne sont pas, dans ce contexte, des entités physiques établies. Leur nature doit être définie ou remplacée par un mécanisme physique connu.
- Un réseau de relais peut acheminer de l'énergie, mais chaque étape de conversion et de retransmission entraîne des pertes; les relais ne créent pas d'énergie par amplification.
- Le bilan énergétique, la portée, la densité de puissance, la focalisation, l'efficacité de conversion et la sécurité biologique sont des obstacles majeurs.
- L'analogie avec Internet peut être utile pour l'architecture distribuée, le routage, la redondance et la gestion des nœuds. Elle ne suffit pas à définir le mécanisme physique : les données et l'énergie ne se transportent pas de façon interchangeable.
- Il reste à établir si une transmission à relais successifs serait plus efficace et plus pratique qu'une distribution électrique câblée ou que des liaisons sans fil directes.

### Évaluation provisoire

L'assistant a attribué **13/20** au concept tel que présenté dans cette session, avec la grille du skill Score-20. Cette note est une évaluation d'architecture conceptuelle, pas une validation scientifique ni une preuve de nouveauté. Les points forts relevés : architecture en quatre blocs, vision de réseau distribué, attention à la sécurité et aux pannes. Les faiblesses : mécanisme physique central non défini, bilan énergétique absent, performances et sécurité non démontrées. Cette note peut être révisée si le concept est précisé.

### Questions ouvertes

- Quel phénomène physique transporte l'énergie entre les relais ?
- Les relais transmettent-ils directement l'énergie, la convertissent-ils à chaque étape, ou régénèrent-ils un signal énergétique ?
- Comment le réseau limite-t-il les pertes à chaque saut ?
- Quelle puissance doit arriver au récepteur, à quelle distance, avec quel rendement et quelle exposition ?
- Les appareils moins énergivores sont-ils une condition préalable du concept ou une amélioration complémentaire ?

## État actuel

- Dépôt : https://github.com/offstep/innovation-lab
- Concepts documentés : distributeur automatique à QR fixe; Flux Grid.
- Grille d'évaluation : `skills/score-20/SKILL.md`.
- Les défis suivants sont lancés en conversation, mais ne doivent pas être consignés comme des idées de l'utilisateur tant qu'il n'a pas répondu.


## Concept — Afroa : conservation et valorisation anti-gaspillage (28 décembre 2026)

- Nouveau défi exploré après les défis précédents; ne pas lui attribuer un numéro chronologique sans confirmation.
- L'utilisateur propose des chambres froides collectives directement dans les marchés, avec paiement à la nuit et selon l'espace utilisé.
- L'entreprise serait un tiers de confiance : réception, contrôle de l'état des produits, traçabilité et publication des offres anti-gaspillage. Les vendeurs ne publieraient pas eux-mêmes ces offres afin de limiter les déclarations trompeuses et les litiges.
- Le marché serait physique et numérique, avec retrait sur place et livraison.
- Clientèle visée : ménages, restaurants, hôtels, vendeuses de cuisine et PME.
- L'utilisateur a identifié le risque de cannibalisation : des promotions quotidiennes pourraient détourner les clients des produits frais au prix normal. Il a aussi remarqué que les plafonds d'achat individuels peuvent être contournés par des achats groupés.
- L'utilisateur propose une activité de transformation sous la marque **Afroa** : purée de tomates, mélanges tomates-oignons et autres condiments, plusieurs recettes nature ou assaisonnées. Son intention est de privilégier les ingrédients naturels et d'éviter les conservateurs artificiels et additifs inutiles.
- L'utilisateur a précisé que l'emballage devrait pouvoir être chauffé au bain-marie, sans transvaser le produit. Aucun matériau ni procédé final n'est choisi.
- Points de sécurité : les produits pourris/impropres sont rejetés; écraser et faire bouillir ne suffit pas à garantir la conservation ambiante; recette, pH, traitement thermique et emballage doivent être validés par un spécialiste.
- Une première simulation économique a été produite, mais ses chiffres sont purement hypothétiques et ne constituent ni étude de marché, ni devis, ni preuve de rentabilité. La structure des coûts doit être recalculée en distinguant charges fixes et variables. La note Score-20 n'a pas encore été attribuée, à la demande de l'utilisateur qui veut d'abord examiner la rentabilité.
- Détails et hypothèses dans le journal de session du 28 décembre 2026; fiche dans IDEAS/AFROA-ecosysteme-anti-gaspillage.md.
- Le dépôt étant public, ne pas ajouter de recettes, proportions, paramètres industriels ou savoir-faire confidentiels sans attirer l'attention sur la confidentialité et la propriété intellectuelle.


## Défi — Objets perdus, routines et mémoire contextuelle (28 décembre 2026)

- L'utilisateur a remis en question l'idée d'équiper systématiquement les objets d'un GPS/Bluetooth : coûts, encombrement, alimentation, compatibilité, adoption par les fabricants et dépendance au téléphone.
- Il a aussi critiqué les rangements imposés (porte-clés, porte-lunettes, station à l'entrée), car ils supposent une habitude que l'utilisateur peut ne pas adopter.
- L'utilisateur a proposé un rappel contextuel à l'arrivée au domicile pour rappeler de déposer un objet fréquemment oublié, puis a développé l'idée que les habitudes doivent être adaptées à chaque personne.
- Exemples donnés par l'utilisateur : préparer la veille vêtements et accessoires; garder les lunettes dans la mallette ou à l'endroit d'usage; conserver des objets de remplacement selon les lieux; utiliser une télécommande mobile ou dupliquée lorsque compatible.
- L'utilisateur a évoqué une mémoire auxiliaire cerveau-machine, en référence à Elon Musk. Correction : Starlink est le réseau Internet par satellites; Neuralink est l'entreprise d'interface cerveau-machine visée. Une extension de mémoire capable de restituer directement où un objet a été déposé reste spéculative et n'est pas une capacité démontrée de Neuralink.
- Conclusion de conception : avant de créer un nouveau produit, vérifier si une routine personnalisée ou une solution de substitution existante résout déjà suffisamment le problème. Un problème observable ne justifie pas automatiquement un nouvel équipement.
- Limites : aucun sondage, prototype ou test utilisateur n'a été réalisé; les exemples ne prouvent pas que ces habitudes fonctionnent pour tous. L'affirmation « 99 % » évoquée dans la conversation n'est pas une statistique vérifiée.
- Note finale annoncée : **18,5/20** pour le raisonnement de cette session, après réévaluation depuis 17/20. La note valorise surtout l'analyse critique et la remise en question du besoin de produit; elle ne constitue pas une validation technique, commerciale ou scientifique.
- Détails : `SESSIONS/2026-12-28-objets-perdus-et-memoire-contextuelle.md`; fiche : `IDEAS/objets-perdus-routines-et-memoire-contextuelle.md`.
