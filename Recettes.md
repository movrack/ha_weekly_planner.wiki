Français

# Recettes

Testée avec la version 0.31.0. <!-- VERSION : numéro à confirmer à la publication -->

Des exemples de maison réelle, à recopier : une recette par page, avec ses étapes dans l’ordre. Les noms d’entités
(`climate.salon`, `sensor.pluviometre_24h`…) sont des exemples : mettez ceux de votre installation.

## Chauffage, volets, eau et jardin

- [Chauffage : la semaine et le week-end](Recette-chauffage-semaine-weekend) : 19 °C en semaine, 20 °C le
  week-end, 16 °C la nuit.
- [Volets : lever et coucher du soleil, grasse matinée le week-end](Recette-volets-soleil)
- [Volets d’été anti-chaleur](Recette-volets-ete) : volets sud à 30 % de midi à 18 h les jours chauds.
- [Chauffe-eau en heures creuses](Recette-chauffe-eau)
- [Arrosage du jardin](Recette-arrosage) : trois matins par semaine, pas les jours de pluie.
- [Chambre d’enfant : une veilleuse la nuit](Recette-veilleuse-enfant)
- [Voiture préchauffée le samedi avant le club](Recette-voiture-chauffee) : à 10 h 30, sous 10 °C dehors.
- [Anticipation du chauffage pour être à la bonne température à l’heure](Recette-anticipation-chauffage) : IHP calcule l’avance.
- [Le thermostat du bureau lu par Intelligent Heating Pilot](Recette-planning-publie) : IHP calcule l’avance,
  Weekly Planner reste l’exécutant.

## Le mode de la maison

Home Assistant choisit le mode à votre place, et tous les programmes suivent. Weekly Planner ne change jamais le mode
lui-même ([Le sélecteur de mode](Configuration#le-sélecteur-de-mode)) : le mode est l’état d’un `input_select`
(ou `select`), et c’est une **automatisation** qui le déplace. Un capteur ne peut pas être le sélecteur : il
**pilote** le sélecteur.

- [Jour travaillé ou jour de congé](Recette-jour-travaille)
- [Vacances scolaires](Recette-vacances-scolaires)
- [Plusieurs capteurs, un seul ordre de priorité](Recette-plusieurs-capteurs) (avec
  [les pièges des modes](Recette-plusieurs-capteurs#les-pièges-des-modes))
- [Absent quand personne n’est à la maison](Recette-absent)
- [Vacances : la maison en veille](Recette-vacances-veille) : hors gel, volets fermés, lumières de présence.

## Jours fériés et congés

- [Un interrupteur « Jour férié »](Recette-interrupteur-jour-ferie)
- [Un capteur « jour férié ou congé scolaire »](Recette-capteur-jour-ferie)

## Plusieurs programmes sur le même appareil

- [Les priorités : quel programme commande l’appareil](Priorites), avec l’exemple du
  [télétravail](Priorites#un-exemple-réel--le-télétravail) (le bureau à 21 °C les jours de télétravail).
- [Garde alternée des enfants](Recette-garde-alternee)
- [Réduire le chauffage pendant les heures de pointe](Recette-heures-de-pointe)

## Avant une recette avec les modes

1. Créer le sélecteur : **Paramètres → Appareils et services → Entrées → Créer une entrée → Liste déroulante**.
   Exemple : `input_select.mode_maison` avec les options utilisées dans la recette (ici `Jour travaillé`,
   `Jour de congé`, `Vacances scolaires`).
2. Le choisir dans **Paramètres → Appareils et services → Weekly Planner → Configurer → Réglages → Mode et jour
   férié → Sélecteur de mode (facultatif)**, puis le **Mode par défaut**.
3. Sur la carte, pour chaque programme, **Modifier**, **Mode** : donner des horaires à chaque mode. Les noms doivent
   être **exactement** les options du sélecteur ([Des horaires selon le mode](Guide-modes)).
4. Créer l’automatisation de la recette. Tester d’abord en changeant le sélecteur à la main : la carte affiche
   **Mode : …** et les appareils suivent.

À savoir : un changement de mode recalcule le réglage de l’heure courante. Il ne rejoue pas le passé, n’active pas un
programme en pause et ne saute pas ses conditions.

[Accueil](Home) · [Guide : je veux…](Guide-utilisateur)
