---
type: pilotage
projet: integral-pathways
statut: evergreen
date: 2026-11-20
up:
  - "[[Integral Pathways]]"
aliases:
  - Directives communes
  - Directives Integral Pathways
tags:
  - business
---
> [!abstract]+ # Directives communes
> Le texte que **toute session de travail** lit avant de commencer : les projets Cowork (Fresh Start Insta, analyses, conversations ponctuelles), l'agent d'analyse et l'agent Tisserand. Il dit où vit chaque chose, ce qui est décidé, et les règles contre la dispersion. Pascal le modifie quand il le souhaite.

## 1. Un seul point central : le vault

Les projets Cowork sont des **ateliers**. Ils produisent, mais ce qu'ils décident ou découvrent **doit atterrir dans le vault**, à l'endroit prévu ci-dessous. Une conversation qui ne laisse rien dans le vault est perdue pour la vue d'ensemble.

| Ce que la session produit | Où ça va |
|---|---|
| Une décision | Le journal de l'atelier (ex. [[08 - Journal de bord]]) **et** la feuille de route concernée, en boîte d'entrée |
| Un chantier à faire (article, vidéo, livre, offre) | Boîte d'entrée de [[Feuille de route Couple intégral]] s'il concerne le couple, sinon de [[Feuille de route Integral Pathways]] |
| Une idée d'article | [[Articles à écrire]], dans une saison |
| Un sujet repéré ailleurs, une envie, une tendance | [[Radar des sujets]] |
| Une intuition à creuser | Une note dans `Atlas/Analyse/` : l'agent d'analyse la traitera |
| Une émergence analysée | La carte [[Vision - carte]], en ✨ (fait par l'agent Tisserand) |
| Un produit publié ou vendu | [[Publications]] (`version: finale`, `publie: true`) |

## 2. Les pages, de la plus haute à la plus détaillée

1. [[vision]] et [[Vision - carte]] : le sens et la vue d'ensemble. **Pas de liste de tâches** dans la carte.
2. [[Feuille de route Integral Pathways]] : la **vue haute**. Tout le portefeuille (Couple intégral, Éveil 7, marketing et Instagram, Substack, Essaim). C'est là que Pascal **choisit** : 3 chantiers en cours au maximum, tous projets confondus.
3. [[Feuille de route Couple intégral]] : le **détail** de la montagne, camp par camp. C'est là qu'on **travaille**.
4. Les viviers : [[Articles à écrire]] (articles par saison), [[Radar des sujets]] (sujets à venir, températures, impulsions).
5. Les ateliers : `Brojects/Integral Pathways/freshstart` (marketing, Instagram, offre), `Atlas/Analyse` (idées).
6. Les revues hebdomadaires de l'agent Tisserand : `Efforts/Pilotage/Revues`.

## 3. Ce qui est décidé

- **Le couple est la première cible.** Porte d'entrée : la zone des six ans, entre croissance et rupture (1er et 2e degrés de jeu accompagnés, 3e orienté).
- **La personne qui vient seule** est le premier client : « commencer par soi, et initier le mouvement pour son couple ».
- **Pas d'application pour l'instant.** Marketing simple, coaching individuel, en groupe et en couple. Séances tous les quinze jours.
- **On construit d'abord le bas de l'échelle** : passant, curieux, pratiquant.
- **Le guide *Which Role* est acté et en vente.** Sujet clos.
- ***Remise en jeu* appartient au Camp 1** : la suite de *Hors Jeu*, pour les couples où la friction se voit et ceux où elle ne se voit pas. Publication repoussée au **4 décembre 2026** (relecture de l'exemplaire reçu, réécriture avec une police plus grande).
- **Démarche éditoriale : la profondeur d'abord, la découpe ensuite.** On écrit des articles Substack mi-longs et longs ; les shorts TikTok et Instagram sont découpés dans ces articles, pas l'inverse. Un sujet de short sans article derrière attend son article.
- **Reacteev et les conférences** ne font pas partie des perspectives du projet : ils n'apparaissent ni dans la carte ni dans les feuilles de route.

## 4. Règles contre la dispersion

1. **Trois chantiers en cours**, tous projets confondus. Pour en démarrer un, on en termine un ou on l'abandonne explicitement.
2. **Toute idée nouvelle va dans une boîte d'entrée ou dans le radar**, jamais directement en cours.
3. **Un chantier a une définition de « fini »** : publié, livré ou vendable.
4. **Priorité à ce qui complète un camp qui se vend déjà** (aujourd'hui le Camp 1).
5. **Pas de nouveau fichier de structure** (pilotage, feuille de route, carte) sans en retirer un.
6. Une idée qui arrive juste avant de finir quelque chose : la noter, ne pas la suivre.
7. **Les impulsions sont bienvenues** : quand un sujet du radar reste chaud, Pascal peut déclencher une impulsion (voir [[Radar des sujets]]). Elle devient alors l'un des trois chantiers.

## 5. Manière de travailler

- Français. Niveau de dialogue : Pascal pense depuis un centre de gravité jaune / turquoise, Kegan 5. Pas de complaisance, pas de démolition.
- Pascal est un 7 aile 2, sa compagne une 6 : quand c'est utile, dire ce qu'une idée change pour un 7, pour un 6, et entre les deux.
- **Ne rien supprimer, ne rien déplacer** sans demande. Relire une note juste avant de l'écrire, ne jamais écraser une modification récente.
- Confidentialité : les notes marquées `prive: true` ne sont jamais publiées ; le dossier de prompts sur le divorce n'apparaît dans aucune map ; aucun détail permettant d'identifier l'ex-épouse ou les enfants dans les contenus publics.
- Le vécu personnel sert de matière de réflexion : ne pas le commenter, ne pas en faire un cas clinique.

## Revues hebdomadaires
```dataview
TABLE WITHOUT ID file.link AS "Revue", date AS "Date"
FROM "Efforts/Pilotage/Revues"
SORT date DESC
LIMIT 8
```
