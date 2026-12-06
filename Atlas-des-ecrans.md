# Atlas des écrans

[Lire le guide pas à pas](Guide-utilisateur)

Les captures montrent des programmes et des appareils de démonstration.

Les captures principales sont prises sur un téléphone de **360 × 780 pixels CSS**,
la plupart en thème sombre (quelques écrans en thème clair) ; la fenêtre agrandie est prise sur ordinateur. Cliquer sur une miniature
permet d’ouvrir l’image complète. Les écrans longs disposent de captures de suite.

## Autres écrans

<a id="s01"></a>

## S01 — Vue d’ensemble

Chaque programme montre son interrupteur et la barre du jour ; la ligne **Mode : …**, en haut, indique le mode actif de la maison.

![S01 — Vue d’ensemble](images/guide/s01-overview.png)

<a id="s02"></a>

## S02 — Un seul programme

Une carte fixée sur le chauffage du salon donne accès à ses horaires sans passer par une liste de tous les réglages ; les réglages se modifient dans la fenêtre des horaires.

![S02 — Un seul programme](images/guide/s02-one-program.png)

<a id="s03"></a>

## S03 — Cadran de 24 heures

Le cadran présente les horaires du jour et leur légende. Un appui long (doigt ou souris) permet de modifier les arcs avec leurs poignées ; un simple clic ne modifie rien.

![S03 — Cadran de 24 heures](images/guide/s03-radial.png)

<a id="s04"></a>

## S04 — Liste compacte

La liste rassemble les programmes, leurs prochaines actions et leurs interrupteurs dans des lignes courtes.

![S04 — Liste compacte](images/guide/s04-compact-list.png)

<a id="s05"></a>

## S05 — Semaine dépliée

Le bouton Semaine affiche les sept jours. Le nom d’un jour ouvre ses horaires.

![S05 — Semaine dépliée](images/guide/s05-week-expanded.png)

<a id="s06"></a>

## S06 — Tous les horaires

La fenêtre des horaires rassemble l’interrupteur **Programme en marche**, le panneau **Mode** (avec un sélecteur de mode ; replié, son titre montre le mode et s’il est actif), le panneau **Réglages**, le panneau **Horaires** (la ligne **Le reste du temps** au-dessus de la liste des horaires, puis la section repliable **Jour férié** quand une entité jour férié est réglée) et le schéma de la semaine ; quand le jour férié du mode est activé, une ligne **Férié** y montre ses horaires sous le dimanche.

![S06 — Tous les horaires](images/guide/s06-schedules.png)

<a id="s07"></a>

## S07 — Horaires d’un jour

Le jour sélectionné limite la liste affichée. **Toute la semaine** permet de retrouver l’ensemble.

![S07 — Horaires d’un jour](images/guide/s07-one-day.png)

<a id="s08"></a>

## S08 — Modifier un horaire

Le formulaire contient les jours (avec **En semaine** et **Week-end**), le **Début** et son repli **Options avancées**, la **Durée**, le **Réglage** et les **Conditions de cet horaire**. La suite de la capture montre les contrôles placés plus bas.

![S08 — Modifier un horaire](images/guide/s08-slot-form.png)

Suite de l’écran :

![S08 — suite](images/guide/s08-slot-form-suite.png)

<a id="s09"></a>

## S09 — Utiliser le soleil

Dans **Options avancées**, les choix Lever et Coucher remplacent l’heure fixe par un événement solaire. Les boutons − et + changent son décalage. Les champs facultatifs **Au plus tôt à** et **Au plus tard à** empêchent l’heure de sortir de ces limites ; une phrase dessous donne l’heure réelle (« coucher du soleil + 30 min, mais pas avant 18 h ni après 19 h ») et, tant que le soleil ne s’est pas encore levé ou couché ce jour-là, le résultat d’aujourd’hui.

![S09 — Utiliser le soleil](images/guide/s09-solar-slot.png)

<a id="s10"></a>

## S10 — Action sans fin

**À cette heure seulement** crée une action lancée une seule fois : elle est lancée au début, sans retour automatique à « Le reste du temps ».

![S10 — Action sans fin](images/guide/s10-one-shot.png)

<a id="s11"></a>

## S11 — Créer un réglage

**Mode**, **Réglages** et **Horaires** forment un accordéon : un seul panneau est ouvert, et seul lui se modifie. **Horaires** est ouvert à l’arrivée ; toucher le titre **Réglages** l’ouvre (un titre fermé garde un résumé d’une ligne). **Nouveau réglage** y définit le nom, la couleur et l’action, avec son propre **Enregistrer** / **Annuler**.

![S11 — Créer un réglage](images/guide/s11-new-label.png)

<a id="s12"></a>

## S12 — Modifier un réglage partagé

