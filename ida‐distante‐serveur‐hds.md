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