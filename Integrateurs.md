# Intégrateurs : modèle, services, options et permissions

Dans l’interface, « appareil » désigne une entité HA, pas un identifiant du registre
des appareils. Un programme peut en contenir plusieurs.

| Objet | Sens |
|---|---|
| Programme | Entités, priorité, conditions, réapplication et une semaine d’horaires par mode. |
| Réglage | Nom, couleur et action partagés globalement. |
| Horaire | Début, fin facultative, jours, référence de réglage et, au besoin, les appareils visés (`entities` ; absent = tous les appareils du programme, y compris ceux ajoutés plus tard). |
| Défaut d’entité | `default_label`, appliqué hors des horaires bornés selon les règles de priorité. |
| Valeur propre | `label_overrides[label_id]`, action propre à cette entité dans ce programme. |
| Mode | L’état de toute la maison (Maison, Absent, Vacances…), le même pour tous les programmes et choisi en dehors de Weekly Planner. Chaque programme a sa propre semaine d’horaires pour chaque mode ; Vacances est un mode ordinaire. Appareils, défauts, conditions et priorité restent communs. |

Deux horaires d’un programme ne peuvent se chevaucher que s’ils visent des
appareils différents. Chaque appareil n’exécute que les horaires qui le visent ;
enregistrer un programme ne renvoie une action qu’aux appareils dont le réglage
en cours ou la cible a changé.

Le moteur recalcule l’action voulue et agit aux transitions. Il ne force pas en
continu l’état observé et ne détecte pas les réglages manuels pour les corriger.
Leur affichage dans le graphique ne modifie pas cette règle.

- **Avec fin** : action au début, puis défaut éligible ou action du programme qui reprend la main à la fin.
- **Sans fin** : action ponctuelle, aucun événement de fin, jamais rejouée après son heure. Un horaire borné prioritaire peut la supprimer.
- **Priorité** : le plus petit numéro gagne entre les horaires éligibles actifs ; le programme le plus ancien départage les égalités. Sans horaire actif, le programme activé le plus prioritaire contenant l’entité fournit son défaut facultatif.
- **Conditions** : toutes les conditions du programme doivent être satisfaites pour ses horaires. Une condition fausse n’est pas une commande d’arrêt générique ; les règles des défauts comptent encore.
- **Redémarrage** : stabilisation de 30 s, puis réapplication facultative de l’action bornée ou du défaut en cours. Les fins manquées sont rattrapées, pas les actions ponctuelles passées.
- **Temps** : construction en heure locale HA, comparaisons en UTC. Un horaire passe au lendemain si sa fin est antérieure au début **et avant midi**. `24:00` est accepté en fin.
- **Soleil** : le modèle accepte aube, lever, coucher, crépuscule, décalages et bornes. Le formulaire actuel expose lever et coucher avec décalages et des limites facultatives (au plus tôt / au plus tard), sous **Options avancées**.

## Actions des réglages

Un appel de service :

```json
{"kind":"service","service":"climate.set_temperature","data":{"temperature":20}}
```

Une scène : `{"kind":"scene","scene":"scene.example"}`. L’entité doit être
compatible avec la cible du service ou appartenir à la scène. Un réglage peut
ne concerner qu’une partie des entités d’un programme mixte : les autres sont ignorées.

Les services, descriptions et champs viennent de HA. Un nouvel appareil commence
avec `restrict_services: true` et `allowed_services: []` : **aucune commande de
service sélectionnée**. La création invite à les choisir ; le choix reste
modifiable dans **Appareils**. Une liste `allowed_services` non vide limite les
actions à cette liste. Les listes vides ou absentes sans le drapeau
`restrict_services` restent sans restriction. Les scènes sont distinctes de ce
filtre. Les champs incompatibles et services demandant du texte ou un objet brut
sont masqués. Les presets viennent des attributs de l’entité, sans modes de marque
inventés.

Pour appeler un bouton qui déplace un volet vers son favori enregistré, choisir
**Une autre entité** (sous **Options avancées** de l’éditeur d’action) comme cible de l’action :

```json
{"kind":"service","service":"button.press","target_entity_id":"button.example_favourite"}
```

Les services et champs sont découverts sur cette cible réelle. Le service doit
aussi être autorisé dans les actions proposées pour l’appareil du programme.
`target_entity_id` est le seul remplacement de cible ; `data` et `data_sources`
ne servent pas à rediriger l’action.

Un champ peut lire un état ou attribut d’entité au moment de l’exécution :

```json
{"kind":"service","service":"cover.set_cover_position","data_sources":{"position":{"entity_id":"input_number.example_position","type":"number"}}}
```

Ajouter `attribute` pour lire un attribut ; sinon l’état est utilisé. Les types de
source sont `number`, `boolean`, `string` et `native`. Une source indisponible ou
invalide produit une erreur, sans remplacement silencieux par une valeur fixe.
Changer sa valeur ne déclenche pas à lui seul une action planifiée.

## Modes et sélecteur de mode

