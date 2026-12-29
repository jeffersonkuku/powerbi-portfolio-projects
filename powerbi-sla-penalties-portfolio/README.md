# Délais et pénalités

🇫🇷 Français · [🇬🇧 English](./README.en.md)

[← Tous les projets Power BI](../README.md) · [▶ Voir la vidéo avec la voix](https://jeffersonkuku.github.io/#sla)

> **Dans quel ordre traiter les demandes pour payer le moins de pénalités ?**  
> *Which request comes first, so that penalties stay as low as possible?*

<a href="https://jeffersonkuku.github.io/#sla"><img src="./images/apercu.gif" alt="Délais et pénalités en mouvement" width="100%"></a>

## En 30 secondes

**Le problème :** 33 demandes attendent ce matin, pour 6 techniciens. Dans l’ordre d’arrivée, 13 finissent en retard et coûtent 2 400 €.

**La solution :** un planning qui se réorganise tout seul, puis trois vues pour comprendre d’où viennent les retards et combien coûte un délai plus court.

**Le résultat :** 245 € de pénalités au lieu de 2 400 € ce matin-là, et 8 540 € évités par an rien qu’en plaçant mieux les équipes.

```mermaid
flowchart LR
    A["Demandes ouvertes"] --> B["Ordre de passage"]
    B["Ordre de passage"] --> C["Équipes et causes"]
    C["Équipes et causes"] --> D["Prix du délai"]
```

## Les écrans, un par un

### 1. Ce matin : quelle demande traiter en premier ?

<img src="./images/1-matin.webp" alt="Ce matin" width="100%">

**Ce qu’on voit.** Chaque bloc est une demande, chaque ligne un technicien. En rouge, elle finira trop tard.

**Ce qu’on décide.** L’ordre d’arrivée, les plus pressées d’abord, ou l’ordre qui coûte le moins. On peut aussi ajouter un renfort et voir s’il est rentable.

*Each block is a request, each row a technician. Red means it will be late.*

### 2. Les équipes : le bon jour, le bon nombre de personnes ?

<img src="./images/2-charge.webp" alt="Les équipes" width="100%">

**Ce qu’on voit.** Les demandes par technicien, pour chaque demi-journée. Le lundi matin déborde, le vendredi est calme.

**Ce qu’on décide.** Déplacer des techniciens avec − et +, sans en ajouter.

*Move technicians to busy half-days without hiring anyone.*

### 3. Les causes : d’où viennent les pénalités ?

<img src="./images/3-causes.webp" alt="Les causes" width="100%">

**Ce qu’on voit.** Les rubans relient chaque cause au site qui paye. Plus le ruban est épais, plus ça coûte.

**Ce qu’on décide.** Cocher les actions qui rapportent plus qu’elles ne coûtent. Le ruban rétrécit tout de suite.

*Ribbons link each cause to the site that pays. Tick an action and its ribbon shrinks.*

### 4. Le contrat : faut-il accepter un délai plus court ?

<img src="./images/4-contrat.webp" alt="Le contrat" width="100%">

**Ce qu’on voit.** Combien de temps prennent vraiment les demandes, et le trait du contrat.

**Ce qu’on décide.** Tirer le trait : le rapport donne le prix à demander avant de signer.

*Drag the deadline and read what it would cost before signing.*

### 5. Mon plan : qu’est-ce qu’on a décidé ?

<img src="./images/5-mon-plan.webp" alt="Mon plan" width="100%">

**Ce qu’on voit.** Tous les choix, avec leur effet sur un an.

**Ce qu’on décide.** Copier le plan et l’envoyer.

*Every choice with its yearly effect.*

## Comment c’est calculé

- **Pénalité** : un montant fixe, plus un montant par jour de retard commencé, seulement si le retard vient de nous.
- **Moins de pénalités** : le rapport essaie des milliers d’ordres et garde le meilleur trouvé.
- **Effet des équipes** : on mesure le lien entre la charge et les retards sur 12 mois, puis on l’applique à la nouvelle répartition.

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
    Contrat["Contrat : délai et pénalité"]
    Creneaux["Demi-journées"]
    Sites["Sites"]
    Metiers["Métiers"]
    Actions["Actions possibles"]
    Demandes --> Contrat
    Demandes --> Creneaux
    Demandes --> Sites
    Demandes --> Metiers
```

- **Page 1** : un visuel fait sur mesure pour ce rapport, en JavaScript et SVG. On clique, on glisse, et tout se recalcule.
- **Page 2** : les mêmes chiffres avec les graphiques classiques de Power BI, pour vérifier.

## Ce qui a été contrôlé

9 requêtes lancées sur le vrai classeur, 5 liens vérifiés, 661 chiffres comparés à un calcul séparé : aucun écart. 266 clics testés.

Les images et la vidéo montrent le visuel ouvert dans un navigateur, avec les données du rapport.

## Projet privé

Toutes les données sont inventées. Le fichier du rapport n’est pas partagé : cette page montre des images, une vidéo et des explications.

*All data is made up. The report file is not shared.*

© 2026 Jefferson Mawapanga Saku. Tous droits réservés.
