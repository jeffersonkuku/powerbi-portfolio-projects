# Tour de contrôle des achats

🇫🇷 Français · [🇬🇧 English](./README.en.md)

[← Tous les projets Power BI](../README.md) · [▶ Voir la vidéo avec la voix](https://jeffersonkuku.github.io/#tour)

> **On coche ses choix, et on voit tout de suite si l’année finit sous le budget.**  
> *Tick your choices and see right away whether the year ends under budget.*

<a href="https://jeffersonkuku.github.io/#tour"><img src="./images/apercu.gif" alt="Tour de contrôle des achats en mouvement" width="100%"></a>

## En 30 secondes

**Le problème :** à ce rythme, l’entreprise dépasse son budget de 167 000 €. Un graphique classique le montre, mais ne dit pas quoi faire.

**La solution :** cinq vues, une question par vue, et des choix à cocher ou à glisser. Une petite ville en 3D suit chaque commande, de l’usine jusqu’au site.

**Le résultat :** un plan prêt à envoyer, avec le gain de chaque choix.

```mermaid
flowchart LR
    A["Commandes et budget"] --> B["Où finit-on l’année ?"]
    B["Où finit-on l’année ?"] --> C["Choix à cocher"]
    C["Choix à cocher"] --> D["Plan prêt à envoyer"]
```

## Les écrans, un par un

### 1. Décider : où finit-on l’année ?

<img src="./images/1-decider.webp" alt="Décider" width="100%">

**Ce qu’on voit.** La ligne rouge est ce qui va se passer si on ne fait rien. La ligne verte est ce qui se passe avec les choix cochés.

**Ce qu’on décide.** Mieux acheter, reporter ce qui peut attendre, réclamer le trop facturé, regrouper les petites commandes.

*The red line is what happens if nothing changes; the green line is the result of your choices.*

### 2. Budget : quel site va dépasser ?

<img src="./images/2-budget.webp" alt="Budget" width="100%">

**Ce qu’on voit.** Pour chaque site : ce qui est commandé, ce qui est prévu, et le budget (le trait blanc).

**Ce qu’on décide.** Tirer le trait blanc pour déplacer de l’argent d’un site à l’autre, ou laisser le rapport équilibrer.

*Drag the white line to move money from one site to another.*

### 3. Achats : chez qui acheter ?

<img src="./images/3-achats.webp" alt="Achats" width="100%">

**Ce qu’on voit.** Les fournisseurs de chaque famille, du moins cher au plus cher, avec leur fiabilité en couleur.

**Ce qu’on décide.** Choisir un fournisseur, et passer les petites commandes une fois par semaine au lieu de tous les jours.

*Pick a supplier per category and group the small orders.*

### 4. Fournisseurs : qui choisir ? Et si un fournisseur s’arrête ?

<img src="./images/4-fournisseurs.webp" alt="Fournisseurs" width="100%">

**Ce qu’on voit.** Trois curseurs : prix, délai, fiabilité. Le classement change selon ce qui compte le plus.

**Ce qu’on décide.** Choisir un fournisseur, et savoir déjà par qui le remplacer.

*Three sliders change the ranking: price, lead time, reliability.*

### 5. Retards : que faire de chaque retard ?

<img src="./images/5-retards.webp" alt="Retards" width="100%">

**Ce qu’on voit.** Chaque rond est une commande. À gauche du trait « Aujourd’hui », elle est en retard.

**Ce qu’on décide.** Attendre, relancer ou changer de fournisseur : les trois options sont comparées en jours et en euros.

*Wait, chase or switch supplier: the three options are compared.*

### 6. Mon plan : qu’est-ce qu’on a décidé ?

<img src="./images/6-mon-plan.webp" alt="Mon plan" width="100%">

**Ce qu’on voit.** Tous les choix, avec leur gain.

**Ce qu’on décide.** Copier le plan et l’envoyer.

*Every choice with its gain, ready to copy.*

## Comment c’est calculé

- **Fin d’année prévue** : ce qui est déjà commandé, plus les mois qui restent au rythme habituel.
- **Meilleur fournisseur** : une note sur 100, faite avec le prix, le délai et la fiabilité, selon le poids donné à chacun.
- **Trop facturé** : la facture est plus chère que la commande.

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
    Livraisons["Livraisons"]
    Factures["Factures"]
    Budget["Budget par mois"]
    Fournisseurs["Fournisseurs et offres"]
    Sites["Sites"]
    Livraisons --> Commandes
    Factures --> Commandes
    Commandes --> Fournisseurs
    Commandes --> Sites
    Budget --> Sites
```

- **Page 1** : un visuel fait sur mesure pour ce rapport, en JavaScript et SVG, avec une scène 3D. On clique, on glisse, et tout se recalcule.
- **Page 2** : les mêmes chiffres avec les graphiques classiques de Power BI, pour vérifier.

## Ce qui a été contrôlé

14 requêtes lancées sur le vrai classeur, 14 liens vérifiés, 1 701 chiffres comparés à un calcul séparé : aucun écart.

Les images et la vidéo montrent le visuel ouvert dans un navigateur, avec les données du rapport.

## Projet privé

Toutes les données sont inventées. Le fichier du rapport n’est pas partagé : cette page montre des images, une vidéo et des explications.

*All data is made up. The report file is not shared.*

© 2026 Jefferson Mawapanga Saku. Tous droits réservés.
