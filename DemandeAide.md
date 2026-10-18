Lorsque vous rencontrez un problème avec Weda-Helper ou son Companion, vous serez parfois amenés à demander de l’aide.

Afin de cerner plus facilement le problème, un des développeur ou simplement un confrère bien intentionné vous demandera peut-être des informations techniques complémentaires nécessitant quelques manipulations.

Voici comment les obtenir :

# Log de Weda-Helper
Le log de Weda-Helper contiens des informations de débogage très importantes.

### 1 - Accéder à la console de la page en cours :
#### a - pour les pages "classiques" :
- Faites un clic droit n’importe où dans Weda, puis "Inspecter"
<img width="601" height="237" alt="image" src="https://github.com/user-attachments/assets/15fc3c51-e61a-4b15-b5fb-dff7f37a6069" />

- cliquez ensuite sur "Console"
<img width="601" height="237" alt="image" src="https://github.com/user-attachments/assets/f6db2be7-35bd-4ec2-84a3-905a512d9c82" />


#### b - pour déboguer l'IA : 
- aller dans chrome://extensions/
- activez le mode développeur en haut à droite
- Cliquez sur "Détail" dans la version de Weda-Helper que vous utilisez actuellement
- puis sur "src/offscreen/offscreen.html" (c'est là que le "moteur" de l'ia est logé).


### 2 - Préparer la console pour faciliter la collecte des infos pertinentes :
- la case preserve log doit être cochée (dans «console settings»)

<img width="312" height="202" alt="Capture d’écran du 2025-12-17 20-57-39" src="https://github.com/user-attachments/assets/5b46f670-979a-4994-a1b9-8ee443ac0278" />

<img width="312" height="202" alt="Capture d’écran du 2025-12-17 20-57-51" src="https://github.com/user-attachments/assets/e3984047-012e-4dc0-b7f3-880f6433a27a" />

- nettoyez le log (facultatif)
<img width="568" height="238" alt="image" src="https://github.com/user-attachments/assets/5a59e76d-22b9-425c-ad4d-d9a79494d1ab" />


### 3 - Enregistrer les infos du log importantes :
- déclenchez l’action qui conduit au bug

- faites un clic droit sur une des lignes du log apparues suite à l’action et "sauvegarder" ou "save as".
<img width="568" height="238" alt="image" src="https://github.com/user-attachments/assets/3e6340c1-d5e2-4f93-92d4-392f4931aca9" />

- vous pouvez ensuite joindre le fichier dans la conversation avec le développeur.

**/!\ vous devez impérativement supprimer les informations nominatives s’y trouvant /!\\**

# Tester une version temporaire de Weda-Helper
_Si un développeur vous invite à tester une version, voici la démarche_

### 1 - récupérer le fichier zip contenant la dernière version
[en cliquant ici](https://github.com/Refhi/Weda-Helper/archive/refs/heads/dev.zip)

### 2 - la dézipper
<img width="819" height="309" alt="image" src="https://github.com/user-attachments/assets/883fd2cf-12a7-4aef-bf20-b307998dd852" />
<img width="844" height="481" alt="image" src="https://github.com/user-attachments/assets/3f6c5647-61df-4495-8bd5-5ce04eced615" />
<img width="867" height="678" alt="image" src="https://github.com/user-attachments/assets/23bad364-7fca-4ed5-8839-238d24c3832b" />

### 3 - aller dans chrome dans la page des extensions
en tapant chrome://extensions/ dans la barre d'adresse ou en cliquant :
<img width="554" height="397" alt="image" src="https://github.com/user-attachments/assets/a6fd43d4-38b3-4ee1-95cb-ab314d3e3a86" />

### 4 - activer le mode développeur

<img width="331" height="253" alt="image" src="https://github.com/user-attachments/assets/d8862b7f-a020-42de-842d-eba86479a00f" />

### 5 - désactiver le Weda-Helper classique

<img width="652" height="301" alt="image" src="https://github.com/user-attachments/assets/2822040d-8587-4acf-ad4f-d785546d1d3c" />

### 6 - importer la version temporaire "charger la version non empaquetée"

<img width="510" height="241" alt="image" src="https://github.com/user-attachments/assets/822b4162-4868-49c6-9306-2856b115343a" />

et sélectionner Weda-Helper-dev

### 7 - recharger la page Weda sur laquelle faire vos tests.
Attention, toutes vos options sont temporairement remise à défaut car les paramètres de la version de développement et classique sont séparés.

### 8 - faites vos tests et rapportez les résultats sur le ticket d'incident

### 9 - /!\ pensez ensuite à désactiver la version test ! /!\\

et à réactiver la version classique
<img width="1345" height="491" alt="image" src="https://github.com/user-attachments/assets/9d7343da-5398-440d-8bd1-d1fd0e7624a8" />