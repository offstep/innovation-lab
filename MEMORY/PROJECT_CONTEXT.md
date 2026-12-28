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

## Concept en cours : distributeur automatique connecté par QR fixe

### Éléments proposés par l'utilisateur

- Le QR code est fixé sur le distributeur, pas généré sur un ticket.
- Le distributeur n'affiche qu'un seul QR code fixe, afin d'éviter d'avoir à l'équiper d'un écran important ou fragile.
- Le client utilise son téléphone pour scanner ce QR code, identifier le distributeur et accéder au parcours de commande.
- L'utilisateur a proposé des mécanismes de suivi physique du stock et de la distribution, notamment un poussoir mécanique, des capteurs de position et une détection du passage du produit.
- L'utilisateur a exploré un système de trappes/clapets et une détection pour éviter que plusieurs produits ne passent.
- L'utilisateur a questionné l'intérêt de protéger excessivement un produit déjà commandé mais non récupéré, estimant que son abandon peut être intentionnel et qu'une règle simple pourrait suffire.
- L'utilisateur a ensuite proposé de changer le modèle économique/opérationnel : au lieu de « paiement puis livraison », adapter le parcours en « paiement à la livraison ».
- L'échange n'a pas encore fixé précisément le mécanisme de ce paiement à la livraison. Ne pas présumer qu'il s'agit d'espèces, d'un paiement mobile hors ligne ou d'un terminal embarqué : demander à l'utilisateur de préciser son mécanisme.

### Problèmes et distinctions techniques à conserver

- Un QR fixe identifie la machine ou ouvre son parcours; il ne prouve pas à lui seul qu'un paiement a été effectué.
- Un compteur de stock ou un capteur de position du poussoir ne prouve pas nécessairement qu'un produit a été effectivement délivré.
- Un capteur de passage prouve le passage dans une zone donnée, pas forcément la récupération par le client.
- Il faut distinguer abandon volontaire, panne mécanique, blocage de trappe et coupure d'alimentation avant de décider du remboursement ou de la remise en stock.
- Le paiement électronique classique peut nécessiter une communication avec le prestataire pour obtenir une autorisation. Un distributeur hors ligne ne peut pas recevoir instantanément une confirmation serveur sans canal de communication ou protocole d'autorisation hors ligne adapté.
- L'assistant a introduit le défi du paiement électronique pendant une coupure Internet, puis a mal suivi la réponse de l'utilisateur en mélangeant les architectures. L'utilisateur a explicitement signalé cette confusion. À l'avenir, reprendre exactement le modèle qu'il décrit avant d'évaluer sa faisabilité.

## État actuel

- Dépôt : https://github.com/offstep/innovation-lab
- Le dépôt était vide lors de son initialisation documentaire.
- Première idée documentée : système de distributeur automatique à QR fixe et réflexion sur le paiement à la livraison.
- Prochaine précision attendue : comment l'utilisateur conçoit exactement le paiement électronique « à la livraison » lorsque la machine n'a pas Internet.
