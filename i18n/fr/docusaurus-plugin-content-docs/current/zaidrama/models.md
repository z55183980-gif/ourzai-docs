---
id: models
title: Modèles et capacités dans ZaiDrama
description: "Comment ZaiDrama route les modèles par usage pour l'image, la vidéo, l'audio et le texte, ainsi que les limites de capacités, les modèles sans restriction optionnels et le dépannage."
sidebar_position: 4
update_docs: engine-b
---

# Modèles et capacités dans ZaiDrama {#providers}

Cette page explique comment ZaiDrama sélectionne les modèles par usage, comment fonctionnent les limites de capacités et comment résoudre les problèmes de génération. Pour appeler directement les modèles de la plateforme depuis votre propre code, consultez le [Démarrage rapide de l'API](../api/quickstart.md).

Vous n'avez besoin d'aucune clé API tierce pour créer dans ZaiDrama. La plateforme route chaque appel par **usage** et vous permet de choisir parmi les candidats actifs dans les paramètres du projet et le panneau de génération du canevas.

## 1. Usages des modèles {#model-usages}

Chaque appel de modèle appartient à un usage défini :

| Catégorie | Usage | Tâches typiques |
| --- | --- | --- |
| Texte | Simple / Complexe (`text.simple` / `text.complex`) | Analyse des sources, notes de production, rédaction par épisode, écriture sur le canevas |
| Texte | Assistant de projet et de canevas (`text.project_agent`) | Conversation Zai unifiée et orchestration des outils entre projet et canevas |
| Texte | Inspection et revue multimodales (`text.canvas_view` / `text.vision_review`) | Inspection de nœuds image, vidéo et audio ou revue de sorties |
| Texte | Recherche web et d'images (`text.web_search` / `text.image_search`) | Collecte de références en direct |
| Image | Texte vers image (`image.t2i`) | Fiches de personnages, lieux, accessoires, images de début à partir de texte |
| Image | Image vers image (`image.i2i`) | Génération guidée par référence, variantes de tenue, multi-angles, inpainting |
| Vidéo | Vidéo guidée par images (`video.i2v`) | Vidéo pilotée par une image de début (ou images de début/fin) |
| Vidéo | Vidéo multi-références (`video.r2v`) | Vidéo pilotée par des références de personnages, de lieux et d'accessoires/produits |
| Audio | Narration (`audio.narration`) | Synthèse de voix off TTS et échantillons de voix de personnages |
| Audio | Musique / SFX / Foley (`audio.bgm` / `audio.sfx` / `audio.foley`) | Musique de fond, chansons avec paroles, effets sonores d'ambiance et bruitages d'action |

Avec les réglages par défaut activés, la plateforme choisit automatiquement un modèle disponible qui satisfait les contraintes de la requête.

## 2. Où choisir vos modèles {#user-model-selection}

| Emplacement | Options configurables |
| --- | --- |
| Paramètres du projet → Modèles et paramètres | Modèles d'image, de vidéo et de narration par défaut, résolution, format d'image, voix et vitesse |
| Canevas créatif → Panneau de génération du nœud | Modèle et paramètres spécifiques pour la génération d'image, de vidéo ou d'audio en cours |
| Préférences de génération du compte | Modèles multimédias par défaut et autorisations d'exécution pour les nouveaux projets et canevas |

- Les listes déroulantes affichent uniquement les modèles actuellement disponibles pour cet usage.
- Si un modèle choisi est temporairement indisponible, l'interface vous en informe clairement afin que vous puissiez revenir à la route par défaut ou sélectionner un autre candidat.
- Le modèle de chat de Zai et ses modèles d'analyse interne sont gérés par la plateforme.

## 3. Limites de capacités {#capability-boundaries}

Les capacités sont déclarées par modèle plutôt que devinées par fournisseur. Les contrôles affichés dans le panneau de génération reflètent les capacités exactes de chaque modèle :

- **Image** : texte vers image, image vers image (références et inpainting), résolutions prises en charge, formats d'image et arrière-plans transparents ;
- **Vidéo** : texte vers vidéo, image de début, image de fin, images multi-références (les limites varient selon le modèle), vidéo/audio de référence, durées, résolutions et formats d'image pris en charge ;
- **Piste audio vidéo** : certains modèles permettent d'activer/désactiver l'audio, certains génèrent toujours de l'audio et d'autres sont muets ;
- **Audio** : narration TTS (voix et vitesse), BGM, SFX, foley et chansons avec paroles.

Les requêtes qui dépassent les capacités déclarées d'un modèle (comme transmettre une image de fin à un modèle ne prenant pas en charge les images de fin, ou dépasser les limites de prompt) échouent d'emblée avant facturation — sans jamais dégrader ni tronquer silencieusement.

## 4. Modèles sans restriction optionnels et politique de contenu {#uncensored-models}

Les modèles standards sont utilisés par défaut. Les comptes adultes vérifiés éligibles (18+) peuvent contacter l'assistance en ligne pour activer les **modèles d'image et de vidéo sans restriction**, puis choisir une politique par projet ou par canevas :

| Politique | Libellé dans l'interface | Comportement |
| --- | --- | --- |
| `off` | Standard | Modèles standards uniquement (par défaut) |
| `on_demand` | À la demande | Modèles standards en priorité ; bascule vers les modèles sans restriction uniquement si nécessaire |
| `prefer_uncensored` | Toujours | Privilégie les modèles d'image et de vidéo sans restriction |

Quelle que soit la politique choisie, les générations facturables affichent toujours un devis préalable et une demande de confirmation avant exécution.

## 5. Crédits et facturation {#credits-and-usage}

Votre solde disponible et votre relevé détaillé se trouvent sous **Facturation et solde** dans le menu du compte. Chaque génération est facturée en USD selon `tarif × utilisation` avec une précision de 0,0001 $ (minimum 0,0001 $).

Pour toute question liée à un solde insuffisant ou à la facturation, notez le nom du projet et l'horodatage, puis contactez l'assistance via **Aide et commentaires** au lieu de relancer de manière répétée.

## 6. Dépannage {#troubleshooting}

### Côté utilisateur {#user-troubleshooting}

- **Modèle absent de la liste déroulante** : non proposé pour cet usage ou temporairement indisponible ;
- **Modèle sélectionné indisponible** : revenez à la route par défaut de la plateforme ou choisissez un autre modèle disponible ;
- **Échec de la génération** : consultez la raison de l'échec dans le reçu du chat ou sur la timeline des clips et ne reprenez que le clip concerné ;
- **Attente longue en file** : les tâches sont planifiées de manière asynchrone — évitez les soumissions en double ;
- **Solde insuffisant** : rechargez sous **Facturation et solde** ou directement depuis la carte de confirmation.
