# Des bâtiments en 3D

🇫🇷 Français · [🇬🇧 English](./README.en.md)

[← Tous les projets Power BI](../README.md) · [▶ Voir la vidéo complète avec la voix (2 min 57)](https://jeffersonkuku.github.io/#bat3d)

> **Un rapport Power BI de maintenance où l’on se promène en 3D, du site jusqu’à l’appareil.**  
> *A Power BI maintenance report you can walk through in 3D, from the site down to the equipment.*

<a href="https://jeffersonkuku.github.io/#bat3d"><img src="./images/apercu.gif" alt="La vue 3D en mouvement" width="100%"></a>

## En 30 secondes

**Le problème :** dans un tableau, on ne voit pas où se trouve un appareil, ni ce qui dépend de lui.

**La solution :** montrer les bâtiments en 3D, y placer les demandes, et relier chaque appareil à ceux qu’il fait marcher.

**Le résultat :** on trouve le bon endroit d’un coup d’œil, et on sait ce qui s’arrête avant même la panne.

```mermaid
flowchart LR
    A["Site"] --> B["Bâtiment"]
    B["Bâtiment"] --> C["Pièce"]
    C["Pièce"] --> D["Appareil"]
    D["Appareil"] --> E["Décision"]
```

## Les écrans, un par un

### 1. Tous les sites

<img src="./images/01-sites.webp" alt="Tous les sites" width="100%">

Chaque étiquette donne le nombre de demandes d’un site, et combien sont encore ouvertes. On sait tout de suite où regarder.

*Each label shows how many requests a site has, and how many are still open.*

### 2. Un site

<img src="./images/02-site.webp" alt="Un site" width="100%">

Chaque bâtiment a la couleur de sa situation : bleu, tout est terminé ; orange, c’est en cours ; rouge, il y a du retard.

*Blue is done, orange is open, red is late.*

### 3. Un bâtiment

<img src="./images/03-batiment.webp" alt="Un bâtiment" width="100%">

Les étages prennent la même couleur que leurs demandes. On voit lequel a besoin d’aide.

*Floors take the colour of their requests.*

### 4. Une pièce

<img src="./images/05-piece.webp" alt="Une pièce" width="100%">

On entre dans la pièce comme si on y était. Les points repèrent les appareils.

*Step into a room; dots mark the equipment.*

### 5. Un appareil

<img src="./images/06-appareil.webp" alt="Un appareil" width="100%">

Sa santé sur 100, son âge, ses demandes mois par mois et sa prochaine visite.

*Health score, age, requests and next visit.*

### 6. Ce qui le fait marcher

<img src="./images/07-liens.webp" alt="Ce qui le fait marcher" width="100%">

Le schéma remonte jusqu’à la source. Ici, une pompe fait marcher tous les appareils en vert.

*The diagram goes back to the source.*

### 7. Et s’il tombait en panne ?

<img src="./images/08-panne.webp" alt="Et s’il tombait en panne ?" width="100%">

On simule la panne : ce qui s’arrête avec lui, qui appeler, et en combien de temps c’est réparé.

*Simulate a breakdown: what stops, who to call, how long it takes.*

### 8. Est-ce que ça va ?

<img src="./images/09-etat.webp" alt="Est-ce que ça va ?" width="100%">

Une note sur 100 pour chaque site, et les raisons juste en dessous.

*A score out of 100, with the reasons below.*

### 9. L’ancien ou le nouveau ?

<img src="./images/10-ancien-nouveau.webp" alt="L’ancien ou le nouveau ?" width="100%">

On écrit les valeurs du nouvel appareil. Le rapport calcule la différence en argent, en électricité et en CO₂.

*Compare old and new equipment: money, energy and CO₂.*

## Comment c’est construit

```mermaid
flowchart LR
    X["Fichiers Excel"] --> Q["Power Query"] --> M["Modèle de données<br/>et calculs DAX"]
    M --> G["23 pages :<br/>graphiques et listes"]
    M --> T["Vue 3D"]
    G <--> T
```

La 3D est un visuel fait sur mesure. Un clic dans un graphique déplace la 3D, et un clic dans la 3D met à jour les graphiques.

## Projet privé

Les sites, les noms, les appareils et les chiffres montrés ici sont inventés. Le fichier du rapport n’est pas partagé : cette page montre seulement des images et une vidéo.

*Sites, names, equipment and figures are made up. The report file is not shared.*

© 2026 Jefferson Mawapanga Saku. Tous droits réservés.
