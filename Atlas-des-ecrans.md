# Atlas des écrans

[Lire le guide pas à pas](Guide-utilisateur)

Les captures S01 à S36 de Weekly Planner datent de la version **0.10.0**. Cinq ont été refaites avec la **0.21.0** le 31 octobre 2026 : S01, S15 (clair et sombre), S24 et S40, ainsi que S41. Les autres montrent d’anciens libellés ; le guide décrit les choix actuels ont été réalisées le 29 octobre 2026,
avec des programmes et appareils de démonstration du salon. Les écrans utilisent
les vrais composants de l’application ; leurs données sont préparées pour
expliquer les fonctions. Les vues d’historique, de profil et d’options sont celles
de Home Assistant local. Le sélecteur natif porte le nom « Profil Bureau » : il
illustre le mécanisme réel avec un programme de test distinct des exemples du
salon. Aucune configuration de production n’a été modifiée.

Les modifications de programme n’ont pas été enregistrées pour réaliser cet
atlas. Le bandeau de la capture S21 utilise un enregistrement simulé en mémoire,
sans appel d’écriture au serveur. Les images documentent les écrans ; elles ne
prouvent pas à elles seules le fonctionnement d’un appareil réel.

Les captures principales sont prises sur un téléphone de **360 × 780 pixels CSS**,
en thème clair, sauf la fenêtre agrandie sur ordinateur. Cliquer sur une miniature
permet d’ouvrir l’image complète. Les écrans longs disposent de captures de suite.

## Parcours — captures de la version 0.16.2

S37 à S45 ont été capturés le 29 octobre 2026 à 360 × 780 pixels CSS, sur
l’instance locale, avec les vrais composants et des données préparées en mémoire.
Aucune sauvegarde ni commande d’appareil n’a été exécutée. Les sélecteurs natifs
utilisent les appareils de test. Les images d’action, de cadran et de graphique
sont des fragments. Le fond clair du montage ne valide pas tous les thèmes.

### S37 — Créer un programme

Donner un nom, ajouter un appareil, puis cocher les commandes utiles. Aucune commande n’est sélectionnée au départ.

![Créer un programme](images/guide/s37-create-actions.png)

### S38 — Choisir ou préparer un mode

Mode actif agit immédiatement. Mode à modifier prépare les horaires sans les activer.

![Choisir ou préparer un mode](images/guide/s38-modes-manual.png)

### S39 — Suivre une entité

Associer chaque état à un mode. Ici, Présence activée correspond à Maison et désactivée à Vacances : exemple à adapter, sans règle imposée.

![Suivre une entité](images/guide/s39-modes-external.png)

### S40 — Zone du programme

Capture 0.21.0. Définir la pièce dans Général (« Pièce du programme ») puis Appliquer au programme. Elle ne vient pas automatiquement des pièces des appareils.

![Zone du programme](images/guide/s40-program-area.png)

### S41 — Filtres et présentation

Capture 0.21.0. Choisir la pièce, les programmes à afficher et la présentation de la journée. Les interrupteurs « Bouton Graphique sous chaque appareil » et « Graphique ouvert d’office » règlent le graphique.

![Filtres et présentation](images/guide/s41-card-filter.png)

### S42 — Appuyer sur un autre bouton

Fragment du réglage d’action. Le bouton de test s’appelle Push ; choisir le vrai bouton de position favorite de son installation. Aucune commande n’a été exécutée.

![Appuyer sur un autre bouton](images/guide/s42-action-target.png)

### S43 — Lire une valeur dans une entité

Fragment du réglage d’action. Ici temperature est la consigne du thermostat de démonstration, pas sa température mesurée. La valeur sera lue au moment de l’exécution.

![Lire une valeur dans une entité](images/guide/s43-action-source.png)

### S44 — Double cadran de 12 heures

Fragment du cadran. Intérieur : 0–12 h ; extérieur : 12–24 h. Confort : 6 h 30–8 h 30 et 17–22 h. Le gris indique ici qu’aucune action n’est prévue.

![Double cadran de 12 heures](images/guide/s44-radial-double.png)

### S45 — Graphique sans données

Fragment du graphique pour une journée future sans horaires. Les messages distinguent l’historique futur de l’absence d’action prévue.

![Graphique sans données](images/guide/s45-chart-empty.png)

## Archives illustrées — version 0.10.0

Pour la création, les modes et les filtres, suivre les captures actuelles ci-dessus.

## S01 — Vue d’ensemble

Les programmes du salon montrent leur état, leur prochaine action, leur interrupteur et la barre du jour ; le bouton **Graphique du jour** est ouvert sous la lampe (0.21.0).

![S01 — Vue d’ensemble](images/guide/s01-overview.png)

## S02 — Un seul programme

Une carte fixée sur le chauffage du salon donne accès à ses horaires sans ouvrir la bibliothèque globale des réglages.

![S02 — Un seul programme](images/guide/s02-one-program.png)

