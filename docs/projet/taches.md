---
sidebar_position: 8.5
title: Tâches
---

# Tâches

Les **tâches** vous aident à suivre le travail de l’équipe : relances fournisseurs, validations internes, points client, checklists de chantier. Elles sont partagées au niveau de l’**agence**, avec un filtre possible par projet.

:::info Différence avec le Planning
Le [Planning](/projet/planning) est un calendrier de prestations (dates, phases, dépendances, partage client). Les **tâches** sont une to-do collaborative (assignés, statut, checklist, commentaires) — pas un Gantt.
:::

## Accéder aux tâches

Deux entrées :

1. **Barre latérale** → **Tâches** — vue de toute l’agence
2. **Onglet Tâches** d’un projet — limité à ce projet

Un **point rouge** sur l’icône Tâches indique que vous avez des tâches **en retard** qui vous sont assignées.

L’onglet **Tâches** d’un projet se masque si l’option **Tâches** est désactivée dans les paramètres du projet. La description de l’option : « Affiche l'onglet Tâches pour suivre les actions de l'équipe sur ce projet. »

## Créer une tâche

1. Cliquez sur **Nouvelle tâche**
2. Renseignez le **titre** (obligatoire)
3. Optionnel : **description**, **échéance**, **projet**, **assignés**
4. Cliquez sur **Créer la tâche**

Vous êtes assigné par défaut. Depuis un projet, la tâche est rattachée à ce projet. Elle s’ouvre ensuite dans un panneau latéral pour compléter la checklist et les commentaires.

## Lire la liste

Les tâches actives sont regroupées par urgence :

| Groupe | Signification |
|--------|----------------|
| **Bloquées** | Statut bloqué |
| **En retard** | Échéance passée |
| **Aujourd’hui** | Échéance du jour |
| **Cette semaine** | Échéance avant la fin de semaine |
| **Plus tard** | Échéance ultérieure |
| **Sans date** | Pas d’échéance |
| **Terminées** | Statut terminé |

Les tâches terminées n’apparaissent que si le filtre **Statut** est sur **Terminées** ou **Toutes**. **Voir plus** charge la suite de la liste.

## Filtrer

En haut de la liste :

| Filtre | Effet |
|--------|--------|
| **Assignées à** | Une ou plusieurs personnes. Par défaut : **Moi**. **Personne** pour les tâches sans assigné. Videz la sélection pour voir **Tous**. |
| **Statut** | **Actives** par défaut, **Toutes**, ou un statut : **À faire**, **En cours**, **Bloquées**, **Terminées** |
| **Projet** | Un ou plusieurs projets. Vide : **Tous les projets**. Ce filtre n’apparaît pas dans l’onglet d’un projet. |

Si aucun résultat ne correspond, un message propose de **réinitialiser les filtres**.

## Modifier depuis la liste

Sans ouvrir le détail, vous pouvez changer :

- le **statut**
- l’**échéance**
- les **assignés**

Cliquez sur le titre (ou la ligne) pour ouvrir le panneau de détail.

## Panneau de détail

Dans le panneau :

- **Titre** et **description**
- **Statut**, **échéance**, **projet**, **assignés**
- **Checklist** — ajoutez des points ; laissez un point vide pour le supprimer
- **Commentaires** — vous pouvez **mentionner** un collègue avec `@`
- **Historique** — qui a modifié quoi

Les modifications sont enregistrées au fil de l’eau (sortie de champ ou action explicite selon le contrôle).

## Statuts

| Statut | Usage typique |
|--------|----------------|
| **À faire** | Pas encore commencé |
| **En cours** | En traitement |
| **Bloquée** | En attente d’un tiers ou d’une info |
| **Terminée** | Terminé |

## Notifications

Deux types liés aux tâches (activables dans les [préférences de notification](/projet/notifications)) :

- **Assignation de tâches** — quelqu’un vous assigne une tâche
- **Tâches en retard** — résumé des tâches en retard (inclus dans le digest matinal avec validations / achats)

Une mention `@` dans un commentaire de tâche vous notifie aussi.

## Bonnes pratiques

- Assignez au moins une personne pour que le point rouge et les rappels « en retard » soient utiles
- Utilisez **Bloquée** plutôt que de laisser une tâche **En cours** sans avance
- Préférez une checklist courte à une longue description pour les actions concrètes
- En début de journée, ouvrez **Tâches** : la liste part de vos assignations, et le groupe **En retard** est en tête

## Articles liés

- [Notifications](/projet/notifications)
- [Planning](/projet/planning)
- [Navigation et projets](/projet/navigation)
- [Achats et suivi](/produits/achats-et-suivi)
