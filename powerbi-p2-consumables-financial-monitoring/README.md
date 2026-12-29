# Achats et sous-traitance

🇫🇷 Français · [🇬🇧 English](./README.en.md)

[← Tous les projets Power BI](../README.md) · [▶ Voir la vidéo avec la voix](https://jeffersonkuku.github.io/#p2)

> **Payer, bloquer, appeler ou renégocier : chaque graphique mène à une décision.**  
> *Pay, hold, call or renegotiate: every chart leads to a decision.*

<a href="https://jeffersonkuku.github.io/#p2"><img src="./images/apercu.gif" alt="Achats et sous-traitance en mouvement" width="100%"></a>

## En 30 secondes

**Le problème :** 79 factures attendent, et certaines demandent plus que les travaux faits. En même temps, 372 000 € de travaux terminés ne sont toujours pas facturés.

**La solution :** comparer, pour chaque commande, ce qui est fait et ce qui est facturé. Puis dire qui appeler, et quel contrat revoir avant sa date limite.

**Le résultat :** 19 factures à bloquer, 7 appels pour récupérer 69 % des factures manquantes, et 33 000 € par an à gagner sur les contrats.

```mermaid
flowchart LR
    A["Commande"] --> B["Travaux faits"]
    B["Travaux faits"] --> C["Facture"]
    C["Facture"] --> D["Payer ou bloquer"]
```

## Les écrans, un par un

### 1. Payer : peut-on payer cette facture ?

<img src="./images/1-payer.webp" alt="Payer" width="100%">

**Ce qu’on voit.** Vers la droite, les travaux avancent. Vers le haut, on nous a déjà facturé. En rouge, on nous demande trop.

**Ce qu’on décide.** Régler l’écart accepté, puis payer ou bloquer. Le rapport donne la bonne somme à demander.

*Right means more work done, up means more invoiced. Red dots ask for too much.*

### 2. Fin d’année : qui appeler pour recevoir les factures ?

<img src="./images/2-annee.webp" alt="Fin d’année" width="100%">

**Ce qu’on voit.** Les sous-traitants, du plus gros montant au plus petit. La courbe additionne ce qu’on récupère.

**Ce qu’on décide.** Tirer le trait pour choisir le nombre d’appels. La liste se fait toute seule.

*Drag the line to choose how many calls to make; the call list builds itself.*

### 3. Contrats : quel contrat décider, et avant quand ?

<img src="./images/3-contrats.webp" alt="Contrats" width="100%">

**Ce qu’on voit.** Le losange est la date limite pour prévenir. À droite, le prix et la qualité de chaque contrat.

**Ce qu’on décide.** Reconduire, négocier ou remettre en concurrence, avec le gain de chaque option.

*The diamond is the notice deadline. Renew, negotiate or tender.*

### 4. Mon plan : qu’est-ce qu’on a décidé ?

<img src="./images/4-mon-plan.webp" alt="Mon plan" width="100%">

**Ce qu’on voit.** Les paiements, les appels et les contrats.

**Ce qu’on décide.** Copier le plan et l’envoyer.

*Payments, calls and contracts in one list.*

## Comment c’est calculé

- **À bloquer** : la part facturée dépasse la part des travaux faits, de plus que l’écart accepté (5 points au départ).
- **Fait, pas facturé** : commandé × avancement, moins les factures reçues, commande par commande.
- **Date limite d’un contrat** : la fin du contrat moins le préavis.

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
    Factures["Factures"]
    Avancement["Avancement des travaux"]
    SousTraitants["Sous-traitants"]
    Contrats["Contrats"]
    Sites["Sites"]
    Factures --> Commandes
    Avancement --> Commandes
    Commandes --> SousTraitants
    Commandes --> Sites
    Contrats --> SousTraitants
```

- **Page 1** : un visuel fait sur mesure pour ce rapport, en JavaScript et SVG. On clique, on glisse, et tout se recalcule.
- **Page 2** : les mêmes chiffres avec les graphiques classiques de Power BI, pour vérifier.

## Ce qui a été contrôlé

9 requêtes lancées sur le vrai classeur, 6 liens vérifiés, 430 chiffres comparés à un calcul séparé : aucun écart. 334 clics testés.

Les images et la vidéo montrent le visuel ouvert dans un navigateur, avec les données du rapport.

## Projet privé

Toutes les données sont inventées. Le fichier du rapport n’est pas partagé : cette page montre des images, une vidéo et des explications.

*All data is made up. The report file is not shared.*

© 2026 Jefferson Mawapanga Saku. Tous droits réservés.
