---
id: workflows
title: Flux de travail créatif
description: "Comment ZaiDrama passe d'une demande au montage final : brief créatif, ressources partagées et ClipOrders unifiés, exécutions de production transactionnelles, vérifications automatiques et points de confirmation."
sidebar_position: 2
update_docs: engine-b
---

# Flux de travail créatif {#workflows}

Décrivez le résultat souhaité en tant que réalisateur. Zai vous aide à le transformer en brief créatif, ressources partagées et `ClipOrder`, puis génère, vérifie et reprend sélectivement les clips après votre approbation du devis, avant de livrer la vidéo finale depuis une playlist d'assemblage `Cut`. Cette page explique le processus, les décisions nécessitant votre accord et les bonnes pratiques pour préserver la cohérence du résultat.

## 1. Vue d'ensemble {#overview}

```mermaid
flowchart TD
    A["Idée / roman / scénario / brief produit"] --> B["Brief créatif (CreativeBrief)"]
    B --> C["Ressources partagées (personnages et tenues, lieux, accessoires, audio)"]
    C --> D["ProductionNotes (format long si besoin) et ClipOrders"]
    D --> E["Devis réel en USD et confirmation de production"]
    E --> F["ClipRun transactionnel : fiches de ressources → images de début/fin (si besoin) → vidéos des clips"]
    F --> G["Vérifications automatiques et alertes de revue"]
    G -->|Ajustements nécessaires| H["Reprises ciblées et changement de version"]
    H --> G
    G --> I["Export d'assemblage Cut et livraison"]
```

- Un projet possède une seule conversation Zai qui se poursuit de la discussion du plan jusqu'au montage final. Il n'existe pas d'assistants distincts pour l'« étape de création » et l'« étape de production ».
- Les vidéos autonomes, les vidéos de canevas, les spots publicitaires et les courts dramas en plusieurs épisodes reposent tous sur le même pipeline `ClipOrder` unifié ; les artefacts déjà utilisables ne sont pas générés à nouveau.
- L'ensemble du processus vous reste visible : ce que chaque étape a fait, ce qu'elle a coûté et ce qu'elle a produit sont consignés dans la conversation et dans l'espace de travail.

## 2. De la conversation au projet {#conversation-to-project}

Lorsque vous envoyez votre premier message sur la page d'accueil (avec ou sans images et fichiers de roman ou de scénario), la plateforme crée le projet et ouvre sa page. La création d'un projet n'entraîne aucun frais distinct ; discuter avec Zai pour planifier et générer des images, des vidéos et de l'audio puisent dans le même solde en USD selon l'utilisation réelle, tandis que l'analyse du texte source et la discussion du plan s'exécutent directement sans carte de confirmation multimédia.

Si vous fournissez un roman ou un scénario, Zai extrait les personnages, les lieux, les accessoires et le rythme des épisodes, et signale les lacunes ou contradictions évidentes qui pourraient dérouter les spectateurs afin que vous décidiez d'ajuster ou de tourner tel quel ; les retouches mineures ne bloquent pas l'avancement.

Après l'import d'un roman ou d'un scénario, Zai recommande également un style de projet adapté à l'histoire — Photoréaliste, Drame 3D ou Drame 2D. Photoréaliste est le choix par défaut ; vous pouvez le modifier dans les paramètres du projet.

## 3. Sources de contenu {#content-sources}

### 3.1 Roman {#source-novel}

Adapté aux adaptations de romans, aux vidéos récapitulatives de web-romans et aux projets nécessitant un découpage d'épisodes assisté par IA. Les textes sources longs génèrent d'abord des `ProductionNotes` structurées — identifiant les personnages et leurs alias, les tenues, les lieux et accessoires clés, les éléments annonciateurs et les limites d'épisodes — mises en cache par SHA-256 source avec reprise par blocs.

Recommandations :

- ne lancez pas dès la première fois la production sur tout un long roman ; validez d'abord le style sur un seul épisode ou quelques clips ;
- n'élargissez le périmètre de production qu'une fois les fiches de ressources des personnages confirmées.

