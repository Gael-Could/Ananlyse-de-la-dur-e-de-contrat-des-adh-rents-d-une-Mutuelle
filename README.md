# Ananlyse-de-la-dur-e-de-contrat-des-adh-rents-d-une-Mutuelle

Analyse de la Durée de Contrat des Adhérents d'une Mutuelle

Contexte et Objectifs du Projet

Dans ce projet, nous analysons la base de données Duree_Mutuelle.csv, qui regroupe des informations sur les adhérents d'une mutuelle.

Variable d'intérêt : La durée qui s'écoule entre la date de souscription et la rupture du contrat.

Problématique : La mutuelle a constaté que certains adhérents ont tendance à rompre leur contrat pour changer d'organisme.

Objectifs :

Déterminer les facteurs (raisons) qui poussent les adhérents à résilier leur contrat.

Prédire la durée de vie du contrat d'un adhérent en fonction de ses caractéristiques.

Description des Données

L'étude porte sur un échantillon de 953 individus (clients actuels et anciens clients). Pour chaque individu, nous disposons des variables suivantes :

Covariables (Caractéristiques de l'adhérent)

AGE : Âge de l'adhérent (en années).

PROP : Statut de propriété du logement (1 = Oui, 0 = Non).

PROF : Catégorie socio-professionnelle (codée en 8 modalités) :

1 : Agriculteur

2 : Artisan

3 : Cadre

4 : Profession intermédiaire

5 : Employé

6 : Ouvrier

7 : Retraité

8 : Autre

HOMME : Sexe de l'adhérent (1 = Homme, 0 = Femme).

Variables temporelles (Construction de la durée et de la censure)

DEBUT : Date de souscription à la mutuelle (en années).

FINOBS : Date de fin d'observation (en années) :

Si la date est inférieure à 2015.80 : correspond à la date exacte à laquelle l'adhérent a arrêté sa souscription (événement observé).

Si la date est égale à 2015.80 : correspond à la date d'extraction des données, signifiant que la personne est toujours adhérente (donnée censurée à droite).

Travail Demandé (Plan d'Analyse)

L'analyse doit être menée à l'aide des outils d'analyse de survie vus en cours afin de répondre aux objectifs de la mutuelle :

Analyse descriptive des données :

Réalisation de statistiques descriptives univariées et bivariées (incluant l'étude du taux de censure et de la distribution des covariables).

Analyses non-paramétriques :

Estimation de la fonction de survie globale et par groupes via l'estimateur de Kaplan-Meier.

Comparaison des courbes de survie à l'aide des tests du log-rank (et autres tests pertinents).

Modélisation (Régression) :

Implémentation d'un modèle de régression adapté aux données de survie (ex. : modèle à risques proportionnels de Cox ou modèle paramétrique) pour identifier et quantifier les facteurs associés à la rupture de contrat.

Étude rigoureuse de l'adéquation du modèle aux données (vérification des hypothèses, analyse des résidus, etc.).
