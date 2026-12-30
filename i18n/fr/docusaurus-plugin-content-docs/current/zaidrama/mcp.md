---
id: mcp
title: MCP pour Claude Code et Codex
description: Connectez Claude Code, Codex et d'autres agents IA compatibles à ZaiDrama via Streamable HTTP MCP pour générer des images, des vidéos et des productions complètes au paiement à l'usage.
sidebar_position: 6
update_docs: engine-b
---

# MCP pour Claude Code et Codex {#mcp}

ZaiDrama ([zaidrama.com](https://zaidrama.com/)) propose un point de terminaison **Streamable HTTP MCP** natif (`https://zaidrama.com/mcp/`) permettant à **Claude Code**, **Codex** et aux autres clients MCP d'exécuter directement la génération d'images et de vidéos IA au paiement à l'usage, l'envoi d'images de référence et les flux de production de courts métrages ou de publicités. Consultez [skill.md](https://zaidrama.com/skill.md) pour le schéma complet des outils et [llms.txt](https://zaidrama.com/llms.txt) pour la présentation du produit et les tarifs en direct.

## 1. Ce que vous pouvez faire {#overview}

Avec ZaiDrama MCP sur un seul solde en USD et sans abonnement mensuel, votre assistant IA peut :

- **Générer des images et des vidéos autonomes** : estimer le coût (`zai_media_quote`), générer des visuels ou des clips vidéo avec les meilleurs modèles (`zai_media_generate`), attendre la fin du traitement et récupérer les liens d'aperçu et de téléchargement ;
- **Utiliser des images de référence** : importer des fichiers locaux pour la génération image-à-image, image-à-vidéo ou vidéo multi-références ;
- **Piloter une production structurée de séries courtes ou de publicités (ClipOrder)** : créer des projets, écrire le texte source, gérer les ressources partagées `ClipAsset` (`zai_clip_asset_upsert`) et les `ClipOrder` (`zai_clip_edit`), obtenir un devis réel puis lancer la production après confirmation (`zai_clip_start`), et assembler/exporter les `Cut` (`zai_cut_edit` / `zai_cut_export`).

## 2. Jetons d'accès personnels et portées {#access-tokens}

Créez un jeton d'accès personnel dans ZaiDrama sous **Settings -> Access Tokens** (format : `zdr-...` ; la valeur complète n'est affichée qu'une seule fois à la création ou à la rotation) et transmettez-le dans l'en-tête `Authorization` :

```http
Authorization: Bearer zdr-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Les portées sont verrouillées au moindre privilège dès la création (la rotation ou le renommage n'étend jamais les droits) :

| Scope | Description | Facturable |
| --- | --- | --- |
| `account:read` | Vérifier la connexion et le schéma (`zai_connection`), lire le solde USD et les modèles disponibles (`zai_account`) | Non |
| `projects:read` | Lister les projets, lire les textes sources, le brief créatif, les ClipAssets partagés, les ClipOrders, les Cuts et l'état des lots (`zai_clip_read`) | Non |
| `projects:write` | Créer des projets, écrire les sources, modifier le brief, enregistrer les ClipAssets (`zai_clip_asset_upsert`), éditer les ClipOrders (`zai_clip_edit`) et éditer/exporter les Cuts (`zai_cut_edit`, `zai_cut_export`) | Non |
| `media:read` | Estimer le prix des images/vidéos (`zai_media_quote`), attendre les tâches et récupérer les aperçus | Non |
| `media:upload` | Envoyer des images de référence locales vers `POST https://zaidrama.com/api/v1/creative-canvases/media` | Non |
| `media:generate` | Générer des images ou vidéos autonomes (`zai_media_generate`) et annuler les tâches en file d'attente | Oui |
| `projects:produce` | Demander un devis, lancer, retourner une prise, mettre en pause, reprendre ou annuler un lot ClipOrder (`zai_clip_start`) après validation du devis | Oui |

## 3. Connexion depuis Claude Code {#claude-code}

Exécutez la commande suivante pour enregistrer ZaiDrama en tant que serveur HTTP MCP dans Claude Code :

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

Vous pouvez également télécharger le pack préconfiguré dans **Settings -> Access Tokens**, ou configurer `.mcp.json` manuellement :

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

Tous les appels d'écriture et les opérations facturables exigent une clé d'idempotence `client_request_id` générée par le client ; réutilisez la même clé lors d'une nouvelle tentative afin d'éviter toute double facturation :

1. **Vérifier le compte et les modèles** : appelez `zai_connection` puis `zai_account` pour vérifier les portées, le solde USD et les modèles disponibles.
2. **Génération autonome d'image ou de vidéo** : appelez `zai_media_quote` pour estimer le coût, puis `zai_media_generate`, suivi de `zai_media_wait` et `zai_media_preview`.
3. **Production complète (ClipOrder)** : enchaînez `zai_project_create` → `zai_source_write` → `zai_clip_asset_upsert` / `zai_clip_edit` → `zai_clip_start` (`quote_only=true` pour obtenir le devis réel et `quote_id`), puis relancez `zai_clip_start` avec `quote_id` et un nouveau `client_request_id` après confirmation, suivez l'avancement via `zai_clip_read`, et assemblez/exportez avec `zai_cut_edit` et `zai_cut_export`.

## 6. Facturation, collaboration d'équipe et modèles {#billing-and-models}

- **Paiement à l'usage** : tous les appels MCP de génération d'image, de vidéo et de production ClipOrder sont débités à l'usage sur votre solde USD, sans abonnement obligatoire. Voir [Modèles et capacités](./models.md).
- **Modèles sans restriction optionnels** : les modèles standards sont actifs par défaut. Les comptes adultes éligibles (18+) peuvent contacter l'assistance en ligne pour activer les modèles d'image et de vidéo sans restriction (Uncensored) et choisir une politique par projet ou par canevas (`off`, `on_demand` ou `prefer_uncensored`), avec devis préalable et confirmation explicite.
- **Collaboration d'équipe et studio** : les applications web et bureau incluent également le [Creative Canvas](./canvas.md) collaboratif en temps réel (liens d'invitation par rôle, portefeuille partagé d'équipe et plafonds par membre) ainsi que les [Workflows créatifs](./workflows.md).
