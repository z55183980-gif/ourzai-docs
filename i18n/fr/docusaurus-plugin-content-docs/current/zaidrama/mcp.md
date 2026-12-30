---
id: mcp
title: MCP pour Claude Code et Codex
description: Connectez Claude Code, Codex et d'autres agents de codage IA compatibles à ZaiDrama via Streamable HTTP MCP pour la génération d'images, la génération de vidéos et la production audiovisuelle au paiement à l'usage.
sidebar_position: 6
update_docs: engine-b
---

# MCP pour Claude Code et Codex {#mcp}

ZaiDrama ([zaidrama.com](https://zaidrama.com/)) fournit un point de terminaison **Streamable HTTP MCP** natif (`https://zaidrama.com/mcp/`) permettant à **Claude Code**, **Codex** et aux autres clients MCP d'exécuter directement la génération d'images IA, la génération de vidéos IA, le téléversement de références et les flux structurés de production de courts dramas ou de publicités au paiement à l'usage. Consultez [skill.md](https://zaidrama.com/skill.md) pour le schéma en direct des outils et [llms.txt](https://zaidrama.com/llms.txt) pour la présentation du produit et les tarifs en direct au paiement à l'usage.

## 1. Ce que vous pouvez faire {#overview}

Avec ZaiDrama MCP sur un solde USD unique sans abonnement mensuel, votre assistant IA peut :

- **Générer des images et des vidéos autonomes** : estimer les coûts (`zai_media_quote`), générer des images ou des clips vidéo avec des modèles de pointe (`zai_media_generate`), attendre la fin du traitement et récupérer les liens d'aperçu et de téléchargement ;
- **Utiliser des images de référence** : téléverser des ressources de référence locales pour la génération image vers image, image vers vidéo ou vidéo multi-références ;
- **Exécuter des pipelines structurés de courts dramas et de publicités (ClipOrder)** : créer des projets, écrire le texte source d'un roman, d'un scénario ou d'un brief, gérer les `ClipAsset` partagés (`zai_clip_asset_upsert`) et les `ClipOrder` (`zai_clip_edit`), demander un devis réel préalable et lancer la production après confirmation (`zai_clip_start`), puis assembler et exporter des `Cut` (`zai_cut_edit` / `zai_cut_export`).

## 2. Jetons d'accès personnels et portées {#access-tokens}

Créez un jeton d'accès personnel dans ZaiDrama sous **Paramètres → Jetons d'accès** (format : `zdr-...` ; la valeur complète en clair n'est affichée qu'une seule fois à la création ou à la rotation) et envoyez-le dans l'en-tête `Authorization` :

```http
Authorization: Bearer zdr-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Les portées des jetons sont verrouillées au moindre privilège lors de leur création (la rotation ou le renommage n'étend jamais les portées) :

| Portée | Description | Facturable |
| --- | --- | --- |
| `account:read` | Vérifier la connectivité et l'empreinte du schéma (`zai_connection`), consulter le solde USD et les modèles disponibles (`zai_account`) | Non |
| `projects:read` | Lister les projets, lire le texte source, le brief créatif, les `ClipAsset` partagés, les `ClipOrder`, les `Cut` et l'état des exécutions (`zai_clip_read`) | Non |
| `projects:write` | Créer des projets, écrire le texte source, mettre à jour les briefs, créer/mettre à jour les `ClipAsset` partagés (`zai_clip_asset_upsert`), éditer les `ClipOrder` (`zai_clip_edit`) et éditer ou exporter les playlists `Cut` (`zai_cut_edit`, `zai_cut_export`) | Non |
| `media:read` | Estimer le prix des images/vidéos autonomes (`zai_media_quote`), attendre les tâches et récupérer les URL d'aperçu | Non |
| `media:upload` | Téléverser des images de référence locales vers `POST https://zaidrama.com/api/v1/creative-canvases/media` | Non |
| `media:generate` | Générer des images ou des vidéos autonomes (`zai_media_generate`) et annuler les tâches en file d'attente | Oui |
| `projects:produce` | Demander un devis, lancer, reprendre, mettre en pause, reprendre ou annuler des exécutions `ClipOrder` (`zai_clip_start`) après confirmation du devis par l'utilisateur | Oui |

## 3. Connexion depuis Claude Code {#claude-code}

Exécutez la commande suivante pour enregistrer ZaiDrama comme serveur HTTP MCP au niveau utilisateur dans Claude Code :

```bash
claude mcp add --transport http --scope user zaidrama "https://zaidrama.com/mcp/" \
  --header "Authorization: Bearer <YOUR_TOKEN>"
```

## 4. Connexion depuis Codex {#codex}

Définissez `ZAIDRAMA_MCP_API_KEY` avec votre jeton `zdr-...`, puis ajoutez ZaiDrama dans `~/.codex/config.toml` (`%USERPROFILE%\.codex\config.toml` sous Windows) :

```toml
[mcp_servers.zaidrama]
url = "https://zaidrama.com/mcp/"
bearer_token_env_var = "ZAIDRAMA_MCP_API_KEY"
tool_timeout_sec = 600
```

Vous pouvez également télécharger le pack de plugin préconfiguré depuis **Paramètres → Jetons d'accès**, ou configurer `.mcp.json` manuellement :

```json
{
  "mcpServers": {
    "zaidrama": {
      "url": "https://zaidrama.com/mcp/",
      "bearer_token_env_var": "ZAIDRAMA_MCP_API_KEY",
      "tool_timeout_sec": 600
    }
  }
}
```

## 5. Outils MCP principaux et flux de travail {#tools}

Tous les appels d'écriture et facturables exigent une clé d'idempotence générée par l'appelant (`client_request_id`) ; réutilisez la même clé lors des nouvelles tentatives afin d'éviter toute double facturation :

1. **Vérifier le compte et les modèles** : appelez `zai_connection` et `zai_account` pour confirmer les portées, le solde USD et les modèles image/vidéo ouverts.
2. **Génération autonome d'image ou de vidéo** : appelez `zai_media_quote` pour estimer le coût, puis `zai_media_generate`, suivi de `zai_media_wait` et `zai_media_preview` pour récupérer la ressource finale.
3. **Production complète de court drama ou de publicité (ClipOrder)** : exécutez `zai_project_create` → `zai_source_write` → `zai_clip_asset_upsert` / `zai_clip_edit` → `zai_clip_start` (`quote_only=true` pour obtenir un devis réel en USD et un `quote_id`) ; après approbation explicite de l'utilisateur, rappelez `zai_clip_start` avec `quote_id` et un nouveau `client_request_id`, suivez l'avancement via `zai_clip_read`, puis assemblez et exportez avec `zai_cut_edit` et `zai_cut_export`.

## 6. Facturation, collaboration d'équipe et limites des modèles {#billing-and-models}

- **Facturation au paiement à l'usage** : toutes les générations d'images, générations de vidéos et exécutions de production `ClipOrder` via MCP puisent dans votre solde USD à l'usage, sans abonnement obligatoire. Voir [Modèles et capacités](./models.md).
- **Modèles sans restriction optionnels** : les modèles standards sont utilisés par défaut. Les comptes adultes éligibles (18+) peuvent contacter l'assistance en ligne pour activer les modèles d'image et de vidéo sans restriction, puis choisir une politique par projet ou par canevas (`off`, `on_demand` ou `prefer_uncensored`), avec devis préalables et demandes de confirmation.
- **Collaboration d'équipe et espace studio** : sur le web et les applications de bureau, ZaiDrama propose également le [Canevas créatif](./canvas.md) multijoueur (liens d'invitation d'équipe par rôle, portefeuilles partagés d'équipe et plafonds par membre) aux côtés du [Flux de travail créatif](./workflows.md) complet.