## S03 — Cadran de 24 heures

Le cadran présente les plages du jour et leur légende. Un clic ouvre les horaires ; les arcs ne se déplacent pas directement.

![S03 — Cadran de 24 heures](images/guide/s03-radial.png)

## S04 — Liste compacte

La liste rassemble les programmes, leurs prochaines actions et leurs interrupteurs dans des lignes courtes.

![S04 — Liste compacte](images/guide/s04-compact-list.png)

## S05 — Semaine dépliée

Le bouton Semaine affiche les sept jours. Le nom d’un jour ouvre ses horaires.

![S05 — Semaine dépliée](images/guide/s05-week-expanded.png)

## S06 — Tous les horaires

La fenêtre des horaires rassemble le schéma de la semaine, les plages et le réglage du reste du temps.

![S06 — Tous les horaires](images/guide/s06-schedules.png)

## S07 — Horaires d’un jour

Le jour sélectionné limite la liste affichée. Le retour à la semaine permet de retrouver l’ensemble.

![S07 — Horaires d’un jour](images/guide/s07-one-day.png)

## S08 — Modifier une plage

Le formulaire contient le début, la fin facultative, les jours et le réglage. La suite de la capture montre les contrôles placés plus bas.

![S08 — Modifier une plage](images/guide/s08-slot-form.png)

Suite de l’écran :

![S08 — suite](images/guide/s08-slot-form-suite.png)

## S09 — Utiliser le soleil

Les choix Lever et Coucher remplacent l’heure fixe par un événement solaire. Les boutons − et + changent son décalage.

![S09 — Utiliser le soleil](images/guide/s09-solar-slot.png)

## S10 — Action sans fin

Sans fin crée une action ponctuelle : elle est lancée au début, sans retour automatique au réglage par défaut.

![S10 — Action sans fin](images/guide/s10-one-shot.png)

## S11 — Créer un réglage

Le formulaire intégré définit le nom, la couleur et l’action. L’enregistrement se fait avec celui de l’horaire.

![S11 — Créer un réglage](images/guide/s11-new-label.png)

## S12 — Modifier un réglage partagé

Le crayon ouvre le réglage sélectionné. La mention Partagé indique qu’une modification peut concerner d’autres programmes.

![S12 — Modifier un réglage partagé](images/guide/s12-edit-shared-label.png)

## S13 — Valeur propre à un appareil

Une valeur propre adapte l’action pour cet appareil. Revenir à la valeur commune supprime cette exception.

![S13 — Valeur propre à un appareil](images/guide/s13-device-value.png)

## S14 — Le reste du temps

Ce choix définit l’action par défaut de l’appareil. Ne rien changer signifie qu’aucune action par défaut n’est envoyée.

![S14 — Le reste du temps](images/guide/s14-rest-of-time.png)

## S15 — Graphique du jour

Capture 0.21.0 : le bouton **Graphique du jour** ouvre le graphique sous l’appareil, avec sa légende (Programme, Actif). Le graphique rapproche les actions prévues et l’historique disponible.

![S15 — Graphique du jour](images/guide/s15-chart.png)

## S16 — Historique Home Assistant

Un toucher du graphique ouvre l’historique natif de l’entité dans Home Assistant.

![S16 — Historique Home Assistant](images/guide/s16-ha-history.png)

## S17 — Fenêtre agrandie sur ordinateur

Un clic sur le titre élargit la fenêtre. Sur téléphone, la fenêtre utilise déjà tout l’écran.

![S17 — Fenêtre agrandie sur ordinateur](images/guide/s17-expanded-dialog.png)

## S18 — Édition directe sur une barre

Un clic à la souris ou un appui long au doigt affiche les poignées et les actions de la plage sélectionnée.

![S18 — Édition directe sur une barre](images/guide/s18-bar-edit.png)

## S19 — Copier vers d’autres jours

Choisir les jours de destination prépare la copie de la plage sélectionnée.

![S19 — Copier vers d’autres jours](images/guide/s19-copy-days.png)

## S20 — Chevauchement lors d’une copie

Les aperçus Avant et Après montrent le résultat. Chaque jour en conflit peut être remplacé ou exclu de la copie.

![S20 — Chevauchement lors d’une copie](images/guide/s20-copy-conflict.png)

## S21 — Annuler une modification de barre

Après l’enregistrement au relâcher, le bandeau Modifié · Annuler permet de revenir brièvement en arrière.

![S21 — Annuler une modification de barre](images/guide/s21-bar-undo.png)

## S22 — Bibliothèque des réglages

L’écran global liste les réglages, leurs actions et leur utilisation. Il s’ouvre depuis une carte avec plusieurs programmes.

![S22 — Bibliothèque des réglages](images/guide/s22-label-library.png)

## S23 — Modifier dans la bibliothèque

Nom, couleur et action se règlent dans une seule fiche. La suite de la capture montre les commandes inférieures.

