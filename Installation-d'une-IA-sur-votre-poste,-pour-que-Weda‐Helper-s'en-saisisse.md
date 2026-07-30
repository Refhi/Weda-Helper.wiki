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

Installez ensuite le logiciel en suivant les étapes de l'assistant d'installation.

---

# Étape 2 : Télécharger un modèle

Au premier lancement :

1. Ouvrez **LM Studio**.
2. Cliquez sur l'onglet **Discover**.
3. Recherchez un modèle.

Nous recommandons par exemple :

- **Qwen3 8B Instruct**
- **Mistral Small 3.2**
- **Gemma 3 12B** (pour les ordinateurs puissants)

Choisissez une version *Le format **GGUF** est le format standard utilisé par LM Studio. Il est optimisé pour fonctionner directement sur votre ordinateur, sans installation supplémentaire.

Vous verrez également différentes versions (par exemple **Q4_K_M**, **Q5_K_M**, **Q8_0**...) :

- **Q4_K_M** : recommandée dans la plupart des cas (bon compromis entre qualité et vitesse).
- **Q5_K_M** : un peu plus précise, mais plus gourmande en mémoire.
- **Q8_0** : excellente qualité, mais nécessite un ordinateur puissant.

En cas de doute, choisissez **Q4_K_M**.*GGUF**.

Cliquez ensuite sur **Download**.

Le téléchargement peut prendre plusieurs minutes selon votre connexion Internet.

---

# Étape 3 : Charger le modèle

Une fois le téléchargement terminé :

1. Ouvrez l'onglet **Chat**.
2. Sélectionnez le modèle téléchargé.
3. Attendez qu'il soit chargé en mémoire.

Vous pouvez vérifier son fonctionnement en lui posant une question.

---

# Étape 4 : Activer le serveur OpenAI

Weda-Helper communique avec LM Studio grâce à une interface compatible avec l'API OpenAI.

Dans LM Studio :

1. Ouvrez l'onglet **Developer**.
2. Cliquez sur **Start Server**.

Par défaut, le serveur écoute sur :

```
http://localhost:1234/v1
```

Laissez LM Studio ouvert lorsque vous utilisez Weda-Helper.

---

# Étape 5 : Configurer Weda-Helper

Dans les paramètres IA de Weda-Helper :

**Port du modèle d'IA local**

1234

**Nom des modèles d'IA local à utiliser.**

Choisissez le modèle chargé dans LM Studio.

**Clé API**

Laissez vide.

**Nombre de tokens de contexte autorisés**

Indiquez le nombre maximum de tokens de contexte autorisé par le Modèle et LM Studio (c'est facultatif, ça sert juste à avertir si le contexte dépasse le raisonnable)

---

# Conseils

## Quel modèle choisir ?

| Mémoire disponible | Modèle conseillé |
|-------------------|------------------|
| 8 Go | Qwen3 4B |
| 16 Go | Qwen3 8B |
| 32 Go ou plus | Gemma 3 12B ou modèles plus grands |

Les modèles plus volumineux produisent généralement de meilleurs résultats mais nécessitent davantage de mémoire.

---

## Garder LM Studio ouvert

Pour que Weda-Helper puisse utiliser l'IA, LM Studio doit rester ouvert et son serveur doit être démarré.

---

# Dépannage

## Weda-Helper ne trouve pas l'IA

Vérifiez que :

- LM Studio est ouvert ;
- le modèle est chargé ;
- le serveur est démarré ;
- l'endpoint est bien :


---

## Le modèle est très lent

Cela signifie généralement que le modèle est trop gros pour votre ordinateur.

Essayez un modèle plus petit (par exemple Qwen3 4B).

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