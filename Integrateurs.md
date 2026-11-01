# Intégrateurs : modèle, services, options et permissions

Dans l’interface, « appareil » désigne une entité HA, pas un identifiant du registre
des appareils. Un programme peut en contenir plusieurs.

| Objet | Sens |
|---|---|
| Programme | Entités, priorité, conditions, réapplication et semaines types. |
| Réglage | Nom, couleur et action partagés globalement. |
| Horaire | Début, fin facultative, jours, référence de réglage et, au besoin, les appareils visés (`entities` ; absent = tous les appareils du programme, y compris ceux ajoutés plus tard). |
| Défaut d’entité | `default_label`, appliqué hors des plages bornées selon les règles de priorité. |
| Valeur propre | `label_overrides[label_id]`, action propre à cette entité dans ce programme. |
| Mode (`profile` en interne) | Semaine type indépendante. Un mode actif par programme ; Vacances est un mode ordinaire. Appareils, défauts, conditions et priorité restent communs. |

Deux horaires d’un programme ne peuvent se chevaucher que s’ils visent des
appareils différents. Chaque appareil n’exécute que les horaires qui le visent ;
enregistrer un programme ne renvoie une action qu’aux appareils dont le réglage
en cours ou la cible a changé.

Le moteur recalcule l’action voulue et agit aux transitions. Il ne force pas en
continu l’état observé et ne détecte pas les réglages manuels pour les corriger.
Leur affichage dans le graphique ne modifie pas cette règle.

- **Avec fin** : action au début, puis défaut éligible ou action du programme qui reprend la main à la fin.
- **Sans fin** : action ponctuelle, aucun événement de fin, jamais rejouée après son heure. Une plage bornée prioritaire peut la supprimer.
- **Priorité** : le plus petit numéro gagne entre les plages éligibles actives ; le programme le plus ancien départage les égalités. Sans plage active, le programme activé le plus prioritaire contenant l’entité fournit son défaut facultatif.
- **Conditions** : toutes les conditions du programme doivent être satisfaites pour ses horaires. Une condition fausse n’est pas une commande d’arrêt générique ; les règles des défauts comptent encore.
- **Redémarrage** : stabilisation de 30 s, puis réapplication facultative de l’action bornée ou du défaut en cours. Les fins manquées sont rattrapées, pas les actions ponctuelles passées.
- **Temps** : construction en heure locale HA, comparaisons en UTC. Une plage passe au lendemain si sa fin est antérieure au début **et avant midi**. `24:00` est accepté en fin.
- **Soleil** : le modèle accepte aube, lever, coucher, crépuscule, décalages et bornes. Le formulaire actuel expose lever et coucher avec décalages.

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
**Une autre entité** comme cible de l’action :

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

## Modes et sélection externe

**Mode à gérer** choisit la semaine à modifier. Modifier les horaires d’un mode
inactif ne l’active pas et ne réapplique pas les actions du mode actif.
**Mode actif — changement immédiat** est une commande distincte : elle prend
effet sans Appliquer et l’annulation du brouillon ne revient pas dessus. Les
réglages de modes et leurs associations nécessitent toujours **Appliquer au programme**.

Un programme peut suivre toute entité externe via `mode_source`. Associer ses
états bruts aux identifiants de modes, sans catalogue d’états d’alarme ou de types
de sélecteur imposé :

```json
{"mode_source":{"entity_id":"input_select.example_house_mode","mappings":{"Maison":"mode_home_id","Dehors":"mode_away_id","Vacances":"mode_vacation_id"}}}
```

Remplacer ces exemples par les états bruts exacts de la source et les vrais
identifiants de modes. Si la source devient indisponible ou son état n’est pas
associé, le dernier mode valide reste actif. Sous contrôle externe enregistré,
l’activation manuelle est refusée. Les entités de mode de Weekly Planner ne
peuvent pas servir de source pour éviter les boucles. Aucun changement par date
n’est implicite : une automatisation externe peut changer la source.

Le `select` de profil HA reste disponible en sélection manuelle via
`select.select_option`. L’interrupteur global **Suspension de tous les programmes** est une
commande distincte.
Voir la [référence des modes](Modes) et les
[exemples d’actions natives](Actions-generiques).

