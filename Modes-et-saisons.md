# Modes de programme

Weekly Planner appelle **modes** les anciennes saisons. Chaque mode est une semaine d’horaires
indépendante : Maison, Dehors, Vacances, Hiver ou tout nom choisi. Vacances est un mode ordinaire.
Un nom n’attribue ni date ni comportement automatique. Un seul mode est actif par programme.

Les données stockées (`profiles`, identifiants de profil) et les identités des entités HA restent
compatibles avec les configurations existantes ; changer le vocabulaire affiché ne renomme aucun
identifiant d’entité.

## Réglages partagés et horaires indépendants

Chaque mode possède ses sept listes de plages (heures, jours, références de réglages). Un nouveau mode
démarre vide ; copier crée des plages indépendantes : modifier les heures copiées ne change pas la source.

Les appareils, les réglages par défaut (« Le reste du temps »), les valeurs propres à un appareil,
les services autorisés, les conditions, la priorité et les options activé/réappliquer sont partagés
par le programme. Les réglages sont globaux : copier un mode ne copie pas ses réglages. Changer un
réglage partagé touche tous les horaires qui l’utilisent.

Un mode vide ne veut pas dire qu’un appareil est éteint : le défaut partagé peut encore s’appliquer.
Configurer explicitement l’action voulue plutôt que de se fier à un nom.

## Préparer un mode sans l’activer

1. Modifier la carte du tableau de bord, ouvrir **Réglages des programmes** et choisir le programme.
2. Ouvrir **Modes**, ajouter ou copier un mode et lui donner un nom distinct.
3. Choisir **Appliquer au programme** pour enregistrer.
4. Sélectionner **Mode à modifier**, puis **Modifier les horaires de ce mode**.

Modifier des horaires inactifs n’active pas ce mode et ne réapplique pas les actions du mode actif.
Les noms sont non vides, uniques dans le programme, 40 caractères au plus. Le mode actif ne peut pas
être supprimé. Les réglages appliqués touchent toutes les cartes qui utilisent le programme ;
annuler l’éditeur de la carte ne les annule pas.

## Choisir le mode actif

Sous **Choisir le mode** :

- **Manuellement** : **Mode actif — change tout de suite** change le mode en cours sans Appliquer.
  Annuler le brouillon ne rétablit pas l’ancien mode actif.
- **Depuis une entité** : choisir une entité HA existante et associer ses états bruts aux modes du
  programme (par exemple l’état Vacances d’un sélecteur de la maison au mode Vacances), puis appliquer.

Aucun état d’alarme ni type de sélecteur n’est exigé : toute entité externe convient. Si son état est
indisponible ou sans association, le dernier mode valide reste actif. Les entités de Weekly Planner
ne peuvent pas servir de source (pas de boucle). Tant qu’un programme suit une entité externe, changer
cette entité plutôt que forcer le mode ici.

L’entité `select` du programme garde son identité et propose les noms de modes. En manuel,
`select.select_option` peut activer un mode ; utiliser l’identifiant réel et le nom exact de l’option.
Mettre à jour les automatisations qui s’appuient sur un nom si le mode est renommé. Il n’existe pas
de service `weekly_planner.set_profile`.

## Activation, priorité et suspension

Activer un mode recalcule l’action pour l’heure actuelle sans rejouer les actions passées. Les options
de réapplication décident si l’action courante est envoyée ; les actions uniques passées ne sont pas
rejouées. L’activation n’active pas un programme désactivé et ne contourne pas ses conditions.
Pour un appareil partagé, la priorité habituelle s’applique : le plus petit numéro l’emporte parmi les
programmes éligibles ; les modes n’ajoutent aucune priorité.

**Tous les programmes en pause** est un contrôle global distinct, autrefois nommé Vacances. Son identité
stockée est conservée. Il suspend les programmes et ne signifie ni « activer le mode Vacances » ni
« éteindre tous les appareils ».

[Accueil](Home) · [Guide utilisateur](Guide-utilisateur) · [Actions génériques](Actions-generiques)
