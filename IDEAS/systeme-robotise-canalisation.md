# Concept — Système robotisé de détection et réparation des fuites d'eau

- **Origine :** discussion de l'Innovation Lab du 28 décembre 2026.
- **Statut :** concept exploratoire, non prototypé.
- **Problème :** localiser et réparer les fuites dans des réseaux d'eau, notamment lorsque les conduites sont difficiles d'accès ou enterrées.

## Vision proposée

Combiner une cartographie du réseau, une inspection robotisée et des unités de réparation afin de détecter une fuite, en déterminer la position, puis dépêcher une unité capable de poser un colmatage adapté.

## Architecture envisagée

1. **Cartographie du réseau** : plan du réseau, éventuellement représentation 3D, topologie, raccords et points d'accès.
2. **Inspection** : robot de petite taille circulant dans la conduite ou solution d'inspection adaptée au type de réseau; capteurs pour détecter une anomalie.
3. **Localisation** : combinaison de mesures (pression, position estimée, repères, odométrie ou autres moyens à étudier) pour déterminer où se trouve la fuite.
4. **Coordination** : poste de contrôle qui reçoit les observations et organise l'intervention.
5. **Réparation** : robot ou outil spécialisé appliquant un manchon mécanique ou un patch compatible avec les conditions de la conduite.
6. **Vérification** : contrôle après réparation, notamment par essai de pression et surveillance de la fuite.

## Pistes proposées par l'utilisateur

- Comparaison de pressions à différents points.
- Robot extérieur entourant la conduite; difficulté reconnue pour les conduites enterrées.
- Conduite à double paroi avec espace annulaire pour un robot; difficulté d'accès à l'enveloppe externe identifiée.
- Caractéristiques de guidage/intégration prévues dès la fabrication des conduites.
- Alternative d'un robot circulant à l'intérieur du tuyau.
- Carte 3D et poste de contrôle.
- Un robot inspecteur qui détecte et appelle des robots réparateurs placés à intervalles (exemple évoqué : environ 10 m).
- Propulsion inspirée du mouvement des poissons, puis terme corrigé « manchettes »; mécanisme exact non établi.
- Possibilité d'un déplacement avec ou contre le courant.
- Colmatage par manchon caoutchouc serré mécaniquement ou patch adhésif sous l'eau.

## Limites à résoudre

- La détection d'eau ne fournit pas automatiquement une localisation exacte.
- Une carte préchargée ne suffit pas à localiser le robot en temps réel.
- Les conduites comprennent des coudes, vannes, raccords, changements de diamètre et dépôts.
- Il faut garantir la compatibilité des matériaux avec l'eau potable et la pression de service.
- Le colmatage doit être testé sur différents diamètres, matériaux, tailles de fuite et conditions hydrauliques.
- La récupération du robot en cas de panne ou de blocage est indispensable.

## Premier prototype recommandé

Ne pas commencer par un réseau complet ni par des nanorobots. Construire un banc d'essai transparent et pressurisé avec une section de tuyau, un défaut de fuite contrôlé, un moyen de détection et un outil de colmatage. Mesurer la précision de localisation, le temps d'intervention, le taux de réussite et la tenue après remise en pression.

## Indicateurs à mesurer

- précision de localisation (cm ou m);
- taux de détection des fuites;
- taux de réparations réussies;
- tenue à la pression après réparation;
- temps d'intervention;
- taux de robots bloqués/perdus;
- coût par fuite réparée;
- compatibilité sanitaire des matériaux.

## Précaution de propriété intellectuelle

Ce document est une trace de travail et une description de concept, pas un brevet ni une preuve de nouveauté. Avant toute divulgation technique détaillée ou présentation à des partenaires, examiner les antériorités et les options de protection applicables. Le dépôt GitHub est public : ne pas y publier de paramètres confidentiels ou de détails que l'on souhaite garder secrets.