## Entités et services HA

L’intégration crée un interrupteur global de suspension, un interrupteur et un
sélecteur de profil par programme. Inspecter le registre réel : ne pas supposer
un identifiant anglais généré sur une autre installation.

| Entité | Comportement |
|---|---|
| Interrupteur de programme | Active ou suspend. Attributs : `program_id`, profil actif, plages en cours et prochaines actions. |
| Interrupteur global | Suspend les programmes et applique une fois les défauts éligibles. |
| Sélecteur de profil | Choisit le mode actif par son nom exact en sélection manuelle. |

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
# Recharger l’intégration et enregistrer le bundle courant
action: weekly_planner.reload
```

```yaml
# Choisir un mode enregistré en contrôle manuel
action: select.select_option
target:
  entity_id: select.example_program_profile
data:
  option: Hiver
```

Les interrupteurs utilisent `switch.turn_on` et `switch.turn_off`. Planifier
`automation.turn_on` active les déclencheurs d’une automatisation ; ce n’est pas
`automation.trigger`.

## Permissions et options

**Paramètres → Appareils et services → Weekly Planner → Configurer** :

| Option | Défaut | Comportement actuel |
|---|---|---|
| `admin_only` | `false` | Limite les modifications des programmes et réglages. Interrupteurs et sélection de profil restent des commandes séparées. |
| `reapply_default` | `true` | Présent dans les options, mais la création initialise actuellement `reapply: true` sans le consommer. Régler ce choix dans chaque programme. |
| `notify_delay_min` | `30` | Notification d’entité indisponible, 1 à 1440 minutes. |
| `debounce_min` | `2` | Délai de stabilité des conditions, 0 à 60 minutes. |

Les actions sensibles sont protégées côté serveur indépendamment de `admin_only`
(voir [actions.py](https://github.com/movrack/ha_weekly_planner/blob/main/custom_components/weekly_planner/actions.py)). Les réglages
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
client tiers, [websocket.py](https://github.com/movrack/ha_weekly_planner/blob/main/custom_components/weekly_planner/websocket.py) fait foi :

| Commandes | But |
|---|---|
| `weekly_planner/get`, `weekly_planner/subscribe` | État initial et mises à jour. |
| `weekly_planner/program/save`, `program/delete`, `program/set_enabled` | Mutations de programme ; tous les suffixes sont sous `weekly_planner/`. |
| `weekly_planner/label/save`, `label/delete` | Réglages globaux. |
| `weekly_planner/preview` | Résoudre les occurrences d’un programme/mode pour une date. |
| `weekly_planner/journal` | Décisions enregistrées, jusqu’à 14 jours. |

Une modification porte la `revision` courante ; une révision obsolète provoque
`conflict`. La carte reconstruit l’écriture sur des données fraîches et retente
une fois. Les réglages sont fusionnés avec leur base de brouillon pour préserver
les horaires modifiés ailleurs. Un conflit sur le même réglage est signalé plutôt
qu’écrasé. Il n’existe pas de service public `weekly_planner.set_profile`.

## Limites et diagnostic

- Le filtre Pièce vise les métadonnées du programme, pas les pièces HA.
- Le modèle accepte des conditions par horaire et des bornes solaires, mais le formulaire n’a pas de constructeur de conditions par horaire ni d’éditeur de bornes solaires.
- `reapply_default` est affiché, mais les nouveaux programmes démarrent encore avec réapplication activée.
- L’historique et les changements manuels dépendent de Recorder/logbook ; l’attribution des modifications d’attributs seuls a des limites.

Le graphique distingue historique absent, futur ou indisponible et absence
d’action prévue. Un échec d’historique ne masque pas les prévisions. Une liste vide
invite à vérifier les types, pièces et programmes filtrés. Si une action manque,
vérifier sa cible, les fonctions supportées, les attributs et `allowed_services`.
Utiliser les attributs de l’interrupteur, Repairs, notifications et journaux HA.
Les appels échoués ont des reprises bornées ; une valeur invalide est signalée
sans répétition de la même valeur refusée.


[Accueil](Home) · [Configuration YAML](Configuration-YAML-de-la-carte)
