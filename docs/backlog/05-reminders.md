# Epic REM — Reminders

**Objectif** : être prévenu au bon moment, de façon fiable, même hors ligne et après redémarrage.
**Exemples** : renouvellement d'un document, fin de garantie, paiement d'une facture, rendez-vous, renouvellement d'abonnement.
**Prérequis techniques** : TEC-09 (alarmes), permission POST_NOTIFICATIONS (Android 13 et plus), alarmes exactes (`USE_EXACT_ALARM`, repli `SCHEDULE_EXACT_ALARM` puis alarme inexacte : Q11 décidée).
**Modèle (Q12 décidée)** : un **Rappel** est une notification datée, rattachée à n'importe quel élément (document, événement, note ; tâche en Phase 3) par un lien générique **type + id** prévu dans le schéma Room dès le MVP (TEC-05). La **Tâche** (Phase 3) reste une notion distincte : un élément à accomplir, qui peut porter des rappels.

### US-REM-01 — Créer un rappel ponctuel
**En tant que** Camille
**je veux** créer un rappel avec un titre, une date, une heure et une note optionnelle
**afin d'**être notifiée au bon moment

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : création
  - Étant donné le formulaire
  - Quand je saisis « Payer facture EDF » le 05/01/2027 à 9:00
  - Alors le rappel est enregistré et programmé
- Scénario : date passée
  - Étant donné une date et une heure passées
  - Quand je valide
  - Alors un avertissement s'affiche : « Cette date est passée. Créer quand même ? » Le rappel est alors créé en état « En retard ».
- Scénario : saisie rapide
  - Étant donné le formulaire
  - Quand je choisis un raccourci (« Ce soir », « Demain matin », « Dans 1 semaine »)
  - Alors la date et l'heure sont pré-remplies (heures configurables)
- Scénario : sans heure
  - Étant donné un rappel sans heure précise
  - Quand je l'enregistre
  - Alors il est notifié à l'heure par défaut (9:00, modifiable dans Settings)

**Hors périmètre** : rappels géolocalisés (Could, Phase 3).
**Questions ouvertes** : heure par défaut ?
**Notes UX / accessibilité** : TimePicker en mode saisie clavier disponible.

### US-REM-02 — Recevoir une notification locale
**En tant que** Martine
**je veux** recevoir une notification à l'heure du rappel, avec des actions
**afin d'**agir sans ouvrir l'app

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : déclenchement
  - Étant donné un rappel à 9:00
  - Quand il est 9:00 (téléphone verrouillé, mode Doze, mode avion)
  - Alors une notification s'affiche (titre, note, élément lié) à ± 1 min si les alarmes exactes sont disponibles (`USE_EXACT_ALARM`, ou `SCHEDULE_EXACT_ALARM` accordée). Sinon, elle s'affiche dans une fenêtre de quelques minutes, et Reminders l'indique (TEC-09).
- Scénario : actions
  - Étant donné la notification
  - Quand je touche « Fait » ou « Reporter (1 h) »
  - Alors l'état est mis à jour sans ouvrir l'app
