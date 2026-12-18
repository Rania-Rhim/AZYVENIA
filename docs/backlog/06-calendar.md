# Epic CAL — Calendar (Planning)

**Objectif** : un agenda local, hors ligne, relié aux documents et aux rappels.
**Décision (Q7, 2026-12-18)** : au MVP, l'agenda est **interne** à AZYVENIA, **sans aucune synchronisation** avec le calendrier système ou Google, et sans permission READ/WRITE_CALENDAR. En Phase 3 (Could) : **import en lecture seule** des événements du calendrier du téléphone (CalendarProvider, READ_CALENDAR demandée au moment de l'activation). Aucune écriture vers le calendrier système n'est prévue, ce qui évite les doublons.
**Données sensibles** : rendez-vous médicaux, juridiques.

### US-CAL-01 — Créer un événement
**En tant que** Martine
**je veux** créer un événement (titre, date, heure de début et de fin, journée entière, lieu, notes)
**afin de** planifier mes rendez-vous

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : création
  - Étant donné le formulaire
  - Quand je crée « Dentiste » le 12/01 de 10:00 à 10:30
  - Alors l'événement apparaît dans l'agenda et sur Home le jour J
- Scénario : fin avant début
  - Étant donné une fin antérieure au début
  - Quand je valide
  - Alors une erreur s'affiche. Par défaut, la fin est le début plus 1 h.
- Scénario : journée entière ou plusieurs jours
  - Étant donné un événement du 20 au 22
  - Quand je l'enregistre en « journée entière »
  - Alors il apparaît sur les 3 jours
- Scénario : fuseau horaire
  - Étant donné un événement créé à Paris à 10:00
  - Quand je voyage à New York
  - Alors il s'affiche à 4:00 heure locale. Le fuseau d'origine est conservé et affichable.
- Scénario : création depuis l'agenda
  - Étant donné la vue jour
  - Quand je touche un créneau vide
  - Alors le formulaire est pré-rempli à cette heure

**Hors périmètre** : invités, visioconférence, géocodage du lieu.
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-CAL-02 — Vue mois
**En tant que** Camille
**je veux** une vue mois indiquant les jours qui ont des événements
**afin d'**avoir une vision d'ensemble

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : affichage
  - Étant donné des événements en janvier
  - Quand j'ouvre la vue mois
  - Alors chaque jour concerné porte un indicateur. Toucher un jour affiche ses événements sous la grille.
- Scénario : navigation
  - Étant donné la vue mois
  - Quand je glisse horizontalement ou utilise les flèches
  - Alors le mois change. Un bouton « Aujourd'hui » ramène au jour courant.
- Scénario : premier jour de la semaine
  - Étant donné la locale EN-US
  - Quand j'affiche le mois
  - Alors la semaine commence le dimanche (le lundi en FR), selon la locale
- Scénario : rappels
  - Étant donné des rappels datés
  - Quand j'affiche le mois
  - Alors ils sont visibles, distingués des événements

**Hors périmètre** : —
**Questions ouvertes** : afficher les rappels dans l'agenda par défaut ?
**Notes UX / accessibilité** : chaque jour est annoncé « 12 janvier, 2 événements ». Flèches visibles en plus du glissement.

### US-CAL-03 — Vue jour
**En tant que** Martine
**je veux** une vue jour avec une timeline horaire
**afin de** voir précisément mon emploi du temps

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : chevauchement
  - Étant donné deux événements qui se chevauchent
  - Quand j'affiche le jour
  - Alors ils sont affichés côte à côte, lisibles
- Scénario : heure courante
  - Étant donné le jour courant
  - Quand j'ouvre la vue
  - Alors une ligne indique l'heure actuelle et la vue défile jusqu'à elle
- Scénario : grande police
  - Étant donné une police à 200 %
  - Quand j'ouvre la vue jour
  - Alors une liste chronologique (mode agenda) est proposée en alternative lisible

**Hors périmètre** : glisser-déposer pour déplacer un événement (Could).
**Questions ouvertes** : —
**Notes UX / accessibilité** : la timeline est souvent problématique avec TalkBack. Le mode liste doit être disponible en permanence.

### US-CAL-04 — Vue semaine
**En tant que** Camille
**je veux** une vue semaine
**afin de** planifier ma semaine

**Priorité** : Should
**Estimation** : M

**Critères d'acceptation**
- Scénario : affichage
  - Étant donné une semaine avec des événements
  - Quand j'ouvre la vue semaine
  - Alors 7 colonnes s'affichent (3 jours en portrait étroit, au choix)
