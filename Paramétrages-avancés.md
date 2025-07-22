# Catégorisation automatique dans le module "Télécharger des documents"

Il faut que les documents pdf soient en OCR.

Il faut cliquer sur la molette ici :

![image](https://github.com/user-attachments/assets/c2e6c3b4-0da2-45b9-8c65-5da4ea3e42cf)
 

Du coup, dans les options de Weda Helper on retrouve ses propres catégories. Il faut alors définir les mots clés ainsi :

CATEGORIE 1 : mot clé 1 , mot clé 2 , mot clé 3

CATEGORIE 2 : mot clé 4 , mot clé 5

etc...

Dès le premier mot clé repéré dans le PDF, la catégorie correspondante lui est attribuée, dans l'ordre présent dans les options. Il ne faut pas hésiter à répéter une catégorie plus bas dans la liste avec d'autres mots clés :

CATEGORIE 1 : mot clé 1 , mot clé 2 , mot clé 3

CATEGORIE 2 : mot clé 4, mot clé 5

CATEGORIE 3 : mot clé 6 

CATEGORIE 2 : mot clé  7 , mot clé 8 , mot clé 9

Dans mon exemple, Weda Helper va parcourir le document à la recherche des mots clés, il va d'abord chercher "mot clé 1". S'il le trouve il attribuera CATEGORIE 1. S'il ne le trouve pas pas, il va chercher "mot clé 2" et ainsi de suite et attribuera la catégorie correspondante au 1er mot clé trouvé.

Ex : si le premier qu'il trouve est "mot clé 8", il attribuera la CATEGORIE 2.

Il ne faut pas hésiter à ajuster les mots clés au fur et à mesure de l'utilisation.