- Scénario : tap
  - Étant donné la notification
  - Quand je la touche
  - Alors le détail du rappel (ou de l'élément lié) s'ouvre
- Scénario : permission refusée (Android 13 et plus)
  - Étant donné POST_NOTIFICATIONS refusée
  - Quand je crée mon premier rappel
  - Alors une explication contextuelle s'affiche, puis la demande système. En cas de refus définitif, une bannière persistante dans Reminders propose « Activer dans les paramètres ».
- Scénario : canal désactivé
  - Étant donné que l'utilisateur a désactivé le canal « Rappels » dans les paramètres système
  - Quand j'ouvre Reminders
  - Alors une bannière signale que les rappels ne seront pas affichés
- Scénario : redémarrage
  - Étant donné des rappels futurs
  - Quand le téléphone redémarre
  - Alors ils sont reprogrammés (TEC-09)

**Hors périmètre** : alarmes plein écran ou sonneries persistantes.
**Questions ouvertes** : aucune. Q11 décidée (voir TEC-09). Le contenu est masqué sur l'écran de verrouillage par défaut (visibilité PRIVATE avec version publique « Rappel AZYVENIA »), réglable dans SET-06.
**Notes UX / accessibilité** : canaux distincts (Rappels importants, Rappels, Événements), réglables par l'utilisateur.

### US-REM-03 — Rappels récurrents
**En tant que** Camille
**je veux** créer un rappel qui se répète (tous les jours, chaque semaine, chaque mois, chaque année, ou tous les N jours, semaines ou mois)
**afin de** gérer les paiements et renouvellements réguliers

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : mensuel
  - Étant donné un rappel « Loyer » le 1er de chaque mois
  - Quand je le marque « Fait » pour janvier
  - Alors l'occurrence de février est programmée
- Scénario : fin de mois
  - Étant donné un rappel mensuel le 31
  - Quand le mois a 30 jours
  - Alors il se déclenche le dernier jour du mois
- Scénario : fin de récurrence
  - Étant donné une récurrence « jusqu'au 31/12/2027 » ou « 12 fois »
  - Quand la limite est atteinte
  - Alors aucune nouvelle occurrence n'est créée
- Scénario : modification
  - Étant donné un rappel récurrent
  - Quand je le modifie
  - Alors je choisis « Cette occurrence » ou « Toutes les suivantes »
- Scénario : occurrence manquée
  - Étant donné une occurrence non traitée
  - Quand la suivante arrive
  - Alors l'ancienne reste dans « En retard » et la suivante est quand même programmée

**Hors périmètre** : règles complexes (2e mardi du mois) : Could, au format RRULE.
**Questions ouvertes** : —
**Notes UX / accessibilité** : la récurrence est exprimée en langage clair (« Tous les mois le 1er »).

### US-REM-04 — Priorités
**En tant que** Camille
**je veux** attribuer une priorité (Haute, Normale, Basse)
**afin de** distinguer l'urgent et le secondaire

**Priorité** : Should
**Estimation** : XS

**Critères d'acceptation**
- Scénario : priorité haute
  - Étant donné un rappel de priorité haute
  - Quand il se déclenche
  - Alors il passe par le canal « Rappels importants » (importance élevée) et est mis en évidence dans les listes
- Scénario : tri
  - Étant donné une liste
  - Quand je trie par priorité
  - Alors les rappels de priorité haute apparaissent en premier

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : la priorité est indiquée par une icône et un texte, jamais par la couleur seule.

### US-REM-05 — Liste des rappels et historique
**En tant que** Martine
**je veux** voir mes rappels à venir, en retard et terminés
**afin de** suivre ce qui a été fait

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : sections
  - Étant donné l'écran Reminders (dans Planning)
  - Quand je l'ouvre
  - Alors je vois les sections En retard, Aujourd'hui, À venir, et un accès à Historique
- Scénario : historique
  - Étant donné des rappels marqués « Fait »
  - Quand j'ouvre l'historique
  - Alors ils sont listés avec la date à laquelle ils ont été faits, et je peux les réactiver
- Scénario : vide
  - Étant donné aucun rappel
  - Quand j'ouvre Reminders
  - Alors une invite explique comment créer un rappel, y compris depuis un document

**Hors périmètre** : —
**Questions ouvertes** : durée de conservation de l'historique ?
**Notes UX / accessibilité** : —

### US-REM-06 — Rappel lié à un document, une note ou un événement
**En tant que** Camille
**je veux** qu'un rappel soit attaché à l'élément concerné
**afin d'**accéder directement à la facture à payer depuis la notification

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : affichage
  - Étant donné un rappel lié à un document
  - Quand la notification s'affiche
  - Alors elle mentionne le document, et le toucher ouvre le document
- Scénario : élément lié supprimé
  - Étant donné un rappel dont le document a été supprimé
  - Quand le rappel se déclenche
  - Alors il s'affiche normalement, sans lien et sans crash
- Scénario : rattachement générique (Q12)
  - Étant donné une note, un document et un événement
  - Quand je crée un rappel depuis chacun d'eux (« Créer un rappel »)
  - Alors chaque rappel est enregistré avec le type et l'identifiant de son élément cible (TEC-05). La notification et le détail du rappel affichent l'élément avec son type (« Document, Facture EDF »), et le toucher ouvre le bon écran.
- Scénario : rappel autonome
  - Étant donné le formulaire de rappel ouvert depuis Reminders ou le « + »
  - Quand je crée un rappel sans élément
  - Alors il est enregistré sans cible ; je peux lui en associer une plus tard
- Scénario : un seul élément cible
  - Étant donné un rappel déjà rattaché à un document
  - Quand je veux aussi le relier à une note
  - Alors la note est ajoutée comme élément lié (TEC-06) ; l'élément cible, ouvert depuis la notification, reste le document

**Hors périmètre** : rattachement à une tâche (Phase 3, TSK-04, sans changement de schéma) et à une dépense (Phase 3).
**Questions ouvertes** : aucune (Q12 décidée).
**Notes UX / accessibilité** : —

### US-REM-07 — Reporter (snooze) et marquer comme fait
**En tant que** Youssef
**je veux** reporter ou terminer un rappel en un geste
**afin de** gérer mes rappels rapidement

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : glissement
  - Étant donné la liste
  - Quand je glisse un rappel vers la droite
  - Alors il est marqué « Fait », avec la possibilité d'annuler
- Scénario : report
  - Étant donné un rappel
  - Quand je choisis « Reporter »
  - Alors les options 10 min, 1 h, demain, ou date personnalisée sont proposées
- Scénario : alternative au geste
  - Étant donné TalkBack actif
  - Quand je suis sur un rappel
  - Alors les actions Fait et Reporter sont disponibles en actions personnalisées

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : les gestes ont toujours une alternative explicite (bouton ou menu).

### US-REM-08 — Rappels multiples avant l'échéance
**En tant que** Camille
**je veux** être prévenue plusieurs fois (par exemple J-30 et J-7) pour une échéance importante
**afin de** ne pas l'oublier

**Priorité** : Could
**Estimation** : S

**Critères d'acceptation**
- Scénario : multi-alertes
  - Étant donné une échéance au 01/06
  - Quand je configure J-30 et J-7
  - Alors deux notifications sont programmées, rattachées au même rappel

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-REM-09 — Modifier et supprimer un rappel
**En tant que** Camille
**je veux** modifier ou supprimer un rappel
**afin de** garder mes rappels exacts

**Priorité** : Must
**Estimation** : XS

**Critères d'acceptation**
- Scénario : modification de l'heure
  - Étant donné un rappel programmé
  - Quand je change l'heure
  - Alors l'ancienne alarme est annulée et la nouvelle programmée
- Scénario : suppression
  - Étant donné un rappel
  - Quand je le supprime
  - Alors l'alarme est annulée, l'élément va dans la corbeille, et l'action peut être annulée

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : —
