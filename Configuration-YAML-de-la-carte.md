# Configuration YAML de la carte

Toutes les options de la carte, avec leur valeur par défaut. L’éditeur visuel et le YAML donnent le même résultat.


L’éditeur distingue deux portées :

- **Affichage de la carte** : titre, programme ou filtres, vue et visibilité du graphique. Le bouton Enregistrer de Lovelace conserve ces choix pour cette carte.
- **Réglages des programmes** : données partagées par toutes les cartes. **Appliquer au programme** enregistre immédiatement dans l’intégration. Annuler ensuite l’éditeur Lovelace ne revient pas sur cet enregistrement. Elle se trouve dans le panneau **Programmes** de la barre latérale, ouvert à toute personne qui peut modifier.

Les brouillons et leur historique Annuler/Refaire sont conservés entre les onglets
et les programmes pendant l’édition. Fermer l’éditeur abandonne les modifications
non appliquées. L’historique repart à zéro après un enregistrement réussi ; il ne
rappelle pas une commande déjà envoyée à un appareil. Un programme nouvellement
créé est sélectionné automatiquement et **Définir les horaires** ouvre ses horaires.

Les exemples de cartes sont dans le [README](https://github.com/movrack/ha_weekly_planner/blob/main/README.fr.md#exemples).

| Option | Comportement |
|---|---|
| `type` | `custom:weekly-planner-card`. |
| `program` | Identifiant interne existant, ou nom de programme (voir ci-dessous). Une valeur non vide affiche ce programme au lieu d’appliquer les filtres. |
| `filter.types` | Domaines d’entités présents dans les programmes. Absent ou vide = tous les domaines. Les domaines inconnus restent utilisables. |
| `filter.area` | Une pièce (un texte) ou plusieurs pièces (une liste de textes) ; un programme est montré quand sa pièce correspond à l’une d’elles. La pièce d’un programme est définie dans Général. Les écritures d’une même pièce sont regroupées (majuscules, accents, `_` et `-` ignorés) et un texte qui est l’identifiant ou le nom d’une pièce Home Assistant affiche le nom de cette pièce : `bureau`, `Bureau` et `chambre_celine_manu` apparaissent comme **Bureau** et **Chambre Céline Manu**. Choisir une telle pièce enregistre son identifiant, sinon le texte ; une ancienne valeur sélectionne toujours la bonne pièce. Rien de ce qui est enregistré dans les programmes ne change, et les pièces HA des appareils ne sont pas déduites. |
| `filter.programs` | Liste facultative d’identifiants ou de noms de programmes (voir ci-dessous), croisée avec les autres filtres. Absent = tous, futurs compris ; `[]` = aucun. |
| `title` | Titre facultatif. |
| `schedule_view` | `bars` par défaut, `list`, `radial` pour 24 h, `radial_12h` pour deux cercles de 12 h, `compare` (**Comparateur** : un jour à la fois pour toute la carte (une rangée de puces de jours, aujourd’hui par défaut, un seul choix), une barre par appareil, tous programmes mélangés dans l’ordre de `sort` et `order` ; une barre ou un titre de jour ouvre ce jour dans la fenêtre des horaires par un appui long (souris aussi) ou Entrée ou Espace, jamais par un simple clic ; une icône en haut à droite ouvre le choix du programme à modifier ; les barres d’un programme en pause sont grisées et disent « en pause » ; une puce **Jour férié** après dimanche, grisée quand aucun programme de la carte n’a de jour férié) ou `times` (**Horaires du jour** : la journée d’aujourd’hui en liste, une ligne par période avec son réglage, sa fin et un repère « Maintenant » ; l’icône calendrier de l’en-tête ouvre la journée dans la fenêtre des horaires). Disponibles pour un programme ou une liste filtrée. |
| `sort` | Ordre de la liste : `type` (défaut : par type A→Z puis par nom ; types nommés par Home Assistant, avec un petit titre chacun), `area` (par pièce A→Z avec titres, programmes sans pièce sous « Autres »), `name` (A→Z) ou `custom` (la liste `order`). Le premier appareil d’un programme donne son type. |
| `order` | Avec `sort: custom` : identifiants de programmes dans l’ordre voulu. Réglé dans l’éditeur (poignée ou boutons monter/descendre). Un programme absent de la liste passe à la fin (par type puis nom) ; un identifiant inconnu est ignoré. |
| Format de l’heure | Pas d’option : la carte suit le réglage 12 h ou 24 h de votre profil Home Assistant (12 h affiche am/pm, « minuit » et « midi » ; les champs d’heure de l’éditeur d’horaire affichent l’heure choisie, par exemple « = 10:30 pm », en dessous). |
| `show_chart` | Booléen, `true` par défaut. Actif : un bouton **Graphique du jour** sous chaque appareil sur la carte, et le graphique dans la fenêtre des horaires. Éteint : ni bouton ni graphique nulle part sur cette carte. Dans l’éditeur : « Bouton Graphique sous chaque appareil ». |
| `show_group_labels` | Booléen, `true` par défaut. Vue Comparaison triée par `type` ou `area` avec deux groupes ou plus : le nom du type (ou de la pièce) est affiché au-dessus de chaque groupe. Éteint : seul un petit espace sépare les groupes. Sans effet avec un seul groupe, avec les autres vues ou avec le tri par nom ou personnalisé. Dans l’éditeur : « Afficher les noms de type » (grisé avec sa raison quand il n’a pas d’effet). |
| `show_schedule_list` | Booléen, `false` par défaut. Actif : sous les barres, le cadran 24 h et le double cadran 12 h de chaque programme (et appareil), une liste **Horaires** montre la journée d’aujourd’hui comme **Horaires du jour**, entre le graphique principal et les boutons Semaine et Graphique du jour. Toujours visible, sans repli. Une ligne ouvre son horaire par un appui long (souris aussi) ou Entrée ou Espace, jamais par un simple clic (un rappel dit comment faire), et seulement quand la modification est permise. Absente de la liste compacte, de **Comparateur** et de **Horaires du jour**. Dans l’éditeur : « Afficher les horaires ». |
| `show_week_button` | Booléen, `true` par défaut. Actif : un bouton **Semaine** sous chaque appareil sur la carte. Éteint : plus de bouton Semaine sur la carte ; la fenêtre des horaires garde sa semaine. Dans l’éditeur : « Bouton Semaine ». L’ancienne clé `show_week` reste ignorée. |
| `week_collapsed` | Booléen, `true` par défaut : la semaine sous chaque appareil démarre repliée (`false` : ouverte). N’a d’effet que si `show_week_button` est actif. Dans l’éditeur : l’interrupteur « Semaine ouverte par défaut » (l’inverse). Un clic sur le bouton Semaine l’ouvre ou la replie ; le navigateur mémorise ce choix par carte et par appareil, et il prime ensuite. |
| `chart_collapsed` | Booléen, `true` par défaut : le graphique sous chaque appareil démarre fermé (`false` : ouvert). N’a d’effet que si `show_chart` est actif. Dans l’éditeur : l’interrupteur « Graphique ouvert par défaut » (l’inverse). Un choix fait avec le bouton du graphique est mémorisé par navigateur, par carte et par appareil, et prime ensuite. |

**Référence YAML.** Toutes les options de l’éditeur visuel se règlent aussi dans l’éditeur de code YAML,
avec le même effet ; passer de l’un à l’autre conserve toutes les clés (même inconnues). Types : `title`,
`program` = texte ; `filter.area`, `filter.types` et `filter.programs` = listes de textes (un texte seul
vaut une liste d’un élément) ; `schedule_view` = `bars`, `list`, `radial`, `radial_12h`, `times` ou `compare` ; `sort` = `type`, `area`, `name` ou `custom` ; `order` = liste de textes ; `show_chart` et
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
schedule_view: bars             # bars | list | radial | radial_12h | times | compare
sort: type                      # type | area | name | custom (défaut type)
order: []                       # identifiants de programmes, si sort vaut custom
show_chart: true                # défaut true
show_week_button: true          # défaut true
show_group_labels: true         # défaut true
show_schedule_list: false       # défaut false
chart_collapsed: true           # défaut true (replié)
week_collapsed: true            # défaut true (replié)
filter:                         # ignoré si `program` est renseigné
  types: [climate, cover]       # défaut : tous
  area: Salon                   # défaut : toutes les pièces ; un texte ou une liste : [Salon, Bureau]
  programs: [ID1, Bureau]          # défaut : tous (futurs compris)
```

Un identifiant de programme est généré par l’intégration : ce n’est ni son nom ni
un nom simplifié. Le trouver dans l’attribut `program_id` de son interrupteur ou
dans la réponse WebSocket `weekly_planner/get`. Remplacer l’identifiant
d’exemple ci-dessus par un vrai identifiant. Les identifiants d’entités dépendent aussi de la langue et des renommages.

Le filtre Pièce propose les pièces existantes (une ligne par pièce, avec le nom de la pièce Home Assistant quand le texte en désigne une) et conserve un choix devenu absent.
Définir cette pièce dans **Réglages des programmes → Général** : c’est un nom pour
regrouper les programmes, indépendant des pièces des appareils.

Les cadrans affichent les mêmes horaires que les barres et ouvrent le même éditeur. Ils partagent les couleurs, repères horaires et marqueurs solaires des
barres. Le double cadran affiche minuit–midi à l’intérieur et midi–minuit à
l’extérieur. Un simple clic ne modifie jamais : un appui long (doigt ou souris) sur un cadran ou une barre permet de modifier ses arcs avec les poignées.
En liste compacte, toucher une ligne déplie sa barre. Chaque appareil tient sur deux lignes (son nom, puis en petit la prochaine action et son heure) ; le premier mot commun à tous les appareils d’un groupe est retiré. La semaine se déplie à la
demande. Une fenêtre a un bouton **Agrandir / réduire** (flèches, à côté de la croix)
qui l’élargit sur ordinateur ; sur téléphone elle occupe déjà l’écran et
un balayage vers le bas sur son en-tête la ferme.

## Sources complémentaires du graphique

Dans la fenêtre des horaires, ouvrez **Options du graphique** sous le graphique d’un appareil pour ajouter une entité Home Assistant. Un état numérique
donne une courbe ; les autres états apparaissent sur une bande nommée, avec des cases pour les états à mettre en évidence.
Plusieurs états peuvent être cochés. Les observations inconnues ou indisponibles laissent des interruptions ; aucune donnée
réelle n’est dessinée dans le futur. Les sources suivent le déplacement et le zoom du graphique.

Les choix s’enregistrent automatiquement dans Home Assistant pour ce programme et cet appareil, et sont partagés par ses
cartes et la fenêtre des horaires, indépendamment du jour ou du mode. Replier les options laisse les tracés visibles.
Retirer une source enlève seulement son affichage. Ces options ne commandent jamais un appareil et sont verrouillées en lecture seule.

Les courbes de même unité partagent une échelle. Trois unités différentes au plus : l’échelle principale à gauche et deux à
droite, chacune dans la couleur de sa première courbe. Retirez une source d’une autre unité avant d’ajouter une quatrième unité.
Seul l’état de l’entité complémentaire est lu ; ses attributs ne sont pas proposés comme sources numériques.
