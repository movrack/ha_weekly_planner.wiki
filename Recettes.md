# Recettes

Des exemples prêts à recopier, une recette par page.

## Le mode de la maison

Home Assistant choisit le mode à votre place, et tous les programmes suivent. Weekly Planner ne change
jamais le mode lui-même ([Modes](Modes)) : le mode est l'état d'un `input_select` (ou `select`), et
c'est une **automatisation** qui le déplace. Un capteur ne peut pas être le sélecteur : il **pilote** le
sélecteur.

- [Jour travaillé ou jour de congé](Recette-jour-travaille)
- [Vacances scolaires](Recette-vacances-scolaires)
- [Plusieurs capteurs, un seul ordre de priorité](Recette-plusieurs-capteurs)
- [Absent quand personne n'est à la maison](Recette-absent)
- [Ne pas écrire deux fois la même semaine](Recette-memes-horaires)

## Jours fériés et congés

- [Un interrupteur « Jour férié »](Recette-interrupteur-jour-ferie)
- [Un capteur « jour férié ou congé scolaire »](Recette-capteur-jour-ferie)

## Plusieurs programmes sur le même appareil

- [Superposer deux programmes : les priorités](Priorites)
- [Garde alternée des enfants](Recette-garde-alternee)
- [Réduire le chauffage pendant les heures de pointe](Recette-heures-de-pointe)

## Avant une recette avec les modes

1. Créez le sélecteur : **Paramètres → Appareils et services → Entrées → Créer une entrée → Liste
   déroulante**. Exemple : `input_select.mode_maison` avec les options utilisées dans la recette
   (ici `Jour travaillé`, `Jour de congé`, `Vacances scolaires`).
2. Choisissez-le dans **Paramètres → Appareils et services → Weekly Planner → Configurer →
   Réglages → Mode et jour férié → Sélecteur de mode**, puis le mode par défaut.
3. Dans l'écran des horaires de chaque programme, donnez des horaires à chaque mode. Les noms
   doivent être **exactement** les options du sélecteur.
4. Créez l'automatisation de la recette. Testez d'abord en changeant le sélecteur à la main : la
   carte affiche **Mode : …** et les appareils suivent.

À savoir : un changement de mode recalcule le réglage de l'heure courante. Il ne rejoue pas le
passé, n'active pas un programme en pause et ne saute pas ses conditions.

## Pièges des modes

- **Les noms ne correspondent pas** : une option écrite `Jour de Congé` n'utilise pas les horaires
  de `Jour de congé`. Copiez les noms.
- **Deux automatisations sur le même sélecteur** : la dernière qui s'exécute gagne. Gardez une
  automatisation par sélecteur.
- **Un changement manuel est écrasé** au prochain changement d'un capteur. Pour garder un choix
  manuel, ajoutez une condition à l'automatisation (par exemple un `input_boolean` « mode manuel »).
- **Un capteur `unavailable` ou `unknown` change le mode** : Weekly Planner ne garde le dernier mode
  valide que lorsque c'est le **sélecteur** qui est indisponible. Un capteur qui passe à `unavailable`
  déclenche l'automatisation, et dans les modèles ci-dessus il n'est pas `on` : la branche « sinon » est
  choisie et le sélecteur change réellement (par exemple vers « Jour de congé »). Pour l'éviter, ajoutez
  une condition qui laisse passer seulement les états utiles, après `triggers:` :

  ```yaml
  conditions:
    - condition: template
      value_template: >-
        {{ not is_state('binary_sensor.workday_sensor', 'unavailable')
           and not is_state('binary_sensor.workday_sensor', 'unknown') }}
  ```

  Avec plusieurs capteurs ([Plusieurs capteurs](Recette-plusieurs-capteurs)), testez chacun de la même façon. Au démarrage, la branche
  `homeassistant: start` peut s'exécuter avant que les capteurs soient prêts : la même condition évite
  alors un mauvais mode jusqu'au prochain changement du capteur.
