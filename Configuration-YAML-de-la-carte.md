# Configuration YAML de la carte

L’éditeur distingue deux portées :

- **Affichage de la carte** : titre, programme ou filtres, vue et visibilité du graphique. Le bouton Enregistrer de Lovelace conserve ces choix pour cette carte.
- **Réglages des programmes** : données partagées par toutes les cartes. **Appliquer au programme** enregistre immédiatement dans l’intégration. Annuler ensuite l’éditeur Lovelace ne revient pas sur cet enregistrement. Cette section est réservée aux administrateurs.

Les brouillons et leur historique Annuler/Rétablir sont conservés entre les onglets
et les programmes pendant l’édition. Fermer l’éditeur abandonne les modifications
non appliquées. L’historique repart à zéro après un enregistrement réussi ; il ne
rappelle pas une commande déjà envoyée à un appareil. Un programme nouvellement
créé est sélectionné automatiquement et **Définir les horaires** ouvre ses horaires.

Un programme avec vue d’ensemble radiale :

```yaml
type: custom:weekly-planner-card
program: YOUR_PROGRAM_ID
title: Salon
schedule_view: radial
show_chart: true
```

Une liste filtrée :

```yaml
type: custom:weekly-planner-card
title: Horaires
schedule_view: list
filter:
  types: [climate, cover]
```

| Option | Comportement |
|---|---|
| `type` | `custom:weekly-planner-card`. |
| `program` | Identifiant interne existant, ou nom de programme (voir ci-dessous). Une valeur non vide affiche ce programme au lieu d’appliquer les filtres. |
| `filter.types` | Domaines d’entités présents dans les programmes. Absent ou vide = tous les domaines. Les domaines inconnus restent utilisables. |
| `filter.area` | Correspondance exacte avec la pièce du programme, définie dans Général. Les pièces HA des appareils ne sont pas déduites. |
| `filter.programs` | Liste facultative d’identifiants ou de noms de programmes (voir ci-dessous), croisée avec les autres filtres. Absent = tous, futurs compris ; `[]` = aucun. |
| `title` | Titre facultatif. |
| `schedule_view` | `bars` par défaut, `list`, `radial` pour 24 h, ou `radial_12h` pour deux cercles de 12 h. Disponibles pour un programme ou une liste filtrée. |
| `show_chart` | Booléen, `true` par défaut. Actif : un bouton **Graphique du jour** sous chaque appareil sur la carte, et le graphique dans la fenêtre des horaires. Éteint : ni bouton ni graphique nulle part sur cette carte. Dans l’éditeur : « Bouton Graphique sous chaque appareil ». |
| `chart_collapsed` | Booléen, `true` par défaut : le graphique sous chaque appareil démarre fermé (`false` : ouvert). N’a d’effet que si `show_chart` est actif. Dans l’éditeur : l’interrupteur « Graphique ouvert d’office » (l’inverse). Un choix fait avec le bouton du graphique est mémorisé par navigateur, par carte et par appareil, et prime ensuite. |

**Référence YAML.** Toutes les options de l’éditeur visuel se règlent aussi dans l’éditeur de code YAML,
avec le même effet ; passer de l’un à l’autre conserve toutes les clés (même inconnues). Types : `title`,
`program`, `filter.area` = texte ; `filter.types` et `filter.programs` = listes de textes (un texte seul
vaut une liste d’un élément) ; `schedule_view` = `bars`, `list`, `radial` ou `radial_12h` ; `show_chart` et
`chart_collapsed` = booléens. Une valeur du mauvais type est ignorée et la valeur par défaut s’applique ;
une configuration qui n’est pas un mapping YAML affiche une carte d’erreur explicite. Dans l’éditeur
visuel, les interrupteurs de type et de programme écrivent `filter.programs` (et ne font qu’élargir, ou
enlever pour un type vide, `filter.types`) : une configuration YAML avec seulement `filter.types` continue
de fonctionner. Une liste `filter.programs` écrite par l’éditeur n’ajoute pas automatiquement les futurs
programmes ; utiliser **Tous les programmes** (ou omettre `filter.programs`) pour cela.

`filter.programs` et `program` acceptent un **nom** de programme en plus de son identifiant, par exemple
`filter: { programs: [Bureau, Lampe du salon] }`. Un identifiant exact est prioritaire ; sinon le nom est
comparé sans tenir compte des majuscules, des accents ni des espaces autour, et tous les programmes de ce
nom sont affichés (les doublons correspondent tous). Une entrée sans correspondance est ignorée sans erreur.
Attention : renommer un programme casse une liste basée sur son nom ; l’éditeur visuel réécrit la sélection
en identifiants (stables) au premier changement.

```yaml
type: custom:weekly-planner-card
title: Horaires                 # défaut : aucun
schedule_view: bars             # bars | list | radial | radial_12h
show_chart: true                # défaut true
chart_collapsed: true           # défaut true (replié)
filter:                         # ignoré si `program` est renseigné
  types: [climate, cover]       # défaut : tous
  area: Salon                   # défaut : toutes les pièces
  programs: [ID1, Bureau]          # défaut : tous (futurs compris)
```

Un identifiant de programme est généré par l’intégration : ce n’est ni son nom ni
un nom simplifié. Le trouver dans l’attribut `program_id` de son interrupteur ou
dans la réponse WebSocket `weekly_planner/get`. Remplacer `YOUR_PROGRAM_ID` dans
l’exemple. Les identifiants d’entités dépendent aussi de la langue et des renommages.

Le filtre Pièce propose les pièces existantes et conserve un choix devenu absent.
Définir cette pièce dans **Réglages des programmes → Général** : c’est un nom pour
regrouper les programmes, indépendant des pièces des appareils.

Les cadrans partagent les couleurs, repères horaires et marqueurs solaires des
barres. Le double cadran affiche minuit–midi à l’intérieur et midi–minuit à
l’extérieur. Un clic ou un appui long sur un cadran permet de modifier ses arcs avec les poignées.
En liste compacte, toucher une ligne déplie sa barre. La semaine se déplie à la
demande. Une modale a un bouton **Agrandir / réduire** (flèches, à côté de la croix)
qui élargit sa largeur sur ordinateur ; sur téléphone elle occupe déjà l’écran et
un balayage vers le bas sur son en-tête la ferme.

[Accueil](Home) · [Guide utilisateur](Guide-utilisateur)
