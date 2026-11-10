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

## Lancer une séquence avec des délais

Un horaire porte une seule action pour un seul appareil. Pour enchaîner plusieurs étapes avec des délais
(par exemple à 07:39 allumer un ampli, puis une minute plus tard régler le volume et lancer un morceau),
gardez la séquence dans un **script** Home Assistant et laissez le programme le démarrer. Un script est
l’objet natif d’une liste ordonnée d’actions : il accepte `delay`, `wait_template`, `wait_for_trigger` et
`repeat`.

1. Dans Home Assistant, créer le script, par exemple `script.reveil_musical` :

   ```yaml
   sequence:
     - action: media_player.turn_on
       target: { entity_id: media_player.exemple_ampli }
     - delay: "00:01:00"
     - action: media_player.volume_set
       target: { entity_id: media_player.exemple_ampli }
       data: { volume_level: 0.44 }
     - action: music_assistant.play_media
       target: { entity_id: media_player.exemple_ampli }
       data: { media_id: "Liste exemple", media_type: playlist }
   ```

   Une étape qui demande du texte libre, comme le nom du morceau, reste dans le script : l’éditeur d’action
   masque les services qui demandent du texte brut, mais un script n’a pas cette limite.
2. Dans le programme, ajouter l’entité `script.*` comme appareil et autoriser `script.turn_on` dans ses
   actions proposées.
3. Créer un réglage qui appelle `script.turn_on`, sans heure de fin (un démarrage ponctuel).
4. Ajouter un horaire à l’heure voulue, par exemple 07:39, sur les jours voulus.

Une automatisation sans déclencheur fonctionne de la même façon : autoriser `automation.trigger` et le
programme exécute ses actions à l’heure de l’horaire. Pour attendre un état plutôt qu’un délai fixe, utilisez
`wait_template` dans le script (par exemple jusqu’à ce que le lecteur soit au repos).

Weekly Planner ne fait que démarrer le script. Une fois lancée, la séquence appartient à Home Assistant :
elle n’est pas affichée étape par étape sur la carte, elle n’est pas annulée quand le programme est mis en
pause ou quand le mode change, et l’option `mode` du script (`single`, `restart`, `queued`) décide ce que
fait un second démarrage. Les services du domaine `homeassistant` et de quelques autres restent réservés aux
administrateurs ; `script` et `automation` n’en font pas partie.

## Limites de vérification

Les contrôles automatisés couvrent la découverte des métadonnées, les domaines inconnus, les restrictions
de services, les cibles explicites et les sources dynamiques. Ces exemples ne prétendent pas à un essai
physique d’un thermostat ou d’un volet précis. Remplacer les identifiants d’exemple par les vrais.
Voir le [README des intégrateurs](https://github.com/movrack/ha_weekly_planner/blob/develop/README.md) et la [référence des modes](Modes).


[Accueil](Home) · [Intégrateurs](Integrateurs) · [Modes](Modes)
