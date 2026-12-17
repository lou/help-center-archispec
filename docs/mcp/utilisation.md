---
sidebar_position: 2
title: Utilisation
---

# Utiliser Archispec depuis le chat

Après [connexion](/mcp/connexion), vous parlez à ChatGPT ou Claude comme d’habitude. L’assistant appelle Archispec quand c’est pertinent.

## Exemples de demandes

- « Liste mes projets Archispec »
- « Importe ce produit : [URL fournisseur] dans le projet X, zone Salon »
- « Crée ce fauteuil dans deux zones : Salon × 2, Chambre × 1 »
- « Importe ce CSV de produits dans le projet Y » (après mapping des colonnes)

## Ce qui est possible

| Action | Détail |
|--------|--------|
| Consulter | Projets, produits, zones, lots, tâches, prestations, validations, achats |
| Créer un produit | Projet ou catalogue agence, placements zone × quantité, lot, fournisseur, images |
| Import tableau | Jusqu’à 50 lignes par lot ; l’assistant mappe les colonnes vers le modèle Archispec |
| Extraire une URL | Quand la page fournisseur est accessible ; sinon compléter à la main dans le chat |

Les créations sont tracées dans l’historique produit avec la source **Assistant IA**.

## Confirmation avant création

Par défaut, l’assistant peut vous montrer un récapitulatif avant d’enregistrer. Vous validez dans le chat, puis il confirme la création.

Vous pouvez demander de ne plus demander la confirmation à chaque fois (préférence MCP) — et de la réactiver plus tard.

## Images

L’assistant envoie d’abord les URLs d’images du fournisseur. Si le site bloque le téléchargement serveur, il peut renvoyer la photo depuis le chat (fichier). Préférez toujours la plus haute définition disponible.

Certains sites (Cloudflare, anti‑bot) empêchent l’extraction automatique de la fiche HTML : titre et prix peuvent alors être complétés dans la conversation.

## Choix projet / zone / lot

Quand l’assistant propose un projet ou une zone, les libellés sont de simples options à sélectionner — pas des liens qui ouvrent Archispec. Les liens utiles apparaissent après création (ouvrir la fiche produit).

## Limites

- Import batch : **50 produits** maximum par appel (plusieurs lots possibles à la suite)
- L’assistant reste limité aux droits de votre compte Archispec
- Pas de contournement des protections anti‑bot des sites fournisseurs

## Aller plus loin

- Page produit : [archispec.fr/mcp](https://archispec.fr/mcp)
- [Connexion ChatGPT / Claude](/mcp/connexion)
