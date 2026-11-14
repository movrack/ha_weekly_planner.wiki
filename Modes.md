# Modes

Un **mode** est l’état de toute la maison : Maison, Absent, Vacances, Hiver ou tout nom de
votre choix. Le mode est le même pour tous les programmes et il est choisi **en dehors de
Weekly Planner**. Chaque programme a sa propre semaine d’horaires pour chaque mode.
Vacances est un mode ordinaire. Un nom ne choisit aucune date et ne suspend rien tout seul.

## Choisir d’où vient le mode

Le mode vient d’une entité Home Assistant `input_select` ou `select`, que vous avez
probablement déjà (un bouton du tableau de bord, un panneau d’alarme, une automatisation).

1. Ouvrir **Paramètres → Appareils et services → Weekly Planner → Configurer**, puis **Réglages**.
2. Dans **Mode et jour férié**, choisir le **Sélecteur de mode** (facultatif). Seuls les administrateurs peuvent le faire.
3. Choisir le **Mode par défaut** parmi les options de ce sélecteur.

Les options du sélecteur sont les modes. Weekly Planner ne fait que lire le sélecteur ; il ne le
change jamais. Pour changer de mode, changer le sélecteur lui-même.

Sans sélecteur, il n’y a qu’un seul mode, le mode par défaut, et la carte n’affiche aucun mode.

## Ce qui est affiché

- La carte affiche le mode actif une seule fois, en haut : **Mode : Maison**. C’est du texte,
  pas un bouton. La ligne apparaît dès qu’un sélecteur est défini, qu’il a des options et que le
  mode actif est connu ; elle est masquée sans sélecteur ou tant qu’aucun mode valide n’est connu.
- Un programme qui n’a aucun horaire pour le mode actif affiche **Aucun horaire pour ce mode**.
  Ses appareils suivent alors « Le reste du temps ».

## Un mode qui suit un autre mode

Dans l’écran des horaires, sous **Options avancées**, **Mêmes horaires que** (choix **Aucun** pour ne
rien suivre) permet à un mode d’utiliser, pour ce programme, les horaires d’un autre mode (par
exemple « Départ de la maison » suit « Maison »). Ce n’est pas une copie : un changement fait dans
« Maison » se voit tout de suite dans « Départ de la maison ». Seul un mode qui ne suit personne peut
être suivi, et un mode suivi ne peut pas suivre. Un mode qui suit n’a pas d’horaires propres ;
en choisir un demande une confirmation quand le mode en a déjà.

Pour modifier un mode qui suit, l’écran propose : **Modifier {source}** (cela s’applique aussi à ce
mode) ou **Ne plus suivre** (le mode reçoit une copie des horaires et devient indépendant). Si le
mode suivi est supprimé, les modes qui le suivaient gardent une copie de ses derniers horaires et un
avis le signale. Dans le fichier : `modes: {Départ de la maison: {follows: Maison}}`.

## Comment un mode est relié à ses horaires

Les horaires d’un programme appartiennent au mode qui porte **le même nom** qu’une option du
sélecteur. Gardez des noms identiques.

Quand le sélecteur est indisponible, ou que son état n’est pas une de ses options, le dernier mode
valide reste actif. Si aucun mode valide n’a jamais été connu, le mode par défaut est utilisé. Le
**mode par défaut** reçoit aussi les horaires d’un programme qui n’avait qu’une seule semaine
avant le choix d’un sélecteur.

## Modifier les horaires d’un mode

Ouvrir les horaires d’un programme. Les modes sont dans une liste déroulante **Mode** en haut (pas
d’onglets) ; l’écran s’ouvre sur le mode actif, marqué « (Actif) ». Un mode qui n’est plus une
option du sélecteur est marqué « (n’existe plus) », et un mode qui suit un autre « (mêmes horaires
que X) ».

- Un autre mode affiche **Ce mode n’est pas actif**. Le modifier ne l’active pas et ne renvoie pas
  les actions du mode actif.
- Sous **Options avancées**, **Réutiliser les horaires d’un autre mode** copie les horaires de ce mode
  dans celui qui est ouvert. Le bouton n’apparaît que si un autre mode a des horaires, que vous pouvez
  les modifier et que le mode ouvert ne suit pas un autre mode. Si le mode ouvert a déjà des horaires,
  une confirmation est demandée avant le remplacement. Les réglages sont globaux : seuls les horaires
  sont copiés.
- Un mode vide ne veut pas dire qu’un appareil est éteint : « Le reste du temps » peut encore
  s’appliquer. Choisissez explicitement l’action voulue.

## Quand une option est renommée ou supprimée

- **Une option renommée** : si le sélecteur a le même nombre d’options dans le même ordre et qu’un
  seul nom a changé, les horaires suivent le nouveau nom dans tous les programmes. L’écran des
  horaires (pas la carte) indique **Le mode X a été renommé en Y**, avec un bouton **Annuler**
  pendant une semaine et un bouton **OK** qui ferme l’avis.
- **Tout autre cas** : Weekly Planner ne devine pas. Le mode sans option garde ses horaires, marqué
  **n’existe plus** (il n’est jamais utilisé), et rien n’est effacé. Un avis dans l’écran des
  horaires propose chaque nouvelle option (« Est-ce devenu… ? ») ou **Supprimer ses horaires**, et
  un message de réparation (« un mode ne correspond à aucune option ») y renvoie. Rien ne change
  tant que vous n’avez pas répondu.

## Jour férié

Un jour férié est un réglage de chaque mode, pas un mode. Dans la fenêtre des horaires, ouvrir **Jour férié** à la
fin du cadre **Horaires** et activer **Horaires différents les jours fériés** ; choisir **Mêmes horaires que :** un
jour de la semaine, ou **Mes propres horaires**. Désactiver garde le réglage en mémoire. Le mode est prioritaire sur
le jour férié : le jour férié ne s’applique qu’au mode actuel. L’entité qui dit si aujourd’hui est un jour férié se
choisit dans **Configurer → Réglages → Mode et jour férié** ; voir la [référence](Integrateurs#jour-férié).

## Suspension et priorité

**Suspension de tous les programmes** est un interrupteur global distinct, une entité de
l’intégration (**Paramètres → Appareils et services → Weekly Planner**) ; la carte affiche seulement
la pastille « Tous les programmes suspendus ». Il l’emporte sur le mode et n’est pas le mode
Vacances. Un mode n’ajoute jamais de priorité : entre programmes qui partagent un appareil, le plus
petit numéro de priorité gagne toujours.

Un changement de mode recalcule l’action pour l’heure actuelle et ne rejoue pas les actions
passées. Il n’active pas un programme en pause et ne saute pas ses conditions.

## Automatisations

Weekly Planner n’a aucune action pour changer le mode : utiliser le sélecteur.

```yaml
action: input_select.select_option
target:
  entity_id: input_select.house_mode   # votre propre sélecteur
data:
  option: Absent
```

Un changement selon la date (été / hiver) est une automatisation qui change le sélecteur. Des
exemples prêts à l’emploi (capteur de jour travaillé, vacances scolaires, absent quand personne
n’est là) sont dans les [Recettes pour les modes](Recettes-pour-les-modes).

[Accueil](Home) · [Guide utilisateur](Guide-utilisateur) · [Actions génériques](Actions-generiques)
