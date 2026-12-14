---
sidebar_position: 8
title: Planning
---

# Planning

Le **Planning** affiche vos [prestations](/produits/prestations) sur un calendrier type Gantt : dates, durées, dépendances, lots et échéances de validation. Vous pilotez le chantier au même endroit que vos produits.

:::tip
Pour une to-do d’équipe (assignés, checklist, commentaires), utilisez plutôt [Tâches](/projet/taches) — ce n’est pas le même outil que le Planning.
:::

## Accéder au planning

1. Ouvrez votre projet
2. Cliquez sur l’onglet **Planning**

:::info
Le planning s’active **par projet**. À la création du projet, ou dans **Paramètres** → **Modifier**, activez l’option **Planning**. Si l’onglet n’apparaît pas, vérifiez que le planning est activé pour ce projet.
:::

## Activer le planning sur un projet

1. Ouvrez les **Paramètres** du projet
2. Cliquez sur **Modifier**
3. Activez l’option **Planning**
4. Enregistrez

Désactiver le planning masque l’onglet et désactive aussi le partage client du planning.

Pour partager le calendrier avec le client, activez ensuite le partage **Espace client** dans l’onglet **Planning**, et marquez les prestations visibles. Voir [Partager le planning avec le client](#partager-le-planning-avec-le-client).

## Ajouter des prestations au planning

Deux façons d’alimenter la timeline :

### Depuis le planning

1. Dans l’onglet **Planning**, cliquez sur **Créer une prestation**
2. Renseignez l’**intitulé** (ou un lot), les **dates**, la **durée**, la **phase** et les **dépendances** si besoin
3. Validez

### Depuis une prestation existante

1. Ouvrez une [prestation](/produits/prestations) (liste **Produits**, **Budget** ou planning)
2. Activez **Visible sur le planning**
3. Dans l’onglet **Planning** de la fiche, cliquez sur **Ajouter une période**
4. Indiquez la date de début, la durée et, optionnellement, un **nom de période** (ex. « RDC »)

Une même prestation peut avoir plusieurs périodes sur la timeline.

## Phases

Les **phases** regroupent les prestations d’une même étape du projet (Études, Consultation, Travaux, Réception, ou libellés personnalisés).

### Créer une phase

1. Dans l’onglet **Planning**, ouvrez le panneau latéral ou le formulaire d’une prestation
2. Cliquez sur **Créer une phase**
3. Saisissez le **nom** et choisissez une **couleur**
4. Validez

Les phases apparaissent comme des bandes colorées au-dessus des prestations associées. Vous pouvez replier ou déplier chaque phase pour alléger la vue.

### Modifier ou supprimer une phase

1. Ouvrez la phase depuis le formulaire ou le panneau latéral
2. Modifiez le nom ou la couleur, ou supprimez la phase

La suppression d’une phase ne supprime pas les prestations : elles ne sont plus groupées.

## Lire le planning

Chaque ligne représente une prestation (ou une de ses périodes), avec :

- Sa période (date de début → date de fin)
- Son **lot** éventuel (les articles d’un même lot peuvent être repliés / dépliés)
- Sa phase éventuelle
- Ses dépendances (flèches entre les prestations)

Vous pouvez basculer entre :

- **Vue Jour** pour un pilotage très détaillé
- **Vue Semaine** pour le suivi courant
- **Vue Mois** pour une vision plus globale

Masquez ou affichez la **liste des prestations** à gauche pour gagner de la place sur la timeline.

## Filtrer le planning

Utilisez **Filtres** pour n’afficher qu’une partie du calendrier :

- **Lots** — un ou plusieurs lots (y compris sans lot)
- **Entreprises** — intervenants dérivés des lots présents sur le planning

Si aucun résultat ne correspond, **réinitialisez les filtres** pour réafficher le planning.

## Naviguer rapidement

- Cliquez sur le **nom d’une prestation** pour aller directement à sa date de début
- Cliquez sur le libellé d’une **phase** pour vous positionner au début de celle-ci
- Le planning se positionne automatiquement autour de la date du jour au chargement

## Réorganiser les prestations

Dans la liste latérale, faites glisser une prestation verticalement pour modifier son ordre d’affichage.

## Éditer une prestation

1. Cliquez sur le **bloc** d’une prestation ou sur une entrée de la liste pour ouvrir le panneau d’édition
2. Modifiez les champs souhaités :
   - Intitulé
   - Date de début et durée (ou périodes)
   - Phase
   - Dépendances
   - Visibilité client / visibilité sur le planning

Vous pouvez aussi ouvrir un [lot](/projet/gestion-lots) depuis le planning pour ajuster son intervenant ou son enveloppe.

## Gérer les dépendances

Une prestation peut dépendre de **plusieurs** prestations précédentes :

1. Dans le panneau d’édition, section **Liée à**, sélectionnez les prestations qui précèdent celle-ci
2. Des flèches apparaissent entre les prestations pour visualiser les relations
3. Cliquez sur le titre d’une prestation liée pour la retrouver rapidement sur la timeline

Si vous déplacez une prestation parente, les prestations dépendantes suivent automatiquement.

Vous pouvez aussi créer un lien directement depuis la timeline via la poignée de liaison.

## Partager le planning avec le client

1. Dans l’onglet **Planning**, ouvrez le menu **Partager**
2. Activez le partage **Espace client**
3. Le client voit l’onglet **Planning** avec les prestations marquées comme visibles

Contrôlez aussi la visibilité **prestation par prestation** via le panneau d’édition (**Partagé avec le client** / **Masqué pour le client**).

## Liens externes (lecture seule)

Pour partager le planning avec une personne extérieure (sans compte Archispec) :

1. Ouvrez **Partager** → **Gérer les liens** (ou **Partages**)
2. Cliquez sur **Nouveau partage**
3. Donnez un nom, définissez un **mot de passe**, et choisissez :
   - **Partager tout le planning**, ou
   - **Prestations à partager** (par phase, avec inclusion automatique optionnelle des nouvelles prestations)
4. Transmettez le **lien** et le **mot de passe**

Le destinataire consulte le planning en lecture seule après saisie du mot de passe. Vous pouvez régénérer le mot de passe, désactiver ou supprimer un partage à tout moment.

## Échéances de validation sur le planning

Les [échéances de validation](/projet/echeances-validation) des lots apparaissent sur la timeline. Positionnez-les par rapport au début du lot (le jour même, X jours avant ou après) pour aligner validation client et planning chantier.

## En résumé

Le Planning vous permet de :

- Afficher les prestations du projet sur un calendrier partagé
- Structurer par phases et lots, avec filtres lots / entreprises
- Anticiper les dépendances entre prestations
- Réorganiser l’ordre selon vos priorités
- Partager avec le client ou via un lien protégé par mot de passe
- Visualiser les échéances de validation sur la timeline
