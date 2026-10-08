# Installation d'une IA locale pour Weda-Helper avec LM Studio

## Pourquoi installer une IA locale ?

Weda-Helper peut utiliser un modèle d'intelligence artificielle installé directement sur votre ordinateur.

Cette solution présente plusieurs avantages :

- 🔒 Les données restent sur votre ordinateur.
- ⚡ Les réponses sont rapides. (dépend de la puissance de l’ordinateur)
- 💰 Aucun abonnement à une IA en ligne n'est requis.

Pour cela, nous recommandons **LM Studio**, un logiciel gratuit permettant de télécharger et d'exécuter facilement des modèles d'IA.

---

# Prérequis

Avant de commencer, assurez-vous de disposer :

- d'un ordinateur sous Windows 10 ou Windows 11 (64 bits) ;
- d'au moins **16 Go de mémoire RAM** (8 Go minimum pour les petits modèles) ;
- de quelques dizaines de Go d'espace disque libre.

> **Conseil :** Si votre ordinateur possède une carte graphique récente, les performances seront encore meilleures.

---

# Étape 1 : Installer LM Studio

Téléchargez LM Studio (et non pas LM Studio Bionic !) depuis le site officiel :

https://lmstudio.ai/download _(Ctrl + clic pour ouvrir dans un nouvel onglet)_


<img width="1057" height="615" alt="image" src="https://github.com/user-attachments/assets/990b7034-dae3-48e9-8ee9-bfdd241d54db" />


Double-cliquez sur le fichier téléchargé et suivez les étapes de l'assistant d'installation.

---

# Étape 2 : Télécharger un modèle

Au premier lancement :

1. Ouvrez **LM Studio**.
2. Cliquez sur Get Started
3. Cliquez sur "Dowload xxxxxx" pour télécharger le modèle recommandé automatiquement. (c’est un bon point de départ, vous pourrez toujours en choisir d’autre par la suite si nécessaire)

OU dans LM studio cliquez sur "Model search" (dernière icone en bas à gauche)

<img width="248" height="43" alt="image" src="https://github.com/user-attachments/assets/f79a3a0e-86f6-4dae-8e81-f97d5fa5feb5" />

Choisissez un modèle:

<img width="700" height="265" alt="image" src="https://github.com/user-attachments/assets/13dcff15-2c5c-4ed4-8eb2-f0182c019c56" />

Les modèles Gemma 4 sont par exemple très efficients. NB: Le nombre de téléchargements est gage de popularité et probablement de qualité.

Le nombre GB indiqué à droite doit être inférieur au nombre de GB de votre VRAM (carte graphique).

<img width="1037" height="159" alt="image" src="https://github.com/user-attachments/assets/124227ed-a5bc-4049-a4f0-05ee783027c1" />

Une icone verte dans la liste déroulante indique que le modèle devrait être compatible avec votre système.
<img width="1006" height="427" alt="image" src="https://github.com/user-attachments/assets/ff617149-12aa-489e-ba13-ac348c6db691" />

Téléchargez.

<img width="252" height="78" alt="image" src="https://github.com/user-attachments/assets/a7cf4c43-49d7-45aa-9b5f-b3cc00a67dd9" />

Le téléchargement peut prendre plusieurs minutes selon votre connexion Internet.

Cliquez sur "Continue"

Laissez "Turn on Developer Mode" inactif et "Start local LLM service on login" actif

cliquez sur "Continue to LM Studio"

Dans LM Studio, activez CORS ici : 
<img width="675" height="338" alt="image" src="https://github.com/user-attachments/assets/d70715b5-c811-4eab-add0-8e46aeb11805" />


# Étape 3 : Chargez un modèle dans LM studio

Cliquez sur "Developper" dans la colonne de gauche, puis cliquez sur "status : stopped" pour démarrer le serveur.

<img width="392" height="45" alt="image" src="https://github.com/user-attachments/assets/d69b0d6a-ca0b-4a90-ba77-537184b4981e" />

Cliquez sur "Serveur settings" et activez "CORS" *nécessaire pour que Weda-Helper ait le droit d’y accéder*

Chargez votre modèle:
<img width="130" height="59" alt="image" src="https://github.com/user-attachments/assets/4bbcd011-ba54-40c8-85b2-99b48a4ddffa" />

Activez la modification des paramètres:
<img width="412" height="55" alt="image" src="https://github.com/user-attachments/assets/c947773b-ffda-41ab-90fd-b4bc905a59e9" />

Augmentez la longueur de contexte. Mais ATTENTION cela augmentera votre consommation de VRAM (GB). Il ne faut pas dépasser la valeur de votre carte graphique.
<img width="855" height="334" alt="image" src="https://github.com/user-attachments/assets/64a68326-07c9-4029-8fdb-bde64159136b" />
Augmentez le "context length" à 150 000 (si possible). *un dossier médical complet à analyser peut faire facilement 65000 tokens, il vaut mieux être large. Mais plus votre requête sera grosse, plus le temps d’analyse peut être important si votre ordinateur n’est pas assez puissant*

Tip: vous pouvez activer la quantization qui est un algorithme mathématique qui vous permettra de consommer moins de VRAM sans altérer trop les résultat de votre modèle. Ne descendez pas en dessous de Q8.
<img width="846" height="155" alt="image" src="https://github.com/user-attachments/assets/c22190a8-652f-424a-badc-68627b39ce68" />

Puis rechargez le modèle.

