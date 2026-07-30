# Installation d'une IA locale pour Weda-Helper avec LM Studio

## Pourquoi installer une IA locale ?

Weda-Helper peut utiliser un modèle d'intelligence artificielle installé directement sur votre ordinateur.

Cette solution présente plusieurs avantages :

- 🔒 Les données restent sur votre ordinateur.
- ⚡ Les réponses sont rapides.
- 🌐 Aucune connexion Internet n'est nécessaire une fois le modèle téléchargé.
- 💰 Aucun abonnement à une IA en ligne n'est requis.

Pour cela, nous recommandons **LM Studio**, un logiciel gratuit permettant de télécharger et d'exécuter facilement des modèles d'IA.

---

# Prérequis

Avant de commencer, assurez-vous de disposer :

- d'un ordinateur sous Windows 10 ou Windows 11 (64 bits) ;
- d'au moins **16 Go de mémoire RAM** (8 Go minimum pour les petits modèles) ;
- de quelques dizaines de Go d'espace disque libre.

> **Conseil :** Si votre ordinateur possède une carte graphique NVIDIA récente, les performances seront encore meilleures.

---

# Étape 1 : Installer LM Studio

Téléchargez LM Studio depuis le site officiel :

https://lmstudio.ai/download

et cliquez sur "Download LM Studio for x"

double-cliquez sur le fichier téléchargé et suivez les étapes de l'assistant d'installation.

---

# Étape 2 : Télécharger un modèle

Au premier lancement :

1. Ouvrez **LM Studio**.
2. Cliquez sur Get Started
3. Cliquez sur "Dowload xxxxxx" pour télécharger le modèle recommandé automatiquement. (c’est un bon point de départ, vous pourrez toujours en choisir d’autre par la suite si nécessaire)

Le téléchargement peut prendre plusieurs minutes selon votre connexion Internet.

Cliquez sur "Continue"

Laissez "Turn on Developer Mode" inactif et "Start local LLM service on login" actif

cliquez sur "Continue to LM Studio"

Cliquez sur "Developper" dans la colonne de gauche, puis cliquez sur "status : stopped" pour démarrer le serveur.

Cliquez sur "Serveur settings" et activez "CORS"

---

**Facultatif : indiquez dans les options le nombre de tokens de contexte autorisés**

Indiquez le nombre maximum de tokens de contexte autorisé par le Modèle et LM Studio (c'est facultatif, ça sert juste à avertir si le contexte dépasse le raisonnable)

---

# Conseils

## Quel modèle choisir ?

pour vos premiers test, celui proposé est en général suffisant.

Ensuite fouillez ! Les modèles Qwen sont assez intéressant. le Qwen3.5-0.8B-GGUF a l’avantage d’être très léger, mais moins "intelligent" du coup.

Si les réponses sont trop lentes, prenez un modèle + léger... ou utilisez un ordinateur + puissant. Demandez à l’assistant de vous guider si nécessaire ! Bonne exploration !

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

Vous pouvez également mutualiser un gros ordinateur pour le cabinet médical entier. (ça c’est pour les geeks, ou alors demandez à votre assistance informatique de s’en occuper)

Vous devrez activer dans LM studio dans les "Server Settings" l’option "Serve on Local Network" (sur le gros ordinateur)

Et les autres ordinateurs devrons ouvrir un "pont" vers le gros ordinateur (Weda-Helper ne peut communiquer directement sur le réseau local) avec la commande powershell suivante :


`netsh interface portproxy add v4tov4 listenaddress=127.0.0.1 listenport=1234 connectaddress=192.168.1.12 connectport=1234`

listenaddress=127.0.0.1 : l'adresse locale sur laquelle le pont écoute — ici 127.0.0.1 (localhost), pour que Weda-Helper croie parler à un serveur local.
listenport=1234 : le port local sur lequel le pont écoute — doit correspondre au port configuré dans les options de Weda-Helper (ex: 1234 pour LM Studio).
connectaddress=192.168.1.12 : l'adresse IP du "gros ordinateur" sur le réseau local, celui qui héberge réellement le serveur d'IA.
connectport=1234 : le port sur lequel le serveur d'IA écoute sur le gros ordinateur.


pour vérifier que ça a fonctionné : 

`netsh interface portproxy show v4tov4`

pour supprimer le pont : 

`netsh interface portproxy delete v4tov4 listenaddress=127.0.0.1 listenport=1234`

---
## Changer de modèle n’a rien changé !

Au-delà du premier lancement, vous devez déclarer manuellement les modèles à utiliser dans les paramètres de Weda-Helper.

---

# FAQ

## Est-ce que mes données sont envoyées sur Internet ?

Non.

Avec cette configuration, toutes les données restent sur votre ordinateur.

---

## Faut-il une clé API ?

Non.

LM Studio fonctionne localement et ne nécessite aucune clé API.

---

## Puis-je utiliser un autre logiciel ?

Oui.

Weda-Helper est compatible avec toute API compatible OpenAI (par exemple Ollama), mais **LM Studio est le logiciel que nous recommandons pour sa simplicité d'utilisation.**

Pour OLLAMA vous devrez vous préoccuper de la taille du contexte à augmenter à 50000+ et activer le CORS pour secure.weda.fr (je vous laisse chercher)