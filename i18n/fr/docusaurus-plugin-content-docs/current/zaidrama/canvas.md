---
id: canvas
title: Canevas créatif
description: "Le Canevas créatif intégré aux projets ZaiDrama : génération nodale d'images, de vidéos, d'audio et de texte, Zai unifié du projet, historique des versions, collaboration en temps réel et partage en lecture seule."
sidebar_position: 3
update_docs: engine-b
---

# Canevas créatif {#canvas}

Le Canevas créatif est un espace nodal infini intégré à chaque projet ZaiDrama. Organisez vos références, générez des images, des vidéos, de l'audio et du texte directement sur des nœuds, chaînez les sorties vers des nœuds en aval ou collaborez avec Zai directement sur le canevas — que vous exploriez des styles visuels, travailliez des plans autonomes ou prépariez des ressources pour une production complète.

## 1. Canevas et projets {#canvas-and-projects}

- **Intégré à chaque projet** : chaque projet s'ouvre avec un onglet **Canevas** dans l'établi, partageant les mêmes fichiers sources, ressources et contexte de projet — aucun espace isolé séparé à gérer.
- **Fil Zai unifié** : le panneau Zai du canevas partage la même conversation et le même environnement d'exécution que le Zai du projet, conservant tout le contexte lorsque vous passez du chat au canevas et à la timeline.
- **Pipeline vidéo et ressources unifié** : les nœuds vidéo du canevas utilisent le même pipeline de production `ClipOrder` que les clips de série, et tout visuel ou audio du canevas peut être enregistré dans la bibliothèque de ressources globale pour être réutilisé d'un projet à l'autre.

## 2. Gérer, importer et exporter {#manage-canvases}

Recherchez, changez et organisez tous vos canevas depuis la liste des projets. Depuis la barre supérieure du canevas, vous pouvez :

- importer ou exporter des packages ZIP de canevas (les archives ZIP non reconnues importent tout de même leurs fichiers médias) ;
- suivre l'état de la sauvegarde automatique (« Enregistré / Enregistrement… / Non enregistré ») avec détection de conflits entre fenêtres simultanées ;
- ouvrir **Historique des versions** pour prévisualiser, nommer, restaurer ou dupliquer des instantanés.

## 3. Nœuds et connexions {#nodes}

La barre d'outils comprend :

- **Sélectionner / Main** : sélectionner des nœuds ou déplacer le canevas ;
- **Ajouter des nœuds** : nœuds texte, image, vidéo et audio, avec prise en charge du regroupement ;
- **Téléverser des fichiers** : PNG, JPG, WEBP, MP4, WEBM, MP3, WAV (images ≤ 20 Mo, vidéos ≤ 200 Mo, audio ≤ 30 Mo) ;
- **Utiliser un média existant** : choisir depuis les médias du projet ou la bibliothèque de ressources globale ;
- **Préréglages** : configurations de nœuds en un clic, comme un générateur de script ou des planches de rotation de personnage ;
- **Paramètres du canevas** : format d'image par défaut, résolution, style d'arrière-plan et **Effacer le canevas**.

Les liens définissent les entrées de l'amont vers l'aval : relier un nœud image à un nœud vidéo le transmet comme image de début ou ressource de référence. La barre latérale gauche propose les onglets **Canevas**, **Bibliothèque de ressources** et **Prompts**.

## 4. Générer sur les nœuds {#generate}

Sélectionnez un nœud pour ouvrir son panneau de génération :

| Type | Contrôles et capacités |
| --- | --- |
| Image | Modèle, résolution, quantité, format d'image (« Auto » s'aligne sur la première image de référence) et style |
| Vidéo | Texte vers vidéo, image de début, images de début/fin et multi-références (plusieurs images de référence, ainsi que vidéo/audio de référence sur les modèles compatibles) ; utilisez `@` pour attribuer les rôles des ressources ; ajustez la résolution, la durée et l'activation audio selon les capacités du modèle |
| Audio | Génération unifiée pour la voix off (TTS), la musique de fond (BGM), les effets sonores (SFX), les bruitages (foley) et les chansons avec paroles — avec lecture intégrée et affichage plein écran des paroles dans l'Audio Lightbox |
| Texte | Instructions de rédaction faisant référence aux nœuds texte ou image connectés |

