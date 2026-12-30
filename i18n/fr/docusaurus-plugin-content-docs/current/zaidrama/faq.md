---
id: faq
title: FAQ ZaiDrama
description: "Foire aux questions sur les comptes, la production ClipOrder, les reprises, le Canevas créatif, l'audio et les exports dans ZaiDrama."
sidebar_position: 5
update_docs: engine-b
---

# FAQ ZaiDrama {#faq}

Réponses aux questions les plus fréquentes sur les comptes, la production, le Canevas créatif, l'audio et les exports dans ZaiDrama. Si vous débutez, commencez par [Bien démarrer avec ZaiDrama](./getting-started.md). Pour les détails sur le compte unifié et le solde, consultez [Compte, solde et assistance](../platform/account.md).

## Quelles limites dois-je connaître avant d'utiliser ZaiDrama ? {#capability-boundaries}

- La génération multimédia passe par des modèles gérés par la plateforme ; la vitesse, la disponibilité et les politiques de contenu dépendent de l'état en direct des modèles.
- Zai automatise la majeure partie de l'analyse et de la rédaction, tout en vous laissant les choix créatifs, la validation des ressources et les confirmations de dépenses.
- Les modèles vidéo diffèrent selon le nombre maximal d'images de référence, la prise en charge de l'image de fin, les durées, les pistes audio et les résolutions.
- Connectez-vous sur le web ou via les applications natives — aucune clé API tierce n'est requise.

## Comptes, connexion et applications {#install-deploy-update}

### Comment démarrer ? {#how-to-install}

Cliquez sur **Commencer à créer** sur la page d'accueil, connectez-vous avec votre compte unifié, puis décrivez votre objectif ou joignez un roman, un scénario ou des images de référence depuis l'accueil. Votre premier message crée le projet et ouvre l'espace de travail. La création d'un projet est gratuite ; le chat et la génération multimédia partagent un même solde en USD au paiement à l'usage.

Des applications natives sont disponibles pour **macOS (Universal DMG)**, **Windows (64 bits / Microsoft Store)**, **iOS (App Store)** et **Android (APK)** en plus de l'application web.

### Comment me connecter ou réinitialiser mon mot de passe ? {#default-login}

- Connectez-vous avec votre adresse e-mail ou nom d'utilisateur et votre mot de passe, ou via OAuth tiers.
- Utilisez **Mot de passe oublié ?** dans la boîte de dialogue de connexion pour le réinitialiser via un code de vérification par e-mail.
- Modifiez votre mot de passe une fois connecté depuis **Profil** dans le menu du compte.
- Accéder depuis **Creative Studio** sur ourzai.com réutilise automatiquement votre session active.

Ne partagez jamais vos mots de passe ni vos codes de vérification dans le chat.

### Comment consulter les appareils actifs ou supprimer mon compte ? {#account-security}

Ouvrez **Profil → Appareils** pour consulter et déconnecter individuellement vos appareils ; la suppression du compte se trouve également dans **Profil**.

### Que faire si une page ne se charge pas ou si une requête échoue ? {#page-request-failure}

Vérifiez votre connexion et actualisez la page. Pour une tâche individuelle en échec, consultez le reçu d'erreur dans le chat ou sur la timeline des clips. En cas de problème persistant, contactez l'assistance via **Aide et commentaires** en joignant l'horodatage et des captures d'écran.

### Comment la plateforme se met-elle à jour ? Vais-je perdre mon travail ? {#platform-updates}

Les versions web et les paquets web des applications de bureau se mettent à jour automatiquement. Les tâches vidéo déjà soumises se rétablissent automatiquement après un redémarrage, et les rendus terminés ne sont jamais écrasés silencieusement.

### Où sont stockés les projets et comment les sauvegarder ? {#where-is-data}

Les projets, ressources et sorties sont stockés dans le cloud. Téléchargez tout ce que vous souhaitez conserver à long terme : exportez une archive complète du projet au format ZIP depuis **Paramètres du projet**, ou exportez des MP4, des sous-titres et des bundles de projet Jianying modifiables depuis n'importe quel `Cut`.

### Que faire si mon stockage est plein ? {#storage-full}

Ouvrez **Stockage** dans le menu du compte pour consulter l'utilisation par projet et utilisez **Nettoyer l'historique** afin de supprimer les anciennes versions inutilisées tout en conservant les versions actuellement sélectionnées.

## Travailler avec Zai {#setup-and-assistant}

### Dois-je configurer des identifiants avant de commencer ? {#required-credentials}

Non. Un compte de plateforme unifié suffit — les capacités de chat, d'image, de vidéo et d'audio sont hébergées par la plateforme.

### Comment demander à Zai de démarrer ou poursuivre la production ? {#start-or-resume-assistant}

Dites-le directement à Zai dans le chat du projet (par exemple « lance la production » ou « continue avec les clips restants »). Zai vérifie l'état actuel du projet et reprend à partir de ce qui manque, en affichant des cartes de question ou de confirmation si nécessaire.

### Zai va-t-il dépenser de l'argent sans demander ? {#assistant-spending}

Jamais au-delà de votre périmètre approuvé :

- les exécutions de production et les reprises ciblées affichent d'abord un devis en USD en direct et ne réservent les fonds qu'après votre approbation ;
- les actions dépassant une autorisation approuvée ou déclenchant une génération importante ou en lot redemandent confirmation ;
- l'analyse des sources, l'organisation des ressources et la rédaction initiale des `ClipOrder` s'exécutent directement sans carte de confirmation multimédia ;
- l'écrasement d'un contenu modifié manuellement demande toujours confirmation au préalable.

### Puis-je ne tourner qu'une partie du projet dans un premier temps ? {#partial-production}

Oui. Demandez à Zai de « générer uniquement les fiches de personnages », « tourner d'abord l'épisode 1 » ou « ne tourner que les deux premiers clips ». Les devis et l'exécution restent strictement dans ce périmètre.

### Zai sait-il lorsque je modifie des éléments dans l'établi ? {#workbench-edits}

Oui. Les modifications de ressources, les changements de `ClipOrder` et les changements de version de prise sont enregistrés dans l'état du projet afin que Zai travaille à partir de vos dernières modifications et vous demande confirmation avant d'écraser des champs modifiés manuellement.

### Que faire si Zai ne répond plus ou expire ? {#assistant-startup-failure}

Actualisez la page ; la connexion reprend automatiquement sans perdre le tour en cours. Si le problème persiste, notez l'heure et contactez **Aide et commentaires**.

## Modèles et fournisseurs {#providers-models-api}

### Quels modèles ZaiDrama prend-il en charge, et puis-je les choisir ? {#supported-providers}

La plateforme orchestre les modèles par usage (texte vers image, image vers image, vidéo guidée par images ou multi-références, narration, BGM, SFX/foley, etc.). Vous pouvez choisir parmi les candidats actifs dans **Paramètres du projet** et dans le panneau du nœud du canevas ; le modèle de chat de Zai est géré par la plateforme. Voir [Modèles et capacités](./models.md).

### Puis-je brancher mes propres fournisseurs de modèles ? {#custom-provider-setup}

Non. ZaiDrama héberge le routage des modèles de manière centralisée et ne prend pas en charge les fournisseurs personnalisés.