### 3.2 Scénario finalisé {#source-screenplay}

Adapté aux projets disposant déjà de dialogues, d'une narration et de descriptions de scènes qui souhaitent préserver le manuscrit original autant que possible. Les principes sont les suivants :

- conserver les dialogues et la voix off aussi proches que possible du texte mot pour mot (avec vérification optionnelle des répliques `must_exact`) ;
- baser les personnages sur la distribution de l'auteur et sur le scénario ;
- les personnages secondaires et figurants ayant des répliques (par exemple « Invité A »), ainsi que les personnes non nommées qui apparaissent de façon répétée d'un clip à l'autre, sont enregistrés comme ressources de personnages ; les foules n'apparaissant qu'une seule fois sans répliques sont décrites uniquement dans le prompt visuel et ne sont pas transformées inutilement en ressources de personnages ;
- l'accent est mis sur la transformation du script en `ClipOrder` exécutables, non sur la réécriture de l'histoire.

### 3.3 Matériel produit {#source-product-material}

Adapté aux courtes vidéos promotionnelles, démonstrations produit et films de marque courts. Préparez :

- des photos de face, de côté, de détail et en situation d'utilisation du produit ;
- les arguments de vente clés, le public cible et les affirmations interdites ;
- les exigences visuelles de la marque, la durée cible et la plateforme de diffusion.

Les images de référence du produit sont enregistrées comme ressources `prop` partagées dans le projet. Établissez d'abord des images de référence stables du produit, puis générez des clips mis en situation via des `ClipOrder`.

## 4. Brief créatif et ClipOrders unifiés {#creative-plan}

Zai organise votre demande en brief créatif, ressources partagées, `ClipOrder` et playlists `Cut`, que vous pouvez demander à modifier à tout moment :

| Couche | Contenu |
| --- | --- |
| Brief créatif (`CreativeBrief`) | Intention, objectifs, public, plateforme, durée, ton, matériel source, exigences de marque, appel à l'action et contraintes strictes. Plusieurs intentions peuvent coexister plutôt que de s'exclure mutuellement |
| Ressources partagées (`ClipAsset`) | Quatre types fixes : `character`, `location`, `prop` (y compris les produits) et `audio`, accompagnés de notes optionnelles de style visuel à l'échelle du projet |
| Ordres de clip (`ClipOrder`) | Source de vérité unique pour la génération vidéo : un `prompt` de timeline référençant les ressources partagées via des marqueurs `@[key]`, une `route` d'exécution, ainsi que des champs optionnels `lines` et `source_spans` |
| Playlists d'assemblage (`Cut`) | Ordre des clips, coupes et pistes audio optionnelles ; les exports MP4, sous-titres et bundles modifiables ciblent toujours un `cut_id` |

### 4.1 Personnages et apparences {#characters-and-looks}

Un personnage peut avoir une ou plusieurs **apparences**. Plusieurs tenues d'un même personnage sont enregistrées en tant que ressources `character` distinctes reliées par le même `group` :

- la fiche de ressource de l'apparence principale sert d'ancre d'identité au personnage ; les apparences variantes partagent le même `group` afin de préserver la cohérence du visage et de la carrure ;
- chaque `ClipOrder` référence explicitement la ressource d'apparence exacte via `@[key]` dans son prompt afin que la tenue ne dérive jamais ;
- la mise à jour de la fiche de l'apparence principale marque comme obsolètes, par hachage de contenu, les fiches variantes dépendantes et les clips qui y font référence, et affiche d'abord le périmètre affecté.

### 4.2 De la source au prompt et rédaction en format long {#segment-grammar}

Les projets n'imposent aucun « mode narration », « mode drame » ni « mode publicité » préalable. Un même épisode ou une même vidéo peut librement combiner dialogues joués, narration, présentation produit et plans de montage :