![S23 — Modifier dans la bibliothèque](images/guide/s23-label-library-edit.png)

Suite de l’écran :

![S23 — suite](images/guide/s23-label-library-edit-suite.png)

## S24 — Affichage : liste filtrée

Capture 0.21.0 : choix de la pièce, présentation de la journée et réglages du graphique pour « Plusieurs appareils ».

![S24 — Affichage : liste filtrée](images/guide/s24-card-filter-settings.png)

## S25 — Affichage : un programme

Le programme fixé à la carte peut être présenté en barres, en cadran de 24 heures ou en liste compacte.

![S25 — Affichage : un programme](images/guide/s25-card-one-settings.png)

## S26 — Choisir le programme à configurer

Le menu est fermé sur cette capture : sa liste native n’est pas exportée par la capture du navigateur. Son ordre est Choisir un programme, Nouveau programme, puis les programmes existants, avec des séparateurs.

![S26 — Choisir le programme à configurer](images/guide/s26-program-selector.png)

## S27 — Créer un programme

Choisir les appareils avant l’icône. Les réglages ne sont envoyés qu’avec Appliquer au programme.

![S27 — Créer un programme](images/guide/s27-new-program.png)

## S28 — Réglages généraux et historique local

Les boutons Annuler la modification et Rétablir parcourent le brouillon local. Les avertissements indiquent les autres programmes utilisant les appareils sélectionnés.

![S28 — Réglages généraux et historique local](images/guide/s28-program-general-history.png)

## S29 — Conditions du programme

Une condition compare l’état ou un attribut d’une entité. Toutes les conditions du programme doivent être satisfaites pour ses plages.

![S29 — Conditions du programme](images/guide/s29-program-conditions.png)

## S30 — Actions proposées par appareil

La liste limite les services proposés pour cet appareil. Toutes signifie que les actions compatibles restent disponibles.

![S30 — Actions proposées par appareil](images/guide/s30-device-actions.png)

## S31 — Gérer les saisons

La saison active et la saison à gérer sont distinguées. Ajouter, renommer, copier et supprimer modifient le brouillon.

![S31 — Gérer les saisons](images/guide/s31-season-management.png)

## S32 — Nom de saison en cours

Le nom est enregistré avec Appliquer au programme. Le bouton de changement de saison active reste indisponible tant que les changements de saison ne sont pas appliqués.

![S32 — Nom de saison en cours](images/guide/s32-season-name-draft.png)

## S33 — Changer la saison active

Le bouton ouvre le véritable sélecteur de profil Home Assistant du programme, trouvé dans le registre des entités.

![S33 — Changer la saison active](images/guide/s33-active-season-ha.png)

## S34 — Confirmation

Les opérations concernées demandent confirmation. Cette capture montre la boîte avant toute validation.

![S34 — Confirmation](images/guide/s34-confirmation.png)

## S35 — Options de l’intégration

Ces options Home Assistant concernent l’intégration entière : droits d’édition, réapplication par défaut, notifications et délai des conditions.

![S35 — Options de l’intégration](images/guide/s35-integration-options.png)

## S36 — Une seule intégration suffit

Home Assistant refuse une seconde configuration de Weekly Planner. Pour ajouter un programme, utiliser Réglages des programmes dans la carte ; il n’est pas nécessaire d’ajouter une autre intégration. Cette capture est prise sur l’instance de test déjà configurée, sans retirer l’intégration pour simuler une première installation.

![S36 — Une seule intégration suffit](images/guide/s36-single-instance.png)

## Variantes utiles

Ces états complètent les mêmes écrans sans ajouter une nouvelle façon de programmer.

### Vue d’ensemble en thème sombre

![Vue d’ensemble en thème sombre](images/guide/s01-dark.png)

### Cadran en thème sombre

![Cadran en thème sombre](images/guide/s03-dark.png)

### Formulaire d’horaire en thème sombre

![Formulaire d’horaire en thème sombre](images/guide/s08-dark.png)

### Graphique en thème sombre (0.21.0)

![Graphique en thème sombre (0.21.0)](images/guide/s15-dark.png)

### Carte sans programme

![Carte sans programme](images/guide/s01-empty.png)

### Programme en pause

![Programme en pause](images/guide/s02-paused.png)

### Indicateur Vacances

![Indicateur Vacances](images/guide/s01-vacation.png)

### Horaires en lecture seule

![Horaires en lecture seule](images/guide/s06-read-only.png)

### Suppression refusée d’un réglage utilisé

![Suppression refusée d’un réglage utilisé](images/guide/s23-label-in-use.png)

### Validation d’un nouveau programme incomplet

![Validation d’un nouveau programme incomplet](images/guide/s27-validation.png)

### Validation d’un nom de saison

![Validation d’un nom de saison](images/guide/s32-validation.png)

[Guide utilisateur](Guide-utilisateur) · [Accueil](Home)
