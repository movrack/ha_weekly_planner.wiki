# Actions natives des entités

Weekly Planner découvre les services et leurs champs à partir des métadonnées de Home Assistant
et des attributs de l’entité. Il n’a aucun catalogue de marques ou de types d’appareils pris en charge.
L’interface appelle « appareils » les entités programmées ; ce sont toujours des identifiants d’entités HA.

## Choisir les commandes proposées

Dans les réglages d’un programme, **Appareils → Actions proposées** sélectionne les services offerts
pour chaque appareil. Un nouvel appareil démarre avec `restrict_services: true` et
`allowed_services: []` : aucune commande n’est cochée. À la création, l’interface invite à choisir
les commandes (avec les descriptions de HA) ; on peut aussi les choisir plus tard dans Appareils.
Une liste `allowed_services` non vide limite l’appareil à ces services. Les listes vides
ou absentes, sans `restrict_services`, restent sans restriction. Les scènes sont à part de ce filtre.
Une action configurée est conservée pour l’édition si les métadonnées disparaissent ; cela ne rend pas
exécutable un service devenu indisponible.

Les champs non pris en charge sont masqués d’après les métadonnées du service, les fonctions
prises en charge et les attributs. Les services qui demandent du texte ou un objet brut ne sont pas
proposés. Les domaines inconnus restent utilisables si HA expose des services compatibles.

## Préréglages d’un thermostat

Sélectionner le thermostat, autoriser son action de préréglage et créer un réglage avec
`climate.set_preset_mode`. Les choix viennent de l’attribut `preset_modes` de l’entité réelle :
Éco, Confort ou Boost n’apparaissent que si l’entité les expose. Les modes HVAC sont une action
distincte. Un préréglage absent n’est jamais inventé.

## Rappeler la position favorite d’un volet

Un bouton de position favorite exécute une action ; il n’expose pas forcément le pourcentage mémorisé.
Pour l’utiliser tout en gardant le volet dans le programme :

1. Créer ou modifier un réglage ; sous **Options avancées** de l’éditeur d’action, choisir **Une autre entité** comme cible de l’action.
2. Sélectionner le bouton exposé par HA et son action `button.press`.
3. Vérifier que ce service est coché dans les actions proposées de l’appareil du programme.
4. Programmer le réglage sans fin, pour un appui unique.

```json
{"kind":"service","service":"button.press","target_entity_id":"button.example_favourite"}
```

Services et champs sont découverts à partir de cette cible réelle. `target_entity_id` est la seule
façon de changer la cible : ne jamais rediriger par `data` ou `data_sources`. Si l’intégration expose
plutôt un script ou un service ciblé, utiliser cette action. Une position fixe appelle le service de
position avec un pourcentage ; elle ne rappelle pas la favorite du moteur. Stop n’est pas supposé
signifier Favorite. Si HA n’expose aucune action correspondante, Weekly Planner ne peut pas l’inventer.

## Lire une valeur dans une entité

Pour un champ de service, sous **Options avancées** de l’éditeur d’action, choisir **Valeur d’une entité**, puis la source, puis son état ou un attribut.
L’aperçu montre la valeur actuelle ; l’exécution la relit. Par exemple, un assistant peut fournir
la position d’un volet :

```json
{"kind":"service","service":"cover.set_cover_position","data_sources":{"position":{"entity_id":"input_number.example_position","type":"number"}}}
```

Sans `attribute`, l’état de l’entité est lu ; avec `attribute`, c’est cet attribut. Les types de source
sont `number`, `boolean`, `string` et `native` ; l’éditeur choisit le type d’après le champ du service.
Une valeur invalide, absente ou indisponible produit une erreur d’action, jamais une valeur fixe de
remplacement silencieuse. Changer une source ne déclenche pas à lui seul une action programmée.
Les sources fournissent des valeurs de champs, pas des cibles.

## Activer une automatisation pendant une plage horaire

1. Ajouter l’entité `automation.*` et autoriser `automation.turn_on` et `automation.turn_off`.
2. Créer les réglages Activée et Désactivée avec ces services.
3. Choisir Désactivée comme réglage **Le reste du temps** de l’entité.
4. Ajouter une plage bornée, par exemple 18:00–23:00, avec Activée.

Cela active ses déclencheurs pendant la plage ; cela ne lance pas l’automatisation maintenant
(`automation.trigger` est une autre action). Les actions déjà en cours suivent l’option `stop_actions`
de HA à la désactivation. Priorités, conditions, pause globale et réapplication suivent les règles
habituelles du programme. Vacances est un mode hebdomadaire ordinaire, distinct de l’interrupteur
de pause globale.

## Limites de vérification

Les contrôles automatisés couvrent la découverte des métadonnées, les domaines inconnus, les restrictions
de services, les cibles explicites et les sources dynamiques. Ces exemples ne prétendent pas à un essai
physique d’un thermostat ou d’un volet précis. Remplacer les identifiants d’exemple par les vrais.
Voir le [README des intégrateurs](https://github.com/movrack/ha_weekly_planner/blob/develop/README.md) et la [référence des modes](Modes).


[Accueil](Home) · [Intégrateurs](Integrateurs) · [Modes](Modes)