- Pour appeler les modèles de la plateforme depuis votre propre code, créez une clé API dans la console développeur (`https://api.ourzai.com/v1`) — voir le [Démarrage rapide de l'API](../api/quickstart.md).
- Les jetons d'accès personnels (`zdr-...`) créés dans **Paramètres → Jetons d'accès** servent aux outils externes ou aux clients MCP pour se connecter à ZaiDrama lui-même.

### Que faire si une génération échoue ? {#auth-rate-limit-timeout}

Consultez la raison de l'échec dans le reçu du chat ou sur la timeline des clips. Les erreurs transitoires en amont sont réessayées automatiquement ; si un clip échoue toujours, lancez une reprise ciblée sur ce clip au lieu de soumettre à nouveau tout le lot.

## Flux de travail et production {#project-workflow-and-tasks}

### Dois-je d'abord choisir un mode narration, drame ou publicité ? {#choose-mode-and-route}

Non. Tous les travaux vidéo et de série reposent sur des `ClipOrder` unifiés, où chaque clip déduit ou déclare sa voie d'exécution (`frames`, `references` ou `t2v`) et peut être combiné librement au sein d'un même épisode. Voir [Flux de travail créatif](./workflows.md).

### Quels formats de fichiers sources sont pris en charge ? {#supported-source-formats}

- Documents : `.txt`, `.md`, `.docx`, `.epub`, `.pdf` (≤ 50 Mo chacun, 5 maximum par message) ;
- Images : PNG, JPG, WebP (≤ 5 Mo chacune, 5 maximum par message) ;
- Un texte long collé se réduit en carte source et est enregistré comme fichier source du projet.

Les PDF numérisés nécessitent d'abord une reconnaissance optique (OCR) ; les anciens fichiers `.doc` doivent être convertis en `.docx`.

### Où suivre l'avancement de la production ? {#production-progress}

Suivez en temps réel les clips en file d'attente, en cours, prêts et en échec depuis les reçus du chat et la timeline des clips dans l'établi.

### Pourquoi la production s'est-elle arrêtée ? {#stage-blocked}

Causes fréquentes :

- une carte de confirmation de devis ou de question attend votre réponse au-dessus de la zone de saisie ;
- un clip a échoué à une vérification `Blocker` ou à la validation des spécifications et nécessite un ajustement ;
- le périmètre d'exécution approuvé est terminé et Zai attend votre feu vert pour lancer la série de clips suivante.

### Comment mettre en pause, reprendre ou annuler une exécution ? {#task-states}

Demandez à Zai dans le chat de mettre en pause, reprendre ou annuler. La reprise poursuit les tâches inachevées sans double facturation ; l'annulation stoppe uniquement les tâches non soumises et libère les réservations tout en conservant les sorties terminées.

### Comment reprendre un seul clip ? {#reshoot-segment}

Indiquez à Zai quel clip modifier et comment, ou cliquez sur **Reprendre** sur ce clip. Après confirmation du devis, seul ce clip est régénéré sous forme d'une nouvelle version de prise.

### Comment éviter qu'une version qui me plaît ne soit remplacée ? {#pin-version}

Sélectionnez la prise souhaitée dans le sélecteur de versions. Les versions sélectionnées sont protégées par un numéro de séquence monotone afin que d'anciennes tâches encore en cours n'écrasent jamais votre choix, et les prises antérieures restent disponibles.

## Visuels, vidéo et audio {#visuals-video-audio}

### Comment améliorer la cohérence des personnages ? {#character-consistency}

Validez la fiche principale du personnage avant de lancer les clips vidéo, et réutilisez vos ressources entre projets via la bibliothèque de ressources globale. La mise à jour d'une fiche marque les clips concernés comme obsolètes via le hachage de contenu, sans jamais les écraser silencieusement.

### Comment gérer les changements de tenue d'un personnage ? {#character-looks}

Enregistrez chaque tenue comme une ressource personnage distincte dans le même `group` que l'apparence principale, et référencez explicitement son `@[key]` dans le prompt du `ClipOrder` pour préserver la cohérence du visage d'une tenue à l'autre.

### Comment maintenir la continuité visuelle entre clips adjacents ? {#shot-continuity}

Réutilisez des ressources partagées de personnages, de lieux et d'accessoires avec un éclairage et des tenues cohérents ; pour des transitions fluides, transmettez la dernière image du clip précédent comme image de début du clip suivant.

### Comment fonctionnent les images de début et de fin ? {#first-and-last-frame}

Les `ClipOrder` (voie `frames`) comme les nœuds vidéo du Canevas créatif prennent en charge l'image de début et une image de fin optionnelle dès lors que le modèle sélectionné accepte une image de fin.

### Pourquoi des personnes apparaissent-elles sur une fiche de lieu ? {#people-in-scene-images}

Les modèles d'image ignorent parfois les consignes excluant les personnages. Régénérez la ressource de lieu ou utilisez l'outil de retouche par masque du canevas pour retirer les silhouettes indésirables.

### Quelles fonctionnalités audio et de voix off sont prises en charge ? {#voice-over-support}

- **Dialogues** : générés directement par les modèles vidéo compatibles avec l'audio.
- **Narration** : choisissez le doublage en post-production ou la voix off TTS intégrée (avec réglages de voix et de vitesse) dans **Paramètres du projet**.
- **BGM / SFX / Foley / Chansons** : générez de la musique de fond, des effets sonores, des bruitages et des chansons avec paroles directement dans le chat ou sur le canevas, puis mixez-les avec atténuation automatique (auto-ducking) sur la timeline multipiste du `Cut`.

### Puis-je personnaliser les sous-titres et leur alignement ? {#subtitle-style}

Oui. Configurez la police, la taille, la couleur et la position dans **Paramètres du projet → Style des sous-titres**, avec un alignement temporel des sous-titres basé sur l'ASR inclus dans les exports MP4 et Jianying.

## Canevas créatif {#creative-canvas}

### Quel est le lien entre le Canevas créatif et les projets ? {#canvas-vs-project}

Le Canevas créatif est directement intégré dans l'onglet **Canevas** de chaque projet, partageant les mêmes fichiers sources, ressources et conversation Zai unifiée. Utilisez-le pour itérer librement sur des images, vidéos et pistes audio, collaborer ou construire directement vers un montage final. Voir [Canevas créatif](./canvas.md).

### Zai dépense-t-il de l'argent automatiquement sur le canevas ? {#canvas-approval}

Il respecte toujours votre mode dans **Paramètres → Autorisations d'exécution** :

- **Toujours demander** : confirme avant chaque génération facturable ou action sensible ;
- **Auto (par défaut)** : lorsque le solde est suffisant, exécute automatiquement les petits appels image/audio jusqu'à 0,50 $ et les vidéos uniques jusqu'à 0,10 $ sur une fenêtre glissante de 24 heures, tout en demandant confirmation pour les tâches plus importantes ou les lots ;
- **Pleine vitesse** : s'exécute automatiquement dans la limite de votre plafond budgétaire personnalisé sur 24 heures.

Les actions irréversibles (suppression de nœuds, effacement du canevas) demandent toujours confirmation ; les clics manuels sur les boutons de génération des nœuds ne sont pas régis par les niveaux d'autorisation de l'agent.

### Puis-je partager ou sauvegarder un canevas ? {#canvas-share-export}

- Prend en charge la collaboration multijoueur en temps réel, les commentaires par image, les Portefeuilles partagés d'équipe et les liens d'invitation par rôle ou à usage unique ;
- **Partager** crée un lien public révocable en lecture seule ne nécessitant aucune connexion ;
- Exportez/importez des archives ZIP de canevas et restaurez des instantanés nommés via **Historique des versions**.

## Facturation, données et exports {#cost-data-export}

### Où consulter mon solde et mes dépenses ? {#view-and-control-cost}

Ouvrez **Facturation et solde** dans le menu du compte en bas à gauche depuis n'importe quelle page pour voir votre solde disponible, vos montants réservés, le détail des débits et les options de recharge. Les récompenses quotidiennes et de parrainage se trouvent dans **Récompenses**.

### Que puis-je exporter ? {#project-zip-vs-full-backup}

- **MP4 final** : exportez un épisode ou une vidéo complète depuis n'importe quel `Cut` (avec audio multipiste, transitions et sous-titres) ;
- **Bundle de projet Jianying** : bundle modifiable contenant les clips vidéo, l'audio multipiste et les sous-titres alignés ;
- **Archive du projet (ZIP)** : exportez l'ensemble du projet (ressources, canevas et fichiers sources) depuis **Paramètres du projet** ;
- **Médias individuels** : téléchargez directement les fichiers image, vidéo et audio d'origine.

### Que se passe-t-il s'il manque des clips lors de l'export d'un Cut ? {#project-export-missing-clips}

L'export d'un `Cut` n'omet jamais silencieusement de clips : il liste explicitement chaque clip manquant afin que vous puissiez les générer d'abord ou confirmer explicitement l'export des seuls clips terminés.

### Existe-t-il des applications natives de bureau et mobiles ? {#mobile-app-support}

Oui. En plus du web, ZaiDrama propose des applications natives pour **macOS (Universal DMG)**, **Windows (64 bits / Microsoft Store)**, **iOS (App Store)** et **Android (APK)**.

### Puis-je utiliser les œuvres exportées à des fins commerciales ? ZaiDrama est-il open source ? {#commercial-use}

Les droits d'utilisation des œuvres que vous créez et exportez légalement dans ZaiDrama sont régis par les Conditions d'utilisation de la plateforme. La plateforme ZaiDrama elle-même est un logiciel propriétaire à code fermé. Pour les demandes entreprise, contactez l'assistance via **Aide et commentaires**, ou intégrez via [MCP](./mcp.md) et l'[API développeur](../api/quickstart.md).

## Bonnes pratiques qualité et coûts {#quality-and-cost-best-practices}

1. Validez d'abord le style sur quelques clips ou fiches de ressources avant de lancer la production vidéo en volume.
2. Enregistrez les variantes de tenues d'un personnage dans le même `group` et référencez-les via `@[key]`.
3. Ne transmettez à chaque clip que les ressources nécessaires pour éviter de diluer les contraintes visuelles.
4. Utilisez des reprises ciblées pour ajuster un seul clip plutôt que de relancer tout un épisode.
5. Surveillez **Facturation et solde** ainsi que les devis préalables pour respecter votre budget.
