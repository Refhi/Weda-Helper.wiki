# Avant-Propos
!!! ATTENTION !!! 

Si vous connectez un serveur IA distant à Weda-Helper, vous êtes directement responsable de l'envoi de ces données (médicales et nominatives) à un serveur distant.

Les développeurs de Weda-Helper ne peuvent être tenus responsables de l'usage que vous en ferez.
Vous ne devez déployer cette fonctionnalité QUE si vous avez rempli l'ensemble de vos obligations médicales et juridiques permettant l'usage d'un LLM distant et que vous en comprenez les implications.

Voici un résumé NON EXHAUSTIF des prérequis pour autoriser cet usage : 
- le serveur auquel vous allez connecté l'extension DOIT être agréé "HDS" (Hébergement Données de Santé).
- Vous devez informer vos patients de l'usage du modèle distant.

**cf. (de façon non exaustive) :**
**RGPD, art. 13-14 (information des personnes).** _Tout traitement de données personnelles impose d'informer la personne : finalité, base légale, destinataires, sous-traitants, durée de conservation, droits, et transferts hors UE le cas échéant. Un LLM distant, même hébergé chez un HDS, est un sous-traitant (art. 28) et doit figurer parmi les destinataires. Il faut un contrat de sous-traitance._

**Code de la santé publique, art. L.1111-8.** _L'hébergement de données de santé doit se faire chez un hébergeur certifié HDS. L'information du patient sur l'hébergement est traditionnellement attendue, et la certification HDS ne dispense pas de l'information RGPD._

**Loi bioéthique de 2021, art. L.4001-3 du CSP.**_ Lorsqu'un traitement algorithmique de données massives (IA) sert à un acte de prévention, de diagnostic ou de soin, le professionnel doit s'assurer que le patient en a été informé, ainsi que des modalités de ce traitement. Il doit aussi pouvoir en expliquer le fonctionnement. Le texte vise surtout les dispositifs médicaux à visée diagnostique ou thérapeutique. Pour un simple assistant de rédaction ou de synthèse, son application est discutée, mais l'informer reste la position prudente._

**Règlement européen sur l'IA (AI Act).** _Il ajoute des obligations de transparence et de supervision humaine, selon la classification du système. Elles pèsent surtout sur le fournisseur, mais le professionnel qui déploie l'outil est aussi concerné._

**Secret médical.** _Le transfert à un sous-traitant est admis dans le cadre HDS, mais la transparence envers le patient reste la bonne pratique._

**Droit d'opposition (art. 21 RGPD).**_ Le patient doit pouvoir refuser son usage _

# En résumé
Si vous n'êtes pas certains de ce que vous faites, passez votre chemin.
(oui, c'est dur, mais ne prenez pas de risque)

# Services proposant le status HDS :
- OVH (dans leur package "HDS")
- Azure
- il en existe forcément d'autres, n'hésitez pas à nous tenir informés si vous en trouvez


## Azure (le seul testé pour l'instant)

1. Ouvrir un compte Azure
Allez sur azure.microsoft.com/free et créez votre compte. Dans portal.azure.com > Abonnements, vérifiez que l’abonnement est actif et notez son Subscription ID. Les crédits offerts servent à payer les appels ; ils ne donnent pas automatiquement de quota.

2. Créer le projet en France Central
Ouvrez ai.azure.com > Create new project > Advanced options. Choisissez votre abonnement, un groupe dédié et France Central. Nommez le projet, puis cliquez Create. Azure crée aussi la ressource Foundry : notez son nom exact.

3. Déployer un premier modèle NON CONFORME
dans https://ai.azure.com/ , cliquez sur "Afficher les déploiements" puis "déployer un modèle de base", et "gpt-5-mini" dans le champ de recherche, puis "Déployer" > "Paramètres par défaut".
Retournez sur l'accueil, puis notez la clé API, le point de terminaison openAI, et le nom du modèle, que vous reporterez dans les options de Weda-Helper.

!!! ce premier modèle est non-HDS, il ne doit servir qu'aux dossiers-tests !!!
=> faites pas mal de tests sur votre dossier-test, pour montrer à Azure que vous êtes un utilisateur "normal".

4. Déployer un modèle conforme HDS (sous réserve que vous ayez signé le contrat HDS avec Azure)
normalement, au bout de 1-2 jours, Azure devrait vous autoriser gpt-6-luna (pour les petites tâches) et gpt-6-sol (pour les grosses tâches) qu'il faudra déployer en sélectionnant "Zone de données standard" (si ça vous met un message d'erreur de quota, c'est que c'est trop tôt ou que vous n'avez pas assez fait tourner le modèle sus-mentionné)

FAQ : 
- "c'est vraiment HDS Azure ?" : à vous de vérifier :)
- "comment je teste si ça marche ?" : cliquez sur la bulle du client en bas à droite, et tapez "test"