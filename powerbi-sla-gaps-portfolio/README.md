# Délais et écarts

🇫🇷 Français · [🇬🇧 English](./README.en.md)

[← Tous les projets Power BI](../README.md) · [▶ Voir la vidéo avec la voix](https://jeffersonkuku.github.io/#ecart)

> **Est-on dans les temps, et où sont les écarts ?**  
> *Are we on time, and where are the gaps?*

<a href="https://jeffersonkuku.github.io/#ecart"><img src="./images/apercu.gif" alt="Délais et écarts en mouvement" width="100%"></a>

## En 30 secondes

**Le problème :** la moyenne semble bonne : une demande normale prend 4,5 jours, pour une limite de 10. Pourtant, 146 demandes dépassent cette limite.

**La solution :** montrer l’écart avec la limite, puis le chercher par métier, par site, par équipe et par mois. Les demandes en cours sont toujours séparées des demandes terminées.

**Le résultat :** on sait où agir : un seul couple, Campus Nova avec l’équipe Lumina, est à 15 points sous l’objectif. Et on voit les dossiers qui vont dépasser la limite avant que ça arrive.

```mermaid
flowchart LR
    A["Demande"] --> B["Arriver"]
    B["Arriver"] --> C["Remettre en service"]
    C["Remettre en service"] --> D["Écart avec la limite"]
    D["Écart avec la limite"] --> E["Action"]
```

## Les écrans, un par un

### 1. Le résultat : l’objectif est-il tenu ?

<img src="./images/1-resultat.webp" alt="Le résultat" width="100%">

**Ce qu’on voit.** Deux temps sont mesurés : arriver sur place, et remettre en service. En vert l’année d’avant, en bleu cette année, avec le trait de l’objectif.

**Ce qu’on décide.** Choisir un métier : tout le rapport se recalcule.

*Two clocks: arriving on site and restoring service, compared with last year and the target.*

### 2. Les durées : de combien dépasse-t-on ?

<img src="./images/2-durees.webp" alt="Les durées" width="100%">

**Ce qu’on voit.** À gauche de la ligne, les demandes en avance. À droite, celles en retard. La médiane, la moyenne et « 19 sur 20 » sont affichées ensemble.

**Ce qu’on décide.** Zoomer sur les retards, ou cliquer sur une raison pour voir ses demandes.

*Early on the left, late on the right. Median, mean and 95th percentile shown together.*

### 3. Sites et équipes : où sont les plus gros écarts ?

<img src="./images/3-sites.webp" alt="Sites et équipes" width="100%">

**Ce qu’on voit.** Une case par site et par équipe. Plus elle est rouge, plus on est loin de l’objectif.

**Ce qu’on décide.** Ouvrir une case pour voir son histoire mois par mois, et l’ajouter au plan.

*One cell per site and team; the redder, the further from the target.*

### 4. Dans le temps : est-ce passager, ou est-ce que ça dure ?

<img src="./images/4-temps.webp" alt="Dans le temps" width="100%">

**Ce qu’on voit.** La part des demandes finies avant la limite, chaque mois. En dessous, la médiane et la moyenne.

**Ce qu’on décide.** Cliquer sur un mois : le rapport montre quel site a changé.

*Click a month to see which site moved.*

### 5. En cours : quels dossiers vont dépasser la limite ?

<img src="./images/5-en-cours.webp" alt="En cours" width="100%">

**Ce qu’on voit.** Chaque point est un dossier ouvert. Après la ligne, il est hors délai.

**Ce qu’on décide.** Avancer le temps avec le curseur, puis relancer les bons dossiers.

*Each dot is an open case. Move time forward and see which ones will be late.*

### 6. Le préventif : les visites d’entretien sont-elles faites ?

<img src="./images/6-preventif.webp" alt="Le préventif" width="100%">

**Ce qu’on voit.** Un carré par visite : faite à temps, faite en retard, oubliée ou à venir.

**Ce qu’on décide.** Programmer les visites oubliées.

*One square per preventive visit: on time, late, missed or upcoming.*

### 7. Mon plan : qu’est-ce qu’on a décidé ?

<img src="./images/7-mon-plan.webp" alt="Mon plan" width="100%">

**Ce qu’on voit.** Les dossiers à relancer, les points à faire et les visites à programmer.

**Ce qu’on décide.** Copier le plan et l’envoyer.

*Cases to chase, reviews to hold and visits to schedule.*

## Comment c’est calculé

- **À temps** : le temps réel est plus petit ou égal à la limite de la demande.
- **19 sur 20** : le temps qu’il faut pour finir 19 demandes sur 20. Une bonne moyenne peut cacher quelques demandes très longues.
- **Retards en trop** : les retards au-dessus du nombre permis par l’objectif.
- **À vérifier avec le client** : une pièce, un devis ou un accès fermé ne veut pas dire que le retard vient de nous.

Dans le rapport, un bouton **?** explique chaque calcul avec des mots simples.

## Comment c’est construit

```mermaid
flowchart LR
    X["Classeur Excel"] --> Q["Power Query<br/>nettoyage"] --> M["Modèle de données<br/>et calculs DAX"]
    M --> V["Page 1<br/>visuel interactif"]
    M --> C["Page 2<br/>Vérifier les chiffres"]
```

Les tables et leurs liens :

```mermaid
flowchart LR
    Demandes["Demandes"]
    Limites["Limites de temps"]
    Sites["Sites"]
    Equipes["Équipes"]
    Metiers["Métiers"]
    Raisons["Raisons des retards"]
    Visites["Visites d’entretien"]
    Demandes --> Limites
    Demandes --> Sites
    Demandes --> Equipes
    Demandes --> Metiers
    Visites --> Sites
    Visites --> Metiers
```

- **Page 1** : un visuel fait sur mesure pour ce rapport, en JavaScript et SVG. On clique, on glisse, et tout se recalcule.
- **Page 2** : les mêmes chiffres avec les graphiques classiques de Power BI, pour vérifier.

## Ce qui a été contrôlé

10 requêtes lancées sur le vrai classeur, 8 liens vérifiés, 6 361 chiffres comparés à un calcul séparé : aucun écart. 624 clics testés.

Les images et la vidéo montrent le visuel ouvert dans un navigateur, avec les données du rapport.

## Projet privé

Toutes les données sont inventées. Le fichier du rapport n’est pas partagé : cette page montre des images, une vidéo et des explications.

*All data is made up. The report file is not shared.*

© 2026 Jefferson Mawapanga Saku. Tous droits réservés.
