# Budget des consommables

🇫🇷 Français · [🇬🇧 English](./README.en.md)

[← Tous les projets Power BI](../README.md) · [▶ Voir la vidéo avec la voix](https://jeffersonkuku.github.io/#bud)

> **Le budget est un réservoir : on voit le jour où il sera vide.**  
> *The budget is a tank: see the day it runs dry.*

<a href="https://jeffersonkuku.github.io/#bud"><img src="./images/apercu.gif" alt="Budget des consommables en mouvement" width="100%"></a>

## En 30 secondes

**Le problème :** au rythme actuel, le budget des ampoules, gants et peintures est vide le 16 novembre. Et pendant ce temps, 13 379 € dorment dans le magasin.

**La solution :** des robinets à ouvrir ou fermer, un magasin où l’on voit ce qui dort et ce qui va manquer, et un calendrier qui montre les commandes bizarres.

**Le résultat :** le budget tient jusqu’en décembre, et les quatre articles qui allaient manquer sont commandés à temps.

```mermaid
flowchart LR
    A["Budget restant"] --> B["Rythme d’achat"]
    B["Rythme d’achat"] --> C["Stock utile"]
    C["Stock utile"] --> D["Budget tenu"]
```

## Les écrans, un par un

### 1. Le réservoir : quand le budget sera-t-il vide ?

<img src="./images/1-reservoir.webp" alt="Le réservoir" width="100%">

**Ce qu’on voit.** Le niveau du réservoir, la pente des dépenses, et la goutte qui montre le jour où il n’y a plus rien.

**Ce qu’on décide.** Tirer la goutte vers décembre, ou fermer les robinets un par un. Le trait noir montre ce qu’on utilise vraiment.

*Drag the drop to December, or close the taps one by one.*

### 2. Le magasin : qu’est-ce qui dort, qu’est-ce qui va manquer ?

<img src="./images/2-stock.webp" alt="Le magasin" width="100%">

**Ce qu’on voit.** Les semaines de stock de chaque article. Orange : trop. Rouge : il n’y en aura plus avant la livraison.

**Ce qu’on décide.** Régler le stock voulu, arrêter d’acheter ce qui dort, commander ce qui manque.

*Weeks of stock per item: orange is too much, red will run out.*

### 3. L’année : quelles commandes sont bizarres ?

<img src="./images/3-annee.webp" alt="L’année" width="100%">

**Ce qu’on voit.** Un carré par jour, plus foncé quand on dépense plus. Cadre orange : une commande inhabituelle.

**Ce qu’on décide.** Dire « Normal » ou « Demander ».

*One square per day. Orange frames flag unusual orders.*

### 4. Mon plan : qu’est-ce qu’on a décidé ?

<img src="./images/4-mon-plan.webp" alt="Mon plan" width="100%">

**Ce qu’on voit.** Les réductions, les commandes et les questions à poser.

**Ce qu’on décide.** Copier le plan et l’envoyer.

*Cuts, orders and questions in one list.*

## Comment c’est calculé

- **Jour où le budget est vide** : ce qui reste, divisé par le rythme des 12 dernières semaines, sans les commandes inhabituelles.
- **Semaines de stock** : quantité en magasin ÷ quantité utilisée par semaine.
- **Commande inhabituelle** : trois fois plus grosse que d’habitude, passée deux fois en 3 jours, ou un week-end.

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
    Commandes["Commandes"]
    Utilisations["Utilisations par semaine"]
    Articles["Articles et stock"]
    Categories["Familles"]
    Budget["Budget de l’année"]
    Sites["Sites"]
    Commandes --> Articles
    Utilisations --> Articles
    Articles --> Categories
    Budget --> Categories
    Commandes --> Sites
    Budget --> Sites
```

- **Page 1** : un visuel fait sur mesure pour ce rapport, en JavaScript et SVG. On clique, on glisse, et tout se recalcule.
- **Page 2** : les mêmes chiffres avec les graphiques classiques de Power BI, pour vérifier.

## Ce qui a été contrôlé

9 requêtes lancées sur le vrai classeur, 8 liens vérifiés, 571 chiffres comparés à un calcul séparé : aucun écart. 229 clics testés.

Les images et la vidéo montrent le visuel ouvert dans un navigateur, avec les données du rapport.

## Projet privé

Toutes les données sont inventées. Le fichier du rapport n’est pas partagé : cette page montre des images, une vidéo et des explications.

*All data is made up. The report file is not shared.*

© 2026 Jefferson Mawapanga Saku. Tous droits réservés.