- **`prompt` unique de timeline** : chaque `ClipOrder` contient un seul corps de prompt. Une fois toutes les ressources de référence prêtes, le compilateur traduit de façon déterministe les marqueurs `@[key]` dans la syntaxe d'emplacements native du modèle cible — **sans réécriture LLM par défaut** et **sans troncature silencieuse** (les prompts trop longs échouent d'emblée lors de la compilation ou du devis). Le prompt figé sur votre carte de confirmation est exactement celui envoyé au modèle vidéo ;
- **`lines` et `source_spans`** : `lines` sert strictement à l'export des sous-titres, à l'estimation de la durée parlée et à la vérification lors de la revue — jamais à être concaténé dans le prompt du modèle vidéo. `source_spans` enregistre les positions de caractères dans le texte source afin que les modifications de script ne mettent à jour que les clips concernés tout en préservant vos champs modifiés manuellement ;
- **Rédaction épisode par épisode** : les scripts longs sont rédigés épisode par épisode directement à partir du texte source complet de l'épisode, en passant par une validation déterministe bornée et une seule vérification sémantique indépendante avant l'enregistrement.

## 5. Voies d'exécution des clips {#video-production-routes}

Chaque `ClipOrder` déduit automatiquement sa `route` d'exécution (`auto`) à partir de ses emplacements d'entrée ou en définit une explicitement. Il ne s'agit jamais d'un réglage figé au niveau du projet : vous pouvez la changer à tout moment et combiner différentes voies au sein d'un même épisode.

### 5.1 Guidée par images de début/fin (`frames`) {#storyboard-image-route}

Génère ou utilise d'abord une image d'ouverture (et éventuellement une image de fermeture), puis guide le modèle vidéo à partir de ces images.

- La composition et la continuité de l'image d'ouverture sont les plus maîtrisables, et l'examen de l'image de début permet de repérer les problèmes très tôt ;
- Adaptée aux scènes de dialogue, aux cadrages produit précis, au contrôle d'ouverture des plans-séquences et aux clips exigeant une mise en place exacte.

### 5.2 Guidée par multi-références (`references`) {#reference-video-route}