Le mode est global : une entité Home Assistant `input_select` ou `select`, facultative, choisie une seule fois dans
**Paramètres → Appareils et services → Weekly Planner → Configurer → Sélecteur de mode**, donne le mode actif de
tous les programmes. Ses options sont les modes ; un **mode par défaut** (une des options) est demandé juste après.
Weekly Planner ne fait que la lire et ne la modifie jamais. Vide : un seul mode, le mode par défaut, que la carte
n’affiche pas.

- **Rattachement par le nom** : les horaires d’un programme appartiennent au mode qui porte le même nom qu’une option.
- **Sélecteur indisponible ou état inconnu** : le dernier mode valide est gardé ; sans mode connu, le mode par
  défaut s’applique. Un programme sans horaires pour le mode actif applique « le reste du temps ».
- **Option renommée** : si une seule option est renommée, les horaires la suivent dans tous les programmes (avec
  un bouton pour défaire pendant une semaine). Sinon l’ancien mode reste, marqué « n’existe plus », rien n’est effacé et
  l’écran des horaires propose les nouvelles options (ou la suppression du mode). L’avis de renommage
  (boutons **Annuler** et **OK**) n’apparaît que dans l’écran des horaires.
- **Écran des horaires** : une liste **Mode** en haut, ouverte sur le mode actif (marqué « Actif ») ; modifier un autre mode ne l’active jamais.
  Sous **Options avancées**, « Reprendre les horaires d’un autre mode » recopie ses horaires, et
  « Mêmes horaires que » fait suivre un autre mode : il utilise alors les horaires de ce mode, qui restent
  partagés (modifier l’un change les deux), jusqu’à **Arrêter de suivre** (le mode garde une copie).
- **Changer de mode** = changer l’entité sélecteur (tableau de bord, alarme, automatisation). L’interrupteur global
  **Suspension de tous les programmes** est une commande distincte et l’emporte sur le mode.

```yaml
# Passer la maison en mode Absent (utiliser votre sélecteur et le nom exact d’une option)
action: input_select.select_option
target:
  entity_id: input_select.house_mode
data:
  option: Absent
```

Voir les [exemples de modes](Recettes-pour-les-modes) et les
[exemples d’actions natives](Actions-generiques).

## Entités et services HA

L’intégration crée un interrupteur global de suspension, et un interrupteur
par programme. Il n’y a pas de `select` de mode : le mode vient de votre sélecteur. Inspecter le registre réel : ne pas supposer
un identifiant anglais généré sur une autre installation.

| Entité | Comportement |
|---|---|
| Interrupteur de programme | Active ou suspend. Attributs : `program_id`, `no_schedule_for_mode`, `current_slots`, `next_change`, `skip_next`, `skip_next_targets`, `next_actions` et, selon le cas, `paused_until` et `verification`. Il n’y a pas d’attribut du mode actif : le mode se lit sur l’entité sélecteur. |
| Interrupteur global | Suspend les programmes et applique une fois les défauts éligibles. |

| Action | Champs | Qui peut l’appeler |
|---|---|---|
| `weekly_planner.apply_now` | `program_id` (obligatoire) | Tout le monde ; administrateurs seulement si `admin_only` est actif |
| `weekly_planner.skip_next` | `program_id` (obligatoire), `cancel` (facultatif, `false` par défaut) | Comme `apply_now` |
| `weekly_planner.pause` | `program_id` (obligatoire), `days` et/ou `hours` (entiers, au moins un ; de 1 heure à 365 jours au total) | Comme `apply_now` |
| `weekly_planner.resume` | `program_id` (obligatoire) ; annule seulement une pause temporisée (un programme arrêté avec son interrupteur reste arrêté) | Comme `apply_now` |
| `weekly_planner.reload` | aucun | Administrateurs |

`program_id` est l’attribut `program_id` de l’interrupteur du programme.

```yaml
# Réappliquer l’action voulue maintenant
action: weekly_planner.apply_now
data:
  program_id: YOUR_PROGRAM_ID
```

```yaml
# Sauter le prochain changement une fois ; cancel: true annule le saut
action: weekly_planner.skip_next
data:
  program_id: YOUR_PROGRAM_ID
```

```yaml
# Mettre un programme en pause de 1 heure à 365 jours (`days`, `hours` ou les deux) ; il reprend tout seul (même après un redémarrage)
action: weekly_planner.pause
data:
  program_id: YOUR_PROGRAM_ID
  days: 7
```

```yaml
# Reprendre tout de suite un programme en pause
action: weekly_planner.resume
data:
  program_id: YOUR_PROGRAM_ID
```

```yaml
# Recharger l’intégration et enregistrer le bundle courant
action: weekly_planner.reload
```

Les interrupteurs utilisent `switch.turn_on` et `switch.turn_off`. Planifier
`automation.turn_on` active les déclencheurs d’une automatisation ; ce n’est pas
`automation.trigger`.

## Permissions et options

**Paramètres → Appareils et services → Weekly Planner → Configurer** :

