# Rapport de Projet PPE : Tableau de Bord Décisionnel IT (Helpdesk)

**Arif Jibril**

## 1. Contexte et Objectifs

**Compétences validées :**
* Extraction et transformation de données (ETL via Power Query).
* Modélisation de données (Création de relations entre tables).
* Conception de visualisations interactives.


## 2. Extraction et Transformation (Power Query)
Les données brutes ont été importées et nettoyées via Power Query. J'ai check correctement chaque colonne (Texte, Nombre entier, Date) pour éviter les erreurs lors des calculs DAX. J'ai également créé deux tables distinctes pour respecter les bonnes pratiques de modélisation.

![image](https://hackmd.io/_uploads/rydhxCWTfl.png)
![image](https://hackmd.io/_uploads/BJvlbRbaMg.png)


## 3. Modélisation des Données
Pour optimiser les performances et la cohérence du rapport, j'ai mis en place une relation entre ma table de faits (`Table_Tickets`) et ma table de dimension (`Table_Departements`).

![image](https://hackmd.io/_uploads/Hk_L-0bTGl.png)


## 4. Tableau de Bord et Analyse
Le rapport final permet une analyse dynamique grâce aux segments (filtres cliquables). Il met en évidence les indicateurs clés de performance (KPI) du support IT.

**Indicateurs principaux développés :**
* Volume total de tickets traités.
* Répartition des incidents par statut (Ouvert / Résolu).
* Analyse de la charge par département.

![image](https://hackmd.io/_uploads/HJQ5URZTMe.png)