- Scénario : changement de vue
  - Étant donné l'agenda
  - Quand je bascule Jour, Semaine ou Mois
  - Alors la date sélectionnée est conservée

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-CAL-05 — Événements récurrents
**En tant que** Camille
**je veux** des événements qui se répètent (quotidien, hebdomadaire avec choix des jours, mensuel, annuel)
**afin de** saisir une seule fois mes activités régulières

**Priorité** : Should
**Estimation** : L

**Critères d'acceptation**
- Scénario : hebdomadaire
  - Étant donné « Piscine » le mardi et le jeudi à 18:00
  - Quand je l'enregistre
  - Alors les occurrences apparaissent chaque mardi et jeudi
- Scénario : exception
  - Étant donné une série
  - Quand je modifie ou supprime une occurrence
  - Alors je choisis « Cette occurrence », « Celle-ci et les suivantes » ou « Toutes »
- Scénario : anniversaire au 29 février
  - Étant donné un événement annuel le 29/02
  - Quand l'année n'est pas bissextile
  - Alors il est affiché le 28/02 (règle documentée)
- Scénario : performance
  - Étant donné une série sans fin
  - Quand j'affiche n'importe quel mois
  - Alors les occurrences sont calculées à la volée (pas de matérialisation infinie)

**Hors périmètre** : —
**Questions ouvertes** : stockage au format RRULE (RFC 5545), recommandé pour l'interopérabilité future ?
**Notes UX / accessibilité** : —

### US-CAL-06 — Notifications d'événement
**En tant que** Martine
**je veux** être prévenue avant un événement (à l'heure, 10 min, 1 h, 1 jour avant)
**afin d'**arriver à l'heure

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : alerte par défaut
  - Étant donné un événement à 10:00 avec l'alerte par défaut (15 min)
  - Quand il est 9:45
  - Alors une notification s'affiche sur le canal « Événements »
- Scénario : plusieurs alertes
  - Étant donné 2 alertes (1 jour et 1 h avant)
  - Quand les échéances arrivent
  - Alors deux notifications sont émises
- Scénario : événement modifié
  - Étant donné un événement déplacé
  - Quand je l'enregistre
  - Alors les alertes sont reprogrammées
- Scénario : permissions
  - Mêmes règles que US-REM-02 et TEC-09 (notifications ; alarmes exactes via `USE_EXACT_ALARM`, repli `SCHEDULE_EXACT_ALARM` avec explication, puis alarme inexacte : Q11 décidée)

**Hors périmètre** : —
**Questions ouvertes** : alerte par défaut paramétrable dans Settings ?
**Notes UX / accessibilité** : —

### US-CAL-07 — Associer documents et rappels à un événement
**En tant que** Camille
**je veux** joindre le compromis au rendez-vous chez le notaire et ajouter un rappel « J-1 apporter les papiers »
**afin d'**avoir tout sous la main

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : liaison
  - Étant donné un événement
  - Quand j'ajoute un document lié
  - Alors il est accessible en un tap depuis l'événement et depuis sa notification
- Scénario : rappel relatif
  - Étant donné un événement
  - Quand je crée un rappel « J-1 »
  - Alors le rappel suit l'événement si celui-ci est déplacé (proposition à confirmer)

**Hors périmètre** : —
**Questions ouvertes** : le rappel relatif est-il un rappel autonome lié, ou une alerte d'événement ?
**Notes UX / accessibilité** : —

### US-CAL-08 — Modifier, supprimer, dupliquer un événement
**En tant que** Martine
**je veux** gérer mes événements
**afin de** tenir mon agenda à jour

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : suppression
  - Étant donné un événement avec des alertes
  - Quand je le supprime
  - Alors les alertes sont annulées, l'événement va dans la corbeille, et l'action peut être annulée
- Scénario : duplication
  - Étant donné un événement
  - Quand je le duplique
  - Alors une copie s'ouvre en édition, avec la date modifiable

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-CAL-09 — Vue agenda (liste)
**En tant que** Martine
**je veux** une liste chronologique de mes prochains événements et rappels
**afin de** les lire facilement, notamment avec TalkBack ou une grande police

**Priorité** : Should
**Estimation** : S

**Critères d'acceptation**
- Scénario : liste
  - Étant donné des éléments futurs
  - Quand j'ouvre la vue Agenda
  - Alors ils sont groupés par jour, avec des en-têtes (« Lundi 12 janvier »)
- Scénario : vide
  - Étant donné aucun élément futur
  - Quand j'ouvre la vue
  - Alors « Aucun événement à venir » s'affiche, avec une action de création

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : en-têtes de jour annoncés comme titres.
