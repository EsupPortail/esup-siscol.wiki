# Coté Pégase, 
le champs Césure de l'inscription validé pour l'étudiant peut avoir 3 valeurs :
- ANNEE
- SEMESTRE
- SANS

Voici un exemple d'un étudiant  :

# Coté ESUP-SiScol, 
le paramétrage reprend ses valeurs pour les transcoder afin de reprendre les valeurs possibles qu'on pouvait avoir dans Apogée pour les cursus aménagés :
  pcscol:
    cesures:
       ANNEE: 1
       SEMESTRE: 2
       SANS: 3

Enfin, coté ESUP-Stage, dans les Paramètres généraux, il faut indiquer 1,2 dans la partie Codes césures... :
et avoir le type de convention CESURE actif dans la nomenclature avec les templates actifs 


Ce paramétrage fait, un étudiant en césure se verra proposer la convention Cesure sans problème :

