# Énergie 3D

🇫🇷 Français · [🇬🇧 English](./README.en.md)

[← Tous les projets Power BI](../README.md) · [▶ Voir la vidéo complète avec la voix (2 min 44)](https://jeffersonkuku.github.io/#nrj) · [▶ Watch in English (2 min 40)](https://jeffersonkuku.github.io/?lang=en#nrj)

> **Un rapport Power BI pour suivre, expliquer et réduire la consommation d’énergie de quatre sites, avec une 3D qui montre ce que dit chaque graphique.**  
> *A Power BI report to track, explain and cut the energy use of four sites, with a 3D view that shows what each chart says.*

<a href="https://jeffersonkuku.github.io/#nrj"><img src="./images/apercu.gif" alt="Énergie 3D en mouvement" width="100%"></a>

## En 30 secondes

**Le problème :** une facture dit combien on a payé. Elle ne dit pas quel étage dérive, ce qui tourne la nuit, ni par quoi commencer.

**La solution :** six pages, une question par page. À gauche les graphiques, à droite une 3D qui explique la même chose.

**Le résultat :** on voit l’étage à contrôler, le talon de nuit, la distance avec l’engagement du contrat, et l’action qui fait gagner le plus.

*A bill tells you what you paid, not which floor drifts, what runs at night, or where to start. Six pages, one question each, with charts on the left and a 3D view on the right.*

```mermaid
flowchart LR
    A["Combien ?"] --> B["Quand ?"]
    B --> C["Où ça part ?"]
    C --> D["L’objectif est-il tenu ?"]
    D --> E["Quoi faire ?"]
```

## Les écrans, un par un

### 1. En bref

<img src="./images/01-en-bref.webp" alt="En bref" width="100%">

Les quatre sites sur douze mois : électricité, chaleur, gaz et eau. Vert, on consomme moins ; orange, un peu plus. Les raisons sont juste en dessous : météo, pannes, actions.

*Four sites over twelve months. Green means less energy, orange a bit more, with the reasons below.*

### 2. Un bâtiment, étage par étage

<img src="./images/02-batiment.webp" alt="Un bâtiment, étage par étage" width="100%">

Un clic sur un bâtiment et les sous-compteurs parlent : ici, le niveau 5 monte de 7 % alors que tous les autres baissent.

*Click a building: level 5 is up 7% while every other floor is down.*

### 3. Mois par mois

<img src="./images/03-mois-par-mois.webp" alt="Mois par mois" width="100%">

Le mois réel, le même mois un an avant, et la référence corrigée par la météo (DJU). En 3D, un cube vaut 20 MWh. On lit en MWh, en euros ou en CO₂.

*Actual month, last year, and a baseline corrected with degree days. One cube is 20 MWh.*

### 4. Heure par heure

<img src="./images/04-heure-par-heure.webp" alt="Heure par heure" width="100%">

La courbe de charge de la semaine. À 3 h du matin, il n’y a personne et on appelle encore 547 kW : c’est le talon. 43 % de l’électricité part hors occupation.

*The weekly load curve. At 3 a.m. the buildings are empty and still draw 547 kW.*

### 5. Où ça part ?

<img src="./images/05-ou-ca-part.webp" alt="Où ça part ?" width="100%">

Le schéma électrique : l’arrivée, le tableau général, puis chaque départ. Plus le tuyau est gros, plus on consomme.

*Grid supply, main switchboard, then each circuit. A bigger pipe means more energy.*

### 6. Un usage de près

<img src="./images/06-production-de-froid.webp" alt="Un usage de près" width="100%">

Le froid pèse 19 % du total et monte de 3 %. On ouvre la ligne et on trouve les groupes froids, site par site.

*Cooling is 19% of the total, up 3%. Open the line to see the chillers, site by site.*

### 7. L’objectif

<img src="./images/07-objectif.webp" alt="L’objectif" width="100%">

Le contrat demande 5 % de moins. En 3D, il faut enlever 5 cubes sur 100 : 4,8 sont déjà partis.

*The contract asks for 5% less: 4.8 cubes out of 5 are already gone.*

### 8. Quoi faire ?

<img src="./images/08-quoi-faire.webp" alt="Quoi faire ?" width="100%">

Les actions, triées par gain annuel, avec leur coût et leur temps de retour. Les devis et les pannes sont placés sur les bâtiments.

*Actions sorted by yearly savings, with cost and payback. Quotes and breakdowns are located on the buildings.*

## Comment c’est calculé

- **Référence corrigée** : la consommation attendue, ajustée avec les degrés-jours. Un hiver doux ne compte pas comme une économie.
- **Talon** : la puissance qui reste appelée la nuit, quand tout est fermé.
- **Hors occupation** : la nuit, le week-end et les jours fériés.
- **Temps de retour** : le coût de l’action divisé par ce qu’elle fait gagner en un an.
- **Relevé impossible** : il est mis de côté et signalé, jamais compté en silence.

## Comment c’est construit

```mermaid
flowchart LR
    X["Compteurs, météo,<br/>actions, devis, pannes"] --> Q["Power Query<br/>nettoyage"] --> M["Modèle de données<br/>et calculs DAX"]
    M --> V["Visuel sur mesure<br/>6 pages"]
    V <--> T["Vue 3D"]
```

- Le modèle ne charge que ce qui sert à l’écran, pour rester fluide.
- Graphiques en SVG et 3D en three.js, dans un seul visuel Power BI fait pour ce rapport. Un clic d’un côté met à jour l’autre.

*The model only loads what the screen needs. SVG charts and a three.js 3D view live in one custom Power BI visual, linked both ways.*

Les images et la vidéo montrent le visuel ouvert dans un navigateur, avec les données inventées.

*Images and video show the visual running in a browser, with made-up data.*

## Projet privé

Les sites, les compteurs, les prix et les chiffres montrés ici sont inventés. Le fichier du rapport n’est pas partagé : cette page montre seulement des images et une vidéo.

*Sites, meters, prices and figures are made up. The report file is not shared.*

© 2026 Jefferson Mawapanga Saku. Tous droits réservés.
