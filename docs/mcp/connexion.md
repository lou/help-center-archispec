---
sidebar_position: 1
title: Connexion
---

# Connecter ChatGPT ou Claude à Archispec

Le serveur **MCP** (Model Context Protocol) d’Archispec permet à un assistant IA d’agir sur votre compte : consulter vos projets et créer des produits depuis le chat, avec votre accord.

Page produit : [archispec.fr/mcp](https://archispec.fr/mcp).

## Prérequis

- Un [compte Archispec](https://archispec.fr) vérifié, rattaché à une agence
- ChatGPT (connecteur MCP personnalisé) ou Claude.ai / Claude Desktop
- L’URL du serveur MCP : `https://archispec.fr/mcp`

## Connecter ChatGPT

1. Ouvrez les réglages **Connectors** / **MCP** de ChatGPT
2. Ajoutez un serveur distant avec l’URL `https://archispec.fr/mcp`
3. Suivez la connexion OAuth : connexion Archispec, puis page d’autorisation
4. Dans un nouveau chat, activez le connecteur Archispec et demandez par exemple de lister vos projets

## Connecter Claude

1. Dans Claude.ai ou Claude Desktop, ajoutez un connecteur MCP personnalisé
2. Indiquez la même URL : `https://archispec.fr/mcp`
3. Autorisez l’accès sur Archispec (connexion + consentement)
4. Testez avec une question simple (« liste mes projets Archispec »)

## Autorisations

Lors de la première connexion, Archispec affiche les permissions demandées (compte, consultation, création de produits, rester connecté). Vous pouvez **Autoriser** ou **Refuser**.

L’assistant n’agit que dans votre agence, avec votre compte.

## Révoquer l’accès

Si vous devez couper le connecteur :

1. Désactivez ou supprimez le serveur MCP dans ChatGPT / Claude
2. Au prochain branchement, Archispec redemandera le consentement si le consentement précédent a été retiré côté serveur

En cas de doute, contactez le support Archispec.

## Problèmes fréquents

### La page d’autorisation ne s’affiche pas

Vous avez peut‑être déjà donné votre accord. Déconnectez le connecteur dans l’assistant, puis reconnectez‑vous pour repasser par le consentement.

### L’assistant ne voit pas les tools

Rechargez le connecteur (nouveau chat, ou reconnexion MCP). L’URL doit être exactement `https://archispec.fr/mcp` en HTTPS.

### Suite

Une fois connecté, voir [Utilisation](/mcp/utilisation).
