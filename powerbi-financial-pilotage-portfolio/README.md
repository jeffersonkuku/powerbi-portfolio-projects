# Pilotage financier

🇫🇷 Français · [🇬🇧 English](./README.en.md)

[← Tous les projets Power BI](../README.md) · [▶ Voir la vidéo avec la voix](https://jeffersonkuku.github.io/#fin)

> **Trouver la vraie raison d’un écart, puis garder assez d’argent en banque.**  
> *Find the real reason behind a gap, then keep enough cash in the bank.*

<a href="https://jeffersonkuku.github.io/#fin"><img src="./images/apercu.gif" alt="Pilotage financier en mouvement" width="100%"></a>

## En 30 secondes

**Le problème :** on a dépensé 150 000 € de trop, et dans cinq semaines le compte passe dans le rouge. Il faut trouver pourquoi, et quoi décaler.

**La solution :** des cases à ouvrir une par une jusqu’à la raison, et un calendrier où l’on glisse les paiements d’une semaine à l’autre.

**Le résultat :** on passe de −45 400 € à +60 800 € au plus bas, sans nouvel emprunt, en déplaçant sept dates.

```mermaid
flowchart LR
    A["Total"] --> B["Site"]
    B["Site"] --> C["Poste"]
    C["Poste"] --> D["Raison"]
    D["Raison"] --> E["Décision"]
```

## Les écrans, un par un

### 1. L’écart : d’où vient l’argent en trop ?

<img src="./images/1-ecart.webp" alt="L’écart" width="100%">

**Ce qu’on voit.** On ouvre une case, puis la suivante. Le ruban est aussi épais que l’écart.

**Ce qu’on décide.** Accepter, freiner jusqu’à décembre, ou prendre l’argent sur un poste qui en a trop.

*Open the boxes one by one, down to the real reason.*

### 2. La banque : aura-t-on assez d’argent chaque semaine ?

<img src="./images/2-banque.webp" alt="La banque" width="100%">

**Ce qu’on voit.** Les barres montrent l’argent en banque sur 13 semaines. Le trait rouge est le minimum à garder.

**Ce qu’on décide.** Glisser un paiement plus tard, ou demander à un client de payer plus tôt. Le rapport peut aussi chercher les bonnes dates.

*Drag payments between weeks and watch the balance move.*

### 3. Ce qui bloque : quelles commandes attendent trop ?

<img src="./images/3-bloque.webp" alt="Ce qui bloque" width="100%">

**Ce qu’on voit.** Chaque rond est une commande. Plus il est haut, plus elle attend.

**Ce qu’on décide.** Tirer l’attente normale, puis relancer la bonne personne.

*Each dot is an order. The higher it is, the longer it has been waiting.*

### 4. Mon plan : qu’est-ce qu’on a décidé ?

<img src="./images/4-mon-plan.webp" alt="Mon plan" width="100%">

**Ce qu’on voit.** Le budget, les paiements et les relances.

**Ce qu’on décide.** Copier le plan et l’envoyer.

*Budget, payments and reminders in one list.*

## Comment c’est calculé

- **Écart prévu en fin d’année** : déjà dépensé, plus le budget des mois restants corrigé du rythme des dépenses habituelles. Une dépense faite une seule fois n’est pas répétée.
- **Argent en banque** : solde de départ, plus les entrées, moins les sorties, semaine par semaine.
- **Trouver les bonnes dates** : le rapport essaie les déplacements possibles, préfère nos paiements à ceux des clients, et enlève ceux qui ne servent à rien.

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
    Depenses["Dépenses"]
    Budget["Budget par mois"]
    Tresorerie["Entrées et sorties d’argent"]
    Commandes["Commandes en cours"]
    Etapes["Étapes et attente normale"]
    Sites["Sites"]
    Comptes["Postes de dépense"]
    Depenses --> Sites
    Depenses --> Comptes
    Budget --> Sites
    Budget --> Comptes
    Commandes --> Etapes
    Commandes --> Sites
```

- **Page 1** : un visuel fait sur mesure pour ce rapport, en JavaScript et SVG. On clique, on glisse, et tout se recalcule.
- **Page 2** : les mêmes chiffres avec les graphiques classiques de Power BI, pour vérifier.

## Ce qui a été contrôlé

10 requêtes lancées sur le vrai classeur, 8 liens vérifiés, 254 chiffres comparés à un calcul séparé : aucun écart. 231 clics testés.

Les images et la vidéo montrent le visuel ouvert dans un navigateur, avec les données du rapport.

## Projet privé

Toutes les données sont inventées. Le fichier du rapport n’est pas partagé : cette page montre des images, une vidéo et des explications.

*All data is made up. The report file is not shared.*

© 2026 Jefferson Mawapanga Saku. Tous droits réservés.