Transmet directement des images de `ClipAsset` partagés (fiches de personnages, images de lieux, photos d'accessoires ou de produits) à un modèle vidéo multi-références, sans nécessiter d'image de début de storyboard.

- Moins d'étapes et ancrage plus direct sur l'identité du personnage ou du produit ;
- Composition moins contrôlable qu'avec la génération guidée par images de début/fin ;
- Dépend de la prise en charge multi-références du modèle ; le nombre et les types d'images autorisés varient selon le modèle.

Adaptée aux présentations produit et aux clips où la cohérence d'identité prime avec des exigences de composition modérées.

### 5.3 Texte vers vidéo (`t2v`) {#text-to-video-route}

Génère la vidéo directement à partir du `prompt` du clip sans emplacements d'image — adaptée aux plans d'ensemble d'ambiance, aux transitions ou aux scènes sans apparence fixe de personnage ou de produit.

## 6. Audio et finition du Cut {#voice-and-audio}

- **Dialogues** : les voix sont générées directement par les modèles vidéo compatibles avec l'audio.
- **Narration** : choisissez le doublage en post-production (par défaut) ou la voix off TTS intégrée (avec réglages de modèle, voix et vitesse) dans **Paramètres du projet**.
- **BGM / SFX / Foley / Chansons** : générez de la musique de fond, des effets sonores d'ambiance, des bruitages d'action et des chansons avec paroles directement dans le chat ou sur le canevas.
- **Finition du Cut** : les playlists `Cut` prennent en charge les coupes, les transitions, le mixage audio multipiste (avec atténuation automatique sous la voix) et l'alignement des sous-titres basé sur l'ASR, repris dans les exports MP4 et bundles Jianying.

## 7. Démarrer et exécuter la production {#production-stages}

### 7.1 Devis réel en USD et confirmation de production {#production-start}

Une fois le plan et les `ClipOrder` prêts, Zai récupère la tarification en direct et présente un devis réel en USD détaillant le nombre de clips, la durée vidéo, les fiches/images de ressources, le total exact en USD et le solde actuel. Après votre approbation, une seule transaction en base enregistre votre autorisation, crée un `ClipRun`, met en file les tâches avec leurs dépendances DAG et réserve le montant par tâche avant que la production ne se déroule automatiquement.

Vous pouvez ne lancer qu'une partie du travail — par exemple « tourne d'abord l'épisode 1 », « ne tourne que les deux premiers clips » ou « génère d'abord uniquement les fiches de ressources ». Le devis ne couvre que ce périmètre ; une fois terminé, vous pouvez demander à Zai de poursuivre avec la suite.

### 7.2 Exécutions de production, clips et Cuts {#batches-and-episodes}

- Une **exécution de production (`ClipRun`)** est l'unité d'exécution et de contrôle : chaque démarrage approuvé crée un `ClipRun` dont les fiches et images prérequises sont orchestrées par un DAG de file d'attente. Vous pouvez mettre en pause, reprendre ou annuler à tout moment : la reprise poursuit les tâches restantes sans double facturation, et l'annulation stoppe uniquement les tâches non soumises tout en libérant leurs réservations.
- Un **ordre de clip (`ClipOrder`)** est la plus petite unité de production et de reprise.
- Un **`Cut`** est l'unité d'assemblage et de livraison : les épisodes ou vidéos complètes sont ordonnés dans un `Cut`. L'export en MP4, sous-titres et bundles modifiables cible toujours un `cut_id` ; s'il manque un clip, la plateforme liste explicitement les clips manquants et demande confirmation au lieu d'omettre silencieusement des segments.

Dans l'espace de travail, vous pouvez suivre la progression sur le script (y compris la comparaison avec le texte source), les ressources et la timeline des clips, changer de version de prise et exporter les vidéos d'épisodes.

## 8. Statut des artefacts {#artifact-currency}

La plateforme détermine la fraîcheur d'un artefact strictement à partir des **hachages de spécifications (`spec_hash`)** et des **hachages de contenu des matériaux (`materials`, incluant les empreintes SHA-256 des images de référence et des dernières images en amont — jamais les dates de modification des fichiers)** :

- **Prêt (à jour)** : cohérent avec la spécification actuelle du clip, les matériaux de référence et la prise sélectionnée ;
- **Obsolète** : l'artefact peut encore être prévisualisé et exporté, mais des prompts ou ressources de référence liés ont changé depuis sa génération ;
- **Manquant** : aucun artefact utilisable n'existe encore et il doit être généré ;
- **Bloqué** : les vérifications automatiques ont échoué ou un blocage non résolu empêche son utilisation ; la plateforme ne le traite pas comme manquant et ne paie pas automatiquement pour le régénérer.

Par défaut, lancer la production comble uniquement les éléments manquants ; les sorties à jour et obsolètes sont conservées. Après modification d'un prompt, d'une fiche de personnage ou du script, l'interface signale les clips obsolètes concernés ; pour actualiser un clip, demandez à Zai de le reprendre dans la conversation — la plateforme ne facture jamais automatiquement de reprises. Aucune sortie présentant un échec de vérification `Blocker` n'est considérée comme utilisable.

## 9. Vérifications automatiques et reprises ciblées {#checks-and-repair}

À chaque écriture d'un artefact multimédia, la plateforme exécute des vérifications objectives sans modèle. Chaque verdict est **réussi**, **échoué** ou **ignoré** (par exemple lorsqu'aucune image d'ancrage n'est déclarée) ; une vérification ignorée n'est jamais présentée comme une réussite :

| Vérification | Niveau | Description |
| --- | --- | --- |
| Intégrité du média | Blocker | Les pistes du conteneur ou la durée ne correspondent pas à la requête |
| Images noires | Blocker | Les images entièrement noires représentent une part trop importante |
| Ancrage de l'image d'ouverture | Blocker | La première image de la vidéo est essentiellement sans rapport avec l'image d'ouverture transmise au fournisseur |
| Silence | Avertissement | La majeure partie de l'audio est silencieuse |

Seul un échec avéré au niveau `Blocker` rend un artefact inutilisable. Une revue visuelle asynchrone s'exécute séparément sous forme d'alertes non intrusives, sans consommer de créneaux vidéo ni déclencher de reprises payantes automatiques.

