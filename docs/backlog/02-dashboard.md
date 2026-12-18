# Epic DSH — Dashboard (Home)

**Objectif** : une vue d'ensemble de la journée en un coup d'œil, avec un point d'entrée vers la capture.
**Dépendances** : contenu réel après MEM, DOC, REM et CAL. Squelette dès TEC-03.

**Résolution de la note de cohérence** :
- « Tâches en attente » : en Phase 1, il n'existe pas d'entité Tâche. La carte devient **« À traiter »**, c'est-à-dire les rappels en retard ou non acquittés (US-DSH-04). Elle sera étendue aux Tâches en Phase 3, sans changement d'UX.
- « Résumé des dépenses » : pas de module Finance en Phase 1. Option Could : US-DSH-06 somme les **montants saisis sur les documents de type Facture** du mois. Sinon, la carte est masquée. Aucune carte vide « Bientôt ».
- Décision utilisateur : Q4, **validée le 2026-12-18** (Dashboard adapté : « À traiter » = rappels en retard ; carte « Montants du mois » basée sur les factures, affichée seulement s'il existe des données ; pas de carte « Bientôt »).

### US-DSH-01 — Écran d'accueil structuré en cartes
**En tant que** Camille
**je veux** voir dès l'ouverture une synthèse de ma journée
**afin de** savoir immédiatement ce qui m'attend sans naviguer

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : ordre d'affichage
  - Étant donné des données dans tous les modules
  - Quand j'ouvre Home
  - Alors je vois dans l'ordre : salutation et date du jour, À traiter, Aujourd'hui (événements), Rappels à venir, Derniers documents, Accès rapides
- Scénario : premier lancement (état vide global)
  - Étant donné une installation neuve sans données
  - Quand j'ouvre Home
  - Alors un état d'accueil explique l'app et propose 3 actions : « Créer une note », « Ajouter un document », « Créer un rappel »
- Scénario : carte vide
  - Étant donné aucun événement aujourd'hui
  - Quand j'ouvre Home
  - Alors la carte affiche « Rien de prévu aujourd'hui » et une action « Ajouter un événement », sans erreur
- Scénario : rafraîchissement
  - Étant donné Home ouvert
  - Quand je crée un rappel puis reviens
  - Alors la carte est à jour sans action manuelle (flux réactifs)
- Scénario : passage à minuit
  - Étant donné Home ouvert à 23 h 59
  - Quand la date change
  - Alors « Aujourd'hui » reflète le nouveau jour au prochain affichage

**Hors périmètre** : personnalisation de l'ordre des cartes (US-DSH-08), Daily Briefing IA (Phase 2).
**Questions ouvertes** : la salutation utilise-t-elle le prénom du profil local ?
**Notes UX / accessibilité** : chaque carte a un titre de type « heading » pour la navigation TalkBack par titres. Pas de contenu tronqué à 200 % : les cartes s'allongent.

### US-DSH-02 — Carte « Aujourd'hui » (prochains rendez-vous)
**En tant que** Martine
**je veux** voir mes événements du jour et le prochain à venir
**afin de** ne manquer aucun rendez-vous

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : événements du jour
  - Étant donné 3 événements aujourd'hui
  - Quand j'ouvre Home
  - Alors ils s'affichent chronologiquement (heure, titre, lieu). Ceux qui sont passés sont atténués, mais le texte reste lisible et accompagné de la mention « terminé ».
- Scénario : plus de 3 événements
  - Étant donné 6 événements
  - Quand j'ouvre Home
  - Alors 3 sont visibles, avec un lien « Voir les 6 » vers la vue jour
- Scénario : aucun événement aujourd'hui mais un demain
  - Étant donné un événement demain
  - Quand j'ouvre Home
  - Alors la carte indique « Prochain : demain 10:00 — Dentiste »
- Scénario : événement sur toute la journée
  - Étant donné un événement « journée entière »
  - Quand j'ouvre Home
  - Alors il s'affiche en tête avec le libellé « Toute la journée »

**Hors périmètre** : météo et trajet.
**Questions ouvertes** : —
**Notes UX / accessibilité** : annonce TalkBack « 10 heures, Dentiste, Cabinet Dupont ». Heure au format de la locale (12 h ou 24 h).

### US-DSH-03 — Carte « Rappels à venir »
**En tant que** Camille
**je veux** voir les prochains rappels (7 jours)
**afin d'**anticiper mes échéances

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : liste
  - Étant donné 5 rappels dans les 7 prochains jours
  - Quand j'ouvre Home
  - Alors les 3 plus proches s'affichent avec leur date relative (« Demain », « Dans 3 jours ») et leur priorité
- Scénario : action rapide
  - Étant donné un rappel affiché
  - Quand je coche « Fait »
  - Alors il disparaît de la carte, avec un Snackbar « Annuler » de 5 s
- Scénario : vide
  - Étant donné aucun rappel à 7 jours
  - Quand j'ouvre Home
  - Alors « Aucun rappel cette semaine »

**Hors périmètre** : —
**Questions ouvertes** : horizon de 7 jours paramétrable ?
**Notes UX / accessibilité** : priorité signalée par une icône et un texte, pas seulement par la couleur.

### US-DSH-04 — Carte « À traiter » (rappels en retard)
**En tant que** Camille
**je veux** voir ce qui est en retard
**afin de** rattraper ce que j'ai laissé passer

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : rappel en retard
  - Étant donné un rappel échu non marqué « Fait »
  - Quand j'ouvre Home
  - Alors il apparaît dans « À traiter », avec la mention « En retard de 2 jours »
- Scénario : actions
  - Étant donné un élément à traiter
  - Quand je choisis « Reporter »
  - Alors je peux choisir : 1 h, demain, la semaine prochaine ou une date personnalisée
- Scénario : rien à traiter
  - Étant donné aucun retard
  - Quand j'ouvre Home
  - Alors la carte est masquée (pas de carte vide anxiogène)

**Hors périmètre** : Tâches (Phase 3, qui rejoindront cette carte, TSK-06).
**Questions ouvertes** : aucune (Q4 décidée). Q12 décidée : Tâche et Rappel restent deux notions distinctes ; en Phase 3, la carte affichera les rappels en retard et les tâches en retard, chacun avec son type annoncé (« Rappel », « Tâche »).
**Notes UX / accessibilité** : —

### US-DSH-05 — Carte « Derniers documents »
**En tant que** Youssef
**je veux** voir les 5 derniers documents ou notes ajoutés
**afin de** retrouver vite ce que je viens de capturer

**Priorité** : Should
**Estimation** : XS

**Critères d'acceptation**
- Scénario : affichage
  - Étant donné des documents récents
  - Quand j'ouvre Home
  - Alors un carrousel horizontal affiche les miniatures, le titre et la date d'ajout
- Scénario : document expirant bientôt
  - Étant donné un document qui expire dans moins de 30 jours
  - Quand il s'affiche
  - Alors un badge « Expire le … » est visible
- Scénario : vide
  - Étant donné aucun document
  - Quand j'ouvre Home
  - Alors une invite « Ajoutez votre premier document »

**Hors périmètre** : —
**Questions ouvertes** : mélanger notes et documents ou documents seuls ?
**Notes UX / accessibilité** : le carrousel est navigable au clavier et à TalkBack, et chaque miniature a une description.

### US-DSH-06 — Carte « Montants du mois » (substitut du résumé des dépenses)
**En tant que** Camille
**je veux** voir le total des factures enregistrées ce mois-ci
**afin d'**avoir une idée de mes dépenses avant l'arrivée du module Finance

**Priorité** : Could
**Estimation** : S

**Critères d'acceptation**
- Scénario : calcul
  - Étant donné 3 documents de type Facture de ce mois, avec un montant saisi (100 €, 50 €, 20 €)
  - Quand j'ouvre Home
  - Alors la carte affiche « 170 € de factures enregistrées en décembre »
- Scénario : devises multiples
  - Étant donné une facture en USD et une en EUR
  - Quand j'ouvre Home
  - Alors les totaux sont affichés par devise, sans conversion
- Scénario : aucun montant
  - Étant donné aucune facture avec un montant
  - Quand j'ouvre Home
  - Alors la carte est masquée

**Hors périmètre** : budgets, catégories de dépenses, graphiques (Phase 3).
**Questions ouvertes** : aucune. Q4 décidée : la carte est affichée uniquement s'il existe des factures avec montant ce mois-ci.
**Notes UX / accessibilité** : montant formaté selon la locale.

### US-DSH-07 — Feuille de capture rapide (« + »)
**En tant que** Youssef
**je veux** ajouter une note, une photo, un document, un rappel ou un événement en 2 tapotements maximum
**afin de** ne rien perdre quand je suis pressé

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : ouverture
  - Étant donné n'importe quel écran principal
  - Quand j'appuie sur « + »
  - Alors une bottom sheet propose : Note, Photo, Document, Rappel, Événement (plus Note vocale si US-MEM-05 est livrée)
- Scénario : capture photo
  - Étant donné que je choisis « Photo »
  - Quand je prends une photo
  - Alors une note contenant la photo est créée en brouillon, avec le focus sur le titre
- Scénario : permission caméra refusée
  - Étant donné que la permission caméra est refusée
  - Quand je choisis « Photo »
  - Alors un message explique pourquoi et propose « Choisir depuis la galerie » ou « Ouvrir les paramètres »
- Scénario : abandon
  - Étant donné une saisie commencée
  - Quand je ferme sans enregistrer
  - Alors une confirmation « Abandonner le brouillon ? » s'affiche si le contenu n'est pas vide
- Scénario : raccourcis d'app
  - Étant donné l'icône de l'app
  - Quand j'appuie longuement
  - Alors les raccourcis « Nouvelle note » et « Nouveau rappel » sont proposés (Could)

**Hors périmètre** : reconnaissance automatique du contenu (Smart Capture, Phase 2), partage entrant depuis d'autres apps (US-MEM-11).
**Questions ouvertes** : —
**Notes UX / accessibilité** : la bottom sheet est accessible au focus, se ferme avec le retour, et chaque option a une icône et un libellé.

### US-DSH-08 — Accès rapides aux modules
**En tant que** Martine
**je veux** des raccourcis vers Documents, Rappels, Agenda et Recherche depuis Home
**afin d'**aller directement là où je veux

**Priorité** : Could
**Estimation** : XS

**Critères d'acceptation**
- Scénario : raccourci
  - Étant donné Home
  - Quand je touche « Documents »
  - Alors l'onglet Memory s'ouvre, filtré sur Documents
- Scénario : recherche globale
  - Étant donné Home
  - Quand je touche l'icône de recherche
  - Alors la recherche transverse s'ouvre avec le clavier affiché

**Hors périmètre** : réordonnancement ou masquage des cartes (Phase 3, Personnalisation).
**Questions ouvertes** : —
**Notes UX / accessibilité** : cibles ≥ 48 dp.