Une fois la génération terminée, les actions flottantes du nœud vous permettent de poursuivre avec **Générer une vidéo**, **Générer une image**, **Voix off** ou **Continuer au plan suivant**.

Les nœuds image et vidéo incluent également la rétro-ingénierie de prompt, le recadrage, le découpage, l'agrandissement (upscale), l'inpainting (retouche par masque), la génération multi-angles, la capture d'image vidéo (première / actuelle / dernière image) et l'enregistrement dans la bibliothèque. Le recadrage, le découpage et l'agrandissement s'exécutent localement sans frais.

Les modèles disponibles dépendent du catalogue actif de la plateforme — voir [Modèles et capacités](./models.md).

## 5. Zai sur le canevas {#canvas-zai}

Le panneau flottant Zai sur le canevas reste synchronisé avec le fil de votre projet :

- **Portée** : agit sur les nœuds sélectionnés lorsqu'une sélection est active, ou sur l'ensemble du canevas sinon ;
- **Compréhension multimodale** : inspecte les nœuds image, vidéo et audio ainsi que les documents du projet ;
- **Recherche web** : recherche des informations en direct si nécessaire et cite ses références ;
- **Mémo** : mémo persistant en haut du panneau, lu à chaque tour et modifiable aussi bien par vous que par Zai ;
- **Annuler ce tour** : annule en un clic toutes les modifications structurelles apportées au canevas par Zai lors d'un tour.

### 5.1 Confirmation de génération {#approval}

Chaque fois que Zai déclenche une génération facturable nécessitant une approbation, une carte de confirmation affiche le coût estimé en USD et les paramètres avant tout débit (avec un bouton direct **Recharger** si le solde est insuffisant). Gérez les seuils dans **Paramètres → Autorisations d'exécution** :

- **Toujours demander** : exige une confirmation avant chaque action facturable ou sensible.
- **Auto (par défaut)** : lorsque le solde est suffisant, les petits appels image/audio jusqu'à 0,50 $ et les vidéos uniques jusqu'à 0,10 $ sur une fenêtre glissante de 24 heures s'exécutent automatiquement ; les tâches plus importantes, les lots, les relances, les remplacements de modèle verrouillé et les modèles sans restriction non approuvés demandent toujours confirmation.
- **Pleine vitesse** : exécute automatiquement la génération d'images, de vidéos et d'audio dans la limite de votre plafond budgétaire glissant sur 24 heures ; les actions dépassant ce plafond ou les actions sensibles demandent toujours confirmation.
- Les actions irréversibles (suppression de nœuds, effacement du canevas) demandent toujours confirmation. Les clics manuels sur les boutons de génération des nœuds ne sont pas régis par les niveaux d'autorisation de l'agent.

## 6. Historique des versions {#history}

Ouvrez **Historique des versions** dans la barre supérieure pour prévisualiser, nommer ou restaurer des instantanés :

- des instantanés sont enregistrés automatiquement pendant l'édition ainsi qu'avant les suppressions, restaurations ou modifications de Zai ;
- les instantanés nommés sont conservés de manière permanente ;
- restaurez sur place ou enregistrez comme nouvelle copie du canevas.

## 7. Collaboration, espaces d'équipe et partage {#share}

Le Canevas créatif prend en charge à la fois la **collaboration multijoueur en temps réel** et le **partage public en lecture seule**, avec des autorisations distinctes :

- **Collaboration en direct et commentaires par image** : plusieurs collaborateurs modifient ensemble les nœuds et les liens en temps réel et laissent des commentaires épinglés ou calés à l'image près ; chaque collaborateur conserve un contexte de conversation Zai personnel isolé.
- **Espaces d'équipe et portefeuilles partagés** : organisez les canevas d'équipe dans un espace d'équipe avec un **Portefeuille partagé d'équipe** optionnel et des plafonds de dépenses par membre (ou payez depuis les portefeuilles individuels).
- **Invitations par rôle et à usage unique** : générez des liens d'invitation éditeur/lecteur ou des liens à usage unique.
- **Liens publics en lecture seule** : créez sous **Partager** un lien de consultation ne nécessitant aucune connexion, révocable à tout moment.