Pour ajuster un clip qui ne vous convient pas, indiquez à Zai quel clip modifier et de quelle façon, ou lancez une reprise ciblée (**Reprendre**). Chaque reprise affiche d'abord un devis et un récapitulatif explicites, puis produit une nouvelle version de prise que vous pouvez comparer et sélectionner sur la timeline des clips. Votre version sélectionnée est protégée par un compteur de séquence monotone afin que d'anciennes tâches encore en cours n'écrasent jamais votre choix.

## 10. Points de confirmation {#review-gates}

Zai avance automatiquement par défaut et ne s'arrête pour vous demander confirmation que dans deux types de situations :

| Situation | Exemples |
| --- | --- |
| Dépenser de l'argent ou consommer des ressources de manière irréversible | Devis de production, devis de reprise ciblée, étapes dépassant une autorisation approuvée, annulation de production |
| Écraser un travail déjà effectué | Écraser un fichier source existant, réécrire un brief ou un `ClipOrder` que vous avez modifié manuellement, remplacer un style visuel ou une définition de ressource existants |

Les actions comme l'analyse du texte source, l'organisation des ressources partagées, la rédaction initiale des `ClipOrder` et la mise à jour du titre et du synopsis s'exécutent directement, et Zai vous prévient lorsqu'elles sont terminées. La confirmation s'effectue sur place au-dessus du champ de saisie, et toute confirmation impliquant une dépense affiche toujours le montant exact en USD ; si vous envoyez un nouveau message pendant qu'une carte de confirmation est affichée, l'ancienne carte est annulée et Zai repart sur votre nouvelle demande.

## 11. Bonnes pratiques de cohérence {#consistency-practices}

### Personnages {#consistency-characters}

- Gardez constants l'âge, la coiffure, la carrure et les descriptions vestimentaires principales ;
- Donnez aux différents personnages principaux des traits clairement distinctifs ;
- Lorsque l'histoire exige un changement de costume, enregistrez une ressource d'apparence variante dans le même `group` et référencez explicitement son `@[key]` dans le prompt du `ClipOrder` plutôt que de décrire des changements de tenue à la volée.

### Scènes {#consistency-scenes}

- Créez des ressources `location` partagées pour les scènes importantes, en fixant la disposition spatiale et le mobilier principal ;
- Dans un même passage de l'histoire, évitez les changements fréquents et inutiles d'éclairage et de moment de la journée.

### Accessoires et produits {#consistency-props}

- Créez des ressources `prop` partagées pour les objets clés de l'histoire ;
- Pour les produits, privilégiez de vraies photos sous plusieurs angles ;
- Ne laissez pas le modèle inventer seul des textes importants, des logos ou la structure ;
- Lorsque vous constatez une dérive des détails, lancez une reprise ciblée sur le clip concerné plutôt que de tenter de la masquer dans les clips suivants.

## 12. Maîtriser les reprises {#cost-control-practices}

- Tournez d'abord quelques clips pour valider le style, puis élargissez le périmètre ;
- Générez d'abord les fiches de ressources (`images_only`) pour valider les personnages et les lieux avant de lancer la production vidéo en volume ;
- Si un seul clip pose problème, ne reprenez que ce clip plutôt que de relancer tout l'épisode ;
- Sélectionnez rapidement votre version de prise préférée sur la timeline afin d'éviter toute ambiguïté lors de l'export.

## 13. Définition de terminé {#definition-of-done}

Un épisode ou une courte vidéo n'est considéré comme terminé que lorsqu'il remplit au moins les conditions suivantes :

- le brief créatif, la comparaison avec les sources et les `ClipOrder` sont confirmés ;
- les fiches de ressources et les apparences des personnages principaux sont confirmées ;
- aucun clip ne présente d'échec de vérification au niveau `Blocker` ;
- les personnages et les produits ne présentent aucune dérive d'identité évidente, et les clips s'enchaînent naturellement ;
- la narration et les sous-titres ont été relus ;
- la vidéo finale exportée depuis le `Cut` se lit et se télécharge normalement.