Facultatif mais recommandé : reportez la valeur du "context length" dans les options de Weda-Helper pour être averti en cas de dépassement potentiel.

---

# Conseils

## Quel modèle choisir ?

pour vos premiers test, celui proposé est en général suffisant.

Ensuite fouillez ! Les modèles Qwen sont assez intéressant. le Qwen3.5-0.8B-GGUF a l’avantage d’être très léger, mais moins "intelligent" du coup.

Si les réponses sont trop lentes, prenez un modèle + léger... ou utilisez un ordinateur + puissant. Demandez à l’assistant de vous guider si nécessaire !

Il existe un site pour vérifier quels modèles sont compatibles avec votre configuration : https://willitrunai.com/ Mais il ne permet pas de savoir quels sont les modèles pertinents sur le plan médical.

Bonne exploration !

**## 2 BIS - Utiliser une IA sur serveur HDS**

GPT-6.1 Sol sur Azure

1. Ouvrir un compte Azure
Allez sur azure.microsoft.com/free et créez votre compte. Dans portal.azure.com > Abonnements, vérifiez que
l’abonnement est actif et notez son Subscription ID. Les crédits offerts servent à payer les appels ; ils ne
donnent pas automatiquement de quota.

2. Créer le projet en Suède
Ouvrez ai.azure.com > Create new project > Advanced options. Choisissez votre abonnement, un groupe
dédié et Sweden Central / Suède centrale. Nommez le projet, puis cliquez Create. Azure crée aussi la
ressource Foundry : notez son nom exact.

3. Vérifier le quota
Dans Foundry : Manage > Quota. Sélectionnez swedencentral + gpt-6.1-sol + Data Zone Standard. Si le
quota est nul, cliquez Request quota et fournissez votre Subscription ID. Pour Sol, 100 unités correspondent ici
à 100 000 tokens/minute. Après une majoration, augmentez aussi l’allocation du déploiement.

4. Déployer le modèle
Dans Discover > Models, recherchez Sol, puis cliquez Deploy > Custom settings. Renseignez :
Modèle / version gpt-6.1-sol / 2026-09-29
Nom du déploiement gpt-6.1-sol
Type Data Zone Standard / DataZoneStandard - Europe
Région de la ressource Sweden Central / swedencentral
Débit Selon votre quota ; 10 000 TPM = petit test seulement.
Mise à niveau NoAutoUpgrade / sans mise à niveau automatique, si proposé.

5. Vérifier que cela fonctionne
Cliquez Deploy, puis vérifiez l’état Succeeded et les paramètres ci-dessus. Ouvrez le Playground du
déploiement et testez une phrase fictive, par exemple « Réponds bonjour ». Dans Gestion des coûts >
Budgets, créez une alerte : elle prévient, mais ne coupe pas automatiquement la facturation.

6. Utiliser l’API dans un logiciel compatible Azure
Modèle à renseigner : le nom du déploiement, ici gpt-6.1-sol.
Base URL : https://VOTRE-RESSOURCE.openai.azure.com/openai/v1/
Connexion : Microsoft Entra ID, ou clé de cette ressource Azure selon le logiciel. Retrouvez l’endpoint dans les
détails du déploiement ; gardez toute clé privée.

---

# Dépannage

## Weda-Helper ne trouve pas l'IA

Vérifiez que :

- LM Studio est ouvert ;
- le modèle est chargé ;
- le serveur est démarré ;
- CORS est activé


---

## Le modèle est très lent

Cela signifie généralement que le modèle est trop gros pour votre ordinateur. (l’idéal est d’avoir une carte graphique de jeux avec 6+ go de vram, mais plus c’est gros mieux c’est)

Essayez un modèle plus petit (par exemple Qwen3 4B).

Vous pouvez également mutualiser un gros ordinateur pour le cabinet médical entier. (ça c’est pour les geeks, ou alors demandez à votre assistance informatique de s’en occuper).

Vous devrez activer dans LM studio dans les "Server Settings" l’option "Serve on Local Network" (sur le gros ordinateur)

Pensez à ouvrir le Pare-Feu sur le port partagé si nécessaire

---
## Changer de modèle n’a rien changé !

Vérifiez dans la liste des modèles que le nouveau a bien été sélectionné (le ? bleu dans la fenêtre de discussion)

---

# FAQ

## Est-ce que mes données sont envoyées sur Internet ?

Non.

Avec cette configuration, toutes les données restent sur votre ordinateur.

---

## Faut-il une clé API ?

Non.

LM Studio fonctionne localement et ne nécessite aucune clé API.

Le paramètre API est tout de même disponible dans le paramètres de WH pour assurer une large compatibilité avec les outils locaux existants.

---

## Puis-je utiliser un autre logiciel ?

Oui.

Weda-Helper est compatible avec toute API compatible OpenAI (par exemple Ollama), mais **LM Studio est le logiciel que nous recommandons pour sa simplicité d'utilisation.**

Pour OLLAMA vous devrez vous préoccuper de la taille du contexte à augmenter à 50000+ et activer le CORS pour secure.weda.fr (je vous laisse chercher)

---

## Mon Assistant ne comprend rien à ce que je lui demande ! Je n’ai pas l’impression qu’il accède aux bonnes données !

L’assistant est en Beta, n’hésitez pas à ouvrir un ticket dédié si vous constatez un comportement inattendu. https://github.com/Refhi/Weda-Helper/issues/new/choose