Dans le panneau **Réglages** ouvert, le crayon ouvre le réglage sélectionné. La mention « Attention : modifier ce réglage modifie aussi… » nomme les autres programmes qu’une modification concernerait. **Supprimer ce réglage** le supprime après confirmation ; tant qu’il sert, la liste des programmes concernés s’affiche et il faut choisir par quoi **le remplacer partout** (**Remplacer et supprimer**).

![S12 — Modifier un réglage partagé](images/guide/s12-edit-shared-label.png)

<a id="s13"></a>

## S13 — Valeur propre à un appareil

Dans les **Options avancées** d’un réglage, **Valeur pour cet appareil** adapte l’action pour un seul appareil. Revenir à la valeur commune supprime cette exception.

![S13 — Valeur propre à un appareil](images/guide/s13-device-value.png)

<a id="s14"></a>

## S14 — Le reste du temps

Cette ligne, au-dessus de la liste des horaires, définit l’action du reste du temps de l’appareil. Laisser tel quel signifie qu’aucune action n’est envoyée à la fin d’un horaire.

![S14 — Le reste du temps](images/guide/s14-rest-of-time.png)

<a id="s15"></a>

## S15 — Graphique du jour

Le bouton **Graphique du jour** ouvre le graphique sous l’appareil, avec sa légende (**Prévu**, **Mesuré**, **Demandé**, avec la grandeur de l’appareil). Le graphique rapproche les actions prévues et l’historique disponible ; une bande colorée marque les moments où l’appareil était en marche (ou le volet ouvert).

![S15 — Graphique du jour](images/guide/s15-chart.png)

<a id="s16"></a>

## S16 — Historique Home Assistant

Un toucher du graphique ouvre l’historique natif de l’entité dans Home Assistant.

![S16 — Historique Home Assistant](images/guide/s16-ha-history.png)

<a id="s17"></a>

## S17 — Fenêtre agrandie sur ordinateur

Le bouton **Agrandir / réduire** (flèches, à côté de la croix) élargit la fenêtre. Sur téléphone, la fenêtre utilise déjà tout l’écran.

![S17 — Fenêtre agrandie sur ordinateur](images/guide/s17-expanded-dialog.png)

<a id="s18"></a>

## S18 — Édition directe sur une barre

Un appui long, au doigt ou à la souris, affiche les poignées et les actions de l’horaire sélectionné : **Couper en deux**, **Copier sur d’autres jours**, **Supprimer** et le choix du réglage.

![S18 — Édition directe sur une barre](images/guide/s18-bar-edit.png)

<a id="s19"></a>

## S19 — Copier sur d’autres jours

Choisir les jours de destination prépare la copie de l’horaire sélectionné.

![S19 — Copier sur d’autres jours](images/guide/s19-copy-days.png)

<a id="s20"></a>

## S20 — Chevauchement lors d’une copie

Les aperçus Avant et Après montrent le résultat. Chaque jour en conflit peut être remplacé ou exclu de la copie.

![S20 — Chevauchement lors d’une copie](images/guide/s20-copy-conflict.png)

<a id="s21"></a>

## S21 — Annuler une modification de barre

Après l’enregistrement au relâcher, le bandeau **Horaire modifié · Annuler** permet de revenir brièvement en arrière.

![S21 — Annuler une modification de barre](images/guide/s21-bar-undo.png)

<a id="s22"></a>

## S22 — Affichage : liste filtrée

La configuration de la carte pour plusieurs programmes : **Programmes à afficher**, **Ordre de la liste** et **Affichage de plusieurs programmes** (ici **Liste compacte**).

![S22 — Affichage : liste filtrée](images/guide/s22-card-filter-settings.png)

<a id="s23"></a>

## S23 — Affichage : un programme

Avec un seul programme choisi, **Affichage d’un programme** propose **Barres**, **Cadran 24 heures**, **Double cadran 12 heures** ou **Horaires du jour**.

![S23 — Affichage : un programme](images/guide/s23-card-one-settings.png)

<a id="s24"></a>

## S24 — Choisir les programmes à afficher

**Programmes à afficher** déplié : le choix par **Pièce**, par **Type**, puis programme par programme (**Tous les programmes**). **Gérer les programmes**, en haut, ouvre le panneau.

![S24 — Choisir les programmes à afficher](images/guide/s24-program-selector.png)

<a id="s25"></a>

## S25 — Créer un programme

Le formulaire vide : donner un **Nom**, puis ajouter les appareils. Rien n’est enregistré avant **Créer le programme**.

![S25 — Créer un programme](images/guide/s25-new-program.png)

<a id="s26"></a>

## S26 — Réglages généraux et historique local

Les boutons **Annuler** et **Rétablir** parcourent le brouillon local ; rien n’est appliqué avant **Enregistrer**.

![S26 — Réglages généraux et historique local](images/guide/s26-program-general-history.png)

<a id="s27"></a>

## S27 — Conditions du programme

Les conditions sont celles de Home Assistant : une phrase par condition et le bouton **Modifier les conditions**, qui ouvre l’éditeur de Home Assistant dans une fenêtre ([Les conditions](Guide-conditions)). Toutes les conditions du programme doivent être vraies au début d’un horaire pour qu’il parte ; un horaire a aussi ses **Conditions de cet horaire**. Seuls les administrateurs les modifient.

![S27 — Conditions du programme](images/guide/s27-program-conditions.png)

<a id="s28"></a>

## S28 — Actions proposées par appareil

**Actions proposées** limite les actions offertes pour cet appareil : seules les actions cochées sont proposées dans les réglages.

![S28 — Actions proposées par appareil](images/guide/s28-device-actions.png)

<a id="s29"></a>

## S29 — Gérer les modes

Les modes sont les options du sélecteur. Sous **Options avancées** du panneau **Mode** se trouvent **Reprendre les horaires d’un autre mode** (copie) et **Mêmes horaires que :** (le mode suit un autre mode : modifier ses horaires propose alors de modifier la source ou d’**Arrêter de suivre**).

![S29 — Gérer les modes](images/guide/s29-season-management.png)

<a id="s30"></a>

## S30 — Nom de mode

Un nom de mode ne se saisit pas : il vient de l’option du sélecteur. Un mode qui n’est plus une option est marqué « n’existe plus » ; l’écran des horaires propose alors la nouvelle option (**Est-ce devenu… ?**) ou **Supprimer ses horaires**.

![S30 — Nom de mode en cours](images/guide/s30-season-name-draft.png)

<a id="s31"></a>

## S31 — Changer le mode actif

Le programme n’a pas de sélecteur propre. Pour changer de mode, utiliser le sélecteur Home Assistant choisi dans les options de l’intégration.

![S31 — Changer le mode actif](images/guide/s31-active-season-ha.png)

<a id="s32"></a>

## S32 — Confirmation

Les opérations concernées demandent confirmation, avec les boutons **Oui, supprimer** et **Non, garder**. Cette capture montre la boîte avant toute validation.

![S32 — Confirmation](images/guide/s32-confirmation.png)

<a id="s33"></a>

## S33 — Options de l’intégration

Ces options Home Assistant concernent l’intégration entière : droits d’édition, réapplication par défaut, lien dans la barre latérale, alerte d’appareil indisponible, sélecteur de mode (puis mode par défaut) et jour férié.

![S33 — Options de l’intégration](images/guide/s33-integration-options.png)

<a id="s34"></a>

## S34 — Une seule intégration suffit

Home Assistant refuse une seconde configuration de Weekly Planner. Pour ajouter un programme, utiliser le panneau Programmes (barre latérale) ; il n’est pas nécessaire d’ajouter une autre intégration.

![S34 — Une seule intégration suffit](images/guide/s34-single-instance.png)

## Création, pièce, filtres et graphique

<a id="s35"></a>

### S35 — Créer un programme

Donner un nom, ajouter un appareil, puis cocher les commandes utiles sous **Actions proposées**. Aucune commande n’est sélectionnée au départ.

![Créer un programme](images/guide/s35-create-actions.png)

<a id="s36"></a>

### S36 — Choisir ou préparer un mode

Le mode se choisit en dehors de Weekly Planner. Les horaires de chaque mode se préparent dans la fenêtre des horaires : ouvrir le panneau **Mode** et choisir le mode dans la liste.

![Choisir ou préparer un mode](images/guide/s36-modes-manual.png)

<a id="s37"></a>

### S37 — Choisir l’entité qui donne le mode

Le sélecteur de mode se règle une fois dans les options de l’intégration ([S33](#s33)) et ses options sont les modes. Une entité qui change d’état, comme un capteur, ne donne pas le mode directement : une automatisation change le sélecteur ([recettes](Recettes)).

![Choisir l’entité qui donne le mode](images/guide/s37-modes-external.png)

<a id="s38"></a>

### S38 — Pièce du programme

Choisir la pièce dans la liste de Général (**Pièce (facultative)** : pièces de Home Assistant, pièces déjà utilisées ou « Autre pièce… ») puis enregistrer. Elle ne vient pas automatiquement des pièces des appareils.

![Zone du programme](images/guide/s38-program-area.png)

<a id="s39"></a>

### S39 — Filtres et présentation

La suite des réglages de la carte, sous le choix des programmes et de l’affichage. L’interrupteur « Afficher les horaires » ajoute la liste « Horaires » sous les barres ou le cadran ; il est grisé sur les autres affichages. Le groupe « Graphique » réunit « Bouton Graphique » et, dessous, « Graphique ouvert par défaut » (replié tant que le bouton est désactivé). Le groupe « Semaine » contient « Bouton Semaine » (actif par défaut) : désactivé, la carte n’a plus de bouton Semaine sous les appareils, la fenêtre des horaires garde sa semaine.

![Filtres et présentation](images/guide/s39-card-filter.png)

<a id="s40"></a>

### S40 — Appuyer sur un autre bouton

Fragment du réglage d’action. **Appliquer l’action à** : **Une autre entité**, puis **Entité à commander**. Ici un bouton de démonstration, « Favori cuisine » ; choisir le vrai bouton de position favorite de son installation. Aucune commande n’a été exécutée.

![Appuyer sur un autre bouton](images/guide/s40-action-target.png)

<a id="s41"></a>

### S41 — Lire une valeur dans une entité

Fragment du réglage d’action. Ici temperature est la consigne du thermostat de démonstration, pas sa température mesurée. La valeur sera lue au moment de l’exécution.

![Lire une valeur dans une entité](images/guide/s41-action-source.png)

<a id="s42"></a>

### S42 — Double cadran de 12 heures

Intérieur : 0–12 h ; extérieur : 12–24 h. Confort : 6 h 30–8 h 30 et 17–22 h. Le gris correspond à **Le reste du temps** (ici Éco).

![Double cadran de 12 heures](images/guide/s03-radial-12h.png)

<a id="s43"></a>

### S43 — Graphique sans données

Fragment du graphique pour une journée future sans horaires. Les messages distinguent l’historique futur de l’absence d’action prévue.

![Graphique sans données](images/guide/s43-chart-empty.png)

<a id="nouveautes"></a>

## Pause, onglets, modes et notices

<a id="s44"></a>

### S44 — Fenêtre Pause

La fenêtre **Pause** demande **Jusqu’à quand ?** avec deux choix, **Jusqu’à ce que je la reprenne** et **Pour une durée**. Avec **Pour une durée**, vous choisissez **1 heure**, **1 jour** ou **7 jours**, ou vous remplissez les champs **heure** et **jour**, puis **Confirmer**.

![S44 — Fenêtre Pause](images/guide/s44-pause-dialog.png)

<a id="s45"></a>

### S45 — Carte avec onglets d’appareils

Sur la carte, un seul appareil est affiché à la fois ; des onglets permettent de passer de l’un à l’autre. La ligne **Mode : …** en haut indique le mode actif de la maison.

![S45 — Carte avec onglets d’appareils](images/guide/s45-device-tabs.png)

<a id="s46"></a>

### S46 — Liste des modes de l’écran des horaires

La liste **Mode** de l’écran des horaires montre un mode qui a les mêmes horaires qu’un autre (**Mêmes horaires que :**, sous **Options avancées**) et la notice **Ce mode n’est pas actif** quand les horaires affichés ne sont pas ceux du mode actuel de la maison.

![S46 — Liste des modes de l’écran des horaires](images/guide/s46-mode-select.png)

<a id="s47"></a>

### S47 — Éditeur d’horaire avec les options avancées

L’éditeur d’horaire avec le repli **Options avancées** ouvert : lever ou coucher du soleil, limite d’heure (**Pas avant / pas après une heure fixe**) et **Délai aléatoire**.

![S47 — Éditeur d’horaire avec les options avancées](images/guide/s47-advanced-options.png)

<a id="s48"></a>

### S48 — Éditeur d’un réglage

L’éditeur d’un réglage (nom, couleur, réglage à appliquer) avec ses **Options avancées** ouvertes.

![S48 — Éditeur d’un réglage](images/guide/s48-setting-editor.png)

<a id="s49"></a>

### S49 — Les sortes de notice

Toutes les notices partagent le même aspect et se distinguent par leur couleur et leur pictogramme : avertissement et information sont visibles ensemble sur l’écran [S30](#s30), une erreur sur l’écran [Horaires en lecture seule](#lecture-seule).

<a id="variantes"></a>

## Variantes utiles

Ces états complètent les mêmes écrans sans ajouter une nouvelle façon de programmer.

### Carte sans programme

![Carte sans programme](images/guide/s01-empty.png)

### Programme en pause

![Programme en pause](images/guide/s02-paused.png)

### Indicateur de suspension

![Indicateur de suspension](images/guide/s01-vacation.png)

<a id="lecture-seule"></a>

### Horaires en lecture seule

Quand seuls les administrateurs peuvent modifier les programmes, les autres personnes voient la mention **Lecture seule**.

![Horaires en lecture seule](images/guide/s06-read-only.png)

### Validation d’un nouveau programme incomplet

![Validation d’un nouveau programme incomplet](images/guide/s25-validation.png)

[Retour au guide pas à pas](Guide-utilisateur)
