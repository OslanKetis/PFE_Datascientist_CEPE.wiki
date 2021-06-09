# PFE_Datascientist_CEPE wiki - Eclairage sur le projet

Ce wiki a pour vocation le partage des informations sur lesquels notre groupe a travaillé durant les sessions de notre formation **Data Scientist**.

***

# Données Source
* Source 1: [data.gouv](https://www.data.gouv.fr/fr/datasets/bases-de-donnees-annuelles-des-accidents-corporels-de-la-circulation-routiere-annees-de-2005-a-2019/)

* Source 2 : Observation météorologique historiques France métropole(SYNOP) 2019
https://public.opendatasoft.com/explore/dataset/donnees-synop-essentielles-omm/table/?refine.date=2019

Les bases de données, extraites du fichier BAAC (Bulletin d'Analyse des Accidents de la Circulation), répertorient l'intégralité des accidents corporels de
la circulation routière. Ce bulletin est une fiche statistique que remplit les Forces de l'Ordre à la suite d'un accident corporel où ils ont eu à se déplacer. En savoir plus : [baac](https://www.securite-routiere-az.fr/b/baac/)

L'observatoire national interministeriel de la sécurité routière (ONISR) est l'entité en charge en France de la collecte des données relatives à l'insécurité routière. En savoir plus : [onisr](https://www.securite-routiere-az.fr/o/onisr/)

Un accident corporel (mortel et non mortel) de la circulation routière relevé par les forces de l’ordre :
* implique au moins une victime,
* survient sur une voie publique ou privée, ouverte à la circulation publique,
* implique au moins un véhicule.

Un accident corporel implique un certain nombre d’usagers. Parmi ceux-ci, on distingue :
* les personnes indemnes : impliquées non décédées et dont l’état ne nécessite aucun soin
médical du fait de l’accident,
* les victimes : impliquées non indemnes.
   * les personnes tuées : personnes qui décèdent du fait de l’accident, sur le coup ou dans les
trente jours qui suivent l’accident,
   * les personnes blessées : victimes non tuées.
      + les blessés dits « hospitalisés » : victimes hospitalisées plus de 24 heures,
      + les blessés légers : victimes ayant fait l'objet de soins médicaux mais n'ayant pas été
admises comme patients à l'hôpital plus de 24 heures.

***

# Spécifications

La base est réparties en 4 tables:
* CARACTERISTIQUES qui décrit les circonstances générales de l’accident
* LIEUX qui décrit le lieu principal de l’accident même si celui-ci s’est déroulé à une intersection
* VEHICULES qui décrit les véhicules impliqués
* USAGERS qui décrit les usagers impliqués
* Les donnée meteo ont été reliées à la table CARACTERISTIQUES (nom du fichier CARACTERISTIQUES_meteo). Le SIG attribue un metero station à chaque commune dont la distance est mimimum (fond de carte communes en provenence d'IGN)

La géolocalisation de l'accident peut être faite de plusieurs manières:
* adresse partielle non normalisée (champ adr)
* coordonnées gps (projection WGS84)
* numéro de la route, PR de rattachement et distance curviligne à ce PR

# Choix de limitations

Nous limiterons notre recherche sur les années 2017-2018-2019 dans un premier temps.
Géolocalisation: nous ne prendrons que les accident qui ont une coordonnée GPS


# Data management
_(Data_management.rmd, data 2019 only)_

## Jointures

* CARACTERISTIQUES --> LIEUX : Num_Acc (1,1)
* CARACTERISTIQUES --> VÉHICULES : Num_Acc (1,*)
   * id_vehicule (num) : Identifiant unique du véhicule repris pour chacun des usagers occupant ce véhicule (y compris les piétons qui sont rattachés aux véhicules qui les ont heurtés)
   * Num_Veh (alpha): Identifiant du véhicule repris pour chacun des usagers occupant ce véhicule (y compris les piétons qui sont rattachés aux véhicules qui les ont heurtés)
* CARACTERISTIQUES --> USAGERS : Num_Acc (1,*)
   * id_vehicule (num)
   * Num_Veh (alpha)

*** 

## Choix de variables 
Au total, 44 variables : 36 qualitatives, 8 quantitatives (age et 7 variables météo : Température, Vitesse vent, Rafales, Humidité, rosée, Precipitations_24H, Variation pression) 

Création de variables : 
-Age, 
-secu_or_not, 
-secu_level, 
-grave_or_not

Suppression de variables car création des autres variables : 
-Num_Acc, 
-id_vehicule, 
-num_veh, 
-com, 
-hrmn, 
-an, 
-an_nais, 
-grav, 
-secu1, 
-secu2, 
-secu3

Suppression de variables car peu remplies : 
-adr
-voie, -v1, -v2, -pr, -pr1, -lartpc, -larrout
-occutc, -senc


recodage de variables : 
lum
atm
catr
surf
manv
place
trajet
actp


# Statistique Descriptive
_(stat_desc.rmd, data 2019 only)_
-Nombre d'accidents par mois
-Nombre d'accidents par jour pour chaque mois
-Nombre d'accidents par heure
-Nombre de morts/blesses par mois
Analyse de corrélation
- user : locp, etap, actp sont corrélées, choisir une seule parmi les 3
- caractéristiques : circ et nbv sont corrélées, choisir une seule parmi les circ
- vehicules: obs et obsm correlées

# Modélisation 
_(Tidymodel.rmd, data 2019 only)_
## problématique 1 : 
### prédire le niveau de gravité : 1 = gravement blessé ou tué, 2 = rien ou blessé legerement

Input table : gravity_tidymodel (Recette de base)
Models : 
1. Logistic Regression Models
2. Random Forest Models
3. Boosted Trees
4. linear support vector machines
5. polynomial support vector machines
6. K-Nearest Neighbor Models
7. MARS
8. Decision_tree
9. Single Layer Neural Network
10. **cela serait bien de faire un ridge ou lasso**

work_flow_set exemple: 
2 recettes: base + tune (degree de spline)
7 modèles : log, rf, bt, SVM_radial, SVM_poly, KNN,neural_network 
3 metrics : roc_auc, pr_anc, accuracy
chi_models <- 
   workflow_set(
      preproc = list( basic = ames_rec, 
                      spline_tune = spline_rec_tune
                      ),
      models =list(log = log_model,
                   rf=rf_model,
                   bt =xgboost_model_tune,
                   SVM_radial = svm_r_spec_tune,
                   SVM_poly = svm_p_spec_tune,
                   KNN = knn_spec_tune,
                   neural_network = nnet_spec_tune
                  ),
      cross = TRUE
   )
Donc 14 exemples en tout, avec un accuracy= 0.94
Hyperparamètres NN
hidden_units = 9 
penalty = 0.791
epochs = 956    
Recette tuning paramètre   
deg_free = 11              
Moel = Preprocessor09_Model2

Pousser les paramètres et le modèle pour faire la prédiction

# Deeplearning with Keras ("neural network - avec data meteo.rmd", data 2019 only)
Two-class classification, or binary classification, 
- 43 variables en entrée (sans sélection) => 350 dummy variables 
- 1 variable de prédiction (grave_or_not)

## Model : 
First try
- 2 layers, relu + sigmoid
- optimizer = optimizer_rmsprop
- loss = loss_binary_crossentropy
- epochs = 10

===> accuracy = 0.819
Selon plot(history), a partir de 5ème epochs le courbe devient stable

===> Test set = 0.839

Other try : à calibrer

## CV codé à la main en 10 blocs: 
Attention, avant de rentrer dans cv, il faut réxécuter "model <- keras_model_sequential()" and "model %>% compile"
Question à poser à Martial ??? : au bout de 4-5 boucles, accuracy s'approche d'1,    



# Time series : prediction de nombre d'accident