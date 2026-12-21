# Olist : analyse des ventes et de la satisfaction client

## Contexte
Olist est une plateforme brésilienne qui met en relation de petits commerçants et de grandes places de marché. Ce projet analyse environ 100 000 commandes passées entre 2016 et 2018.

## Objectif
Répondre à la question suivante : **comment se porte l'activité d'Olist, et qu'est-ce qui influence la satisfaction des clients ?**

Questions auxquelles le dashboard doit répondre :
1. Comment évoluent le chiffre d'affaires et le nombre de commandes dans le temps ?
2. Quelles catégories de produits et quels États rapportent le plus ?
3. Les retards de livraison font-ils baisser les notes clients ?
4. Combien de clients rachètent ?
5. Les ventes sont-elles concentrées sur quelques vendeurs ?

## Données
- Source : Kaggle, « Brazilian E-Commerce Public Dataset by Olist »
- 9 fichiers CSV (commandes, lignes de commande, paiements, avis, clients, produits, vendeurs, géolocalisation, traduction des catégories)
- Les données brutes ne sont pas incluses dans ce dépôt : il faut les télécharger depuis Kaggle et les placer dans `data/raw/`.

## Outils
- Python (pandas) pour le nettoyage
- Power BI pour la modélisation et le dashboard

## Structure du projet
- `data/raw/` : fichiers d'origine, jamais modifiés
- `data/clean/` : fichiers nettoyés
- `01_cleaning.ipynb` : notebook de nettoyage, avec les choix documentés
- `dashboard/` : rapport Power BI (à venir)

## Avancement
- [x] Mise en place de l'environnement
- [ ] Nettoyage des 9 tables
- [ ] Modèle de données dans Power BI
- [ ] Dashboard
- [ ] Conclusions et captures d'écran

## Principaux résultats
À compléter à la fin du projet.

## Reproduire le projet
À compléter à la fin du projet.