| Option | Défaut | Comportement actuel |
|---|---|---|
| `admin_only` | `false` | Limite les modifications des programmes et réglages. Les interrupteurs restent des commandes séparées ; le mode se choisit sur l’entité sélecteur, pas dans Weekly Planner. |
| `mode_selector` | aucun | Entité `input_select` ou `select` facultative dont l’état est le mode actif, puis un mode par défaut parmi ses options. Réservé aux administrateurs. |
| `reapply_default` | `true` | Valeur de départ de **Réappliquer** pour tout nouveau programme (carte, WebSocket, programme d’un fichier YAML sans `reapply`). |
| `notify_delay_min` | `30` | Notification d’entité indisponible, 1 à 1440 minutes. |
| `debounce_min` | `2` | Délai de stabilité des conditions, 0 à 60 minutes. |

Les actions sensibles sont protégées côté serveur indépendamment de `admin_only`
(voir [actions.py](https://github.com/movrack/ha_weekly_planner/blob/develop/custom_components/weekly_planner/actions.py)). Les réglages
partagés sont affichés aux administrateurs. Horaires et réglages dépendent aussi
de `can_edit` et de l’état du stockage. Le rechargement demandé par un utilisateur
nécessite les droits administrateur.

## Stockage, API et concurrence

Programmes et réglages sont des données de l’intégration, pas du YAML de carte.
Fichiers HA : `.storage/weekly_planner`, `.storage/weekly_planner.runtime` et
`.storage/weekly_planner.journal`. Sauvegarder la configuration HA, y compris
`.storage`, avant une mise à jour Python ou une récupération. Ne pas modifier ces
fichiers à chaud. Une copie des fichiers précédents est conservée ; une corruption
ne doit pas remplacer silencieusement les données par une configuration vide.

La carte suit `weekly_planner/subscribe`. `card_version` identifie le bundle ; une
carte obsolète se recharge automatiquement lorsqu’elle est inactive. Pour un
client tiers, [websocket.py](https://github.com/movrack/ha_weekly_planner/blob/develop/custom_components/weekly_planner/websocket.py) fait foi :

| Commandes | But |
|---|---|
| `weekly_planner/get`, `weekly_planner/subscribe` | État initial et mises à jour. |
| `weekly_planner/program/save`, `program/delete`, `program/set_enabled`, `program/pause`, `program/mode_follow` | Mutations de programme ; tous les suffixes sont sous `weekly_planner/`. |
| `weekly_planner/mode/set`, `mode/resolve`, `mode/undo_rename`, `mode/dismiss_rename` | Réponses sur les modes et avis de renommage. |
| `weekly_planner/label/save`, `label/delete` | Réglages globaux. |
| `weekly_planner/preview` | Résoudre les occurrences d’un programme (pour un mode) pour une date. |
| `weekly_planner/journal` | Décisions enregistrées, jusqu’à 14 jours. |

Une modification porte la `revision` courante ; une révision obsolète provoque
`conflict`. La carte reconstruit l’écriture sur des données fraîches et retente
une fois. Les réglages sont fusionnés avec leur base de brouillon pour préserver
les horaires modifiés ailleurs. Un conflit sur le même réglage est signalé plutôt
qu’écrasé. Aucune action ne change le mode : changer l’entité sélecteur.

## Limites et diagnostic

- Le filtre Pièce vise les métadonnées du programme, pas les pièces HA.
- Le modèle accepte des conditions par horaire, mais le formulaire n’a pas de constructeur de conditions par horaire (les conditions du programme se règlent dans **Général**).
- Limites de validation : nom de programme 60 caractères, de réglage 30, de mode 40 ; 20 modes par programme, 50 horaires par jour, 100 appareils par programme, 10 conditions par horaire ; priorité de 1 à 100 ; décalage solaire de −240 à +240 minutes ; délai aléatoire de 0 à 240 minutes ; 100 états mis en évidence et un nom affiché de 60 caractères au plus par source de graphique.
- L’historique et les changements manuels dépendent de Recorder/logbook ; l’attribution des modifications d’attributs seuls a des limites.

Le graphique distingue historique absent, futur ou indisponible et absence
d’action prévue. Un échec d’historique ne masque pas les prévisions. Une liste vide
invite à vérifier les types, pièces et programmes filtrés. Si une action manque,
vérifier sa cible, les fonctions supportées, les attributs et `allowed_services`.
Utiliser les attributs de l’interrupteur, Repairs, notifications et journaux HA. Réparations créées par l’intégration : `missing_entities`, `yaml_invalid`, `modes_now_global` et `mode_option_missing`. Les notifications persistantes signalent une entité indisponible dont l’action reste en attente, une action qui n’a pas pu être exécutée et un fichier de configuration illisible (programmes en pause, rien n’est écrasé).
Les appels échoués ont des reprises bornées ; une valeur invalide est signalée
sans répétition de la même valeur refusée.

[Accueil](Home) · [Configuration YAML](Configuration-YAML-de-la-carte)
