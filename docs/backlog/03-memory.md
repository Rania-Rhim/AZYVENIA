# Epic MEM — Memory (mémoire personnelle)

**Objectif** : confier une information à AZYVENIA et la retrouver des mois plus tard, hors ligne.
**Exemple de référence** : « J'ai acheté mon téléviseur Samsung en mars 2026 pour 650 €. »
**Données sensibles** : le contenu libre peut contenir santé, identifiants, mots de passe. Il faut déconseiller dans l'aide le stockage de mots de passe (pas un gestionnaire de mots de passe).
**Décisions du 2026-12-18** : notes en texte brut, une catégorie et plusieurs tags, catégories communes avec Documents (Q15) ; transcription vocale en Phase 2 (Q16) ; titre des liens sur opt-in (Q17) ; EXIF et GPS supprimés à l'import (Q18) ; 20 photos par note, 50 Mo par fichier, corbeille vidée après 30 jours (Q19).

### US-MEM-01 — Créer une note texte
**En tant que** Camille
**je veux** créer une note avec un titre optionnel et un contenu texte
**afin de** consigner une information importante

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : création
  - Étant donné l'éditeur de note
  - Quand je saisis « J'ai acheté mon téléviseur Samsung en mars 2026 pour 650 € » et que je valide
  - Alors la note est enregistrée avec sa date de création et apparaît en tête de liste
- Scénario : enregistrement automatique
  - Étant donné une saisie en cours
  - Quand l'app passe en arrière-plan ou que le processus est tué
  - Alors le contenu n'est pas perdu (brouillon enregistré)
- Scénario : note vide
  - Étant donné un titre et un contenu vides
  - Quand je quitte l'éditeur
  - Alors aucune note n'est créée
- Scénario : texte long
  - Étant donné un texte de 50 000 caractères
  - Quand je l'enregistre
  - Alors il est sauvegardé sans ralentissement de l'éditeur

**Hors périmètre** : texte enrichi et Markdown (gras, listes à cocher). Les notes sont en **texte brut** (Q15 décidée) ; les listes à cocher relèvent de Tasks.
**Questions ouvertes** : —
**Notes UX / accessibilité** : le titre a un `hint` lisible. Le clavier s'ouvre automatiquement à la création.

### US-MEM-02 — Consulter la liste des notes
**En tant que** Camille
**je veux** voir mes notes triées par date, avec un aperçu
**afin de** parcourir ce que j'ai enregistré

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : liste
  - Étant donné 200 notes
  - Quand j'ouvre Memory
  - Alors elles s'affichent par date de modification décroissante (titre, 2 lignes d'aperçu, miniature si photo, icônes favori et tags), avec un défilement fluide (pagination)
- Scénario : vide
  - Étant donné aucune note
  - Quand j'ouvre Memory
  - Alors une illustration et « Confiez votre première information » s'affichent, avec un bouton « Créer une note »
- Scénario : segments
  - Étant donné l'onglet Memory
  - Quand je l'ouvre
  - Alors des filtres « Tout / Notes / Documents / Favoris » sont disponibles

**Hors périmètre** : vue grille (Could ultérieur).
**Questions ouvertes** : —
**Notes UX / accessibilité** : chaque élément est annoncé par titre, date et « favori » le cas échéant.

### US-MEM-03 — Modifier et supprimer une note (corbeille)
**En tant que** Camille
**je veux** modifier ou supprimer une note, avec possibilité d'annuler
**afin de** garder des informations à jour sans risque de perte accidentelle

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : modification
  - Étant donné une note
  - Quand je la modifie
  - Alors `updatedAt` est mis à jour et la note remonte en tête
- Scénario : suppression
  - Étant donné une note
  - Quand je la supprime
  - Alors elle passe dans la corbeille, avec un Snackbar « Annuler »
- Scénario : corbeille
  - Étant donné la corbeille (Settings > Stockage ou menu Memory)
  - Quand je l'ouvre
  - Alors je peux restaurer ou supprimer définitivement. Chaque élément affiche sa date de suppression définitive.
- Scénario : purge automatique de la corbeille (Q19)
  - Étant donné une note dans la corbeille depuis 30 jours
  - Quand la tâche de nettoyage s'exécute (WorkManager, quotidienne)
  - Alors la note et ses fichiers sont supprimés définitivement (TEC-07), y compris si l'app n'a pas été ouverte ce jour-là
- Scénario : note liée
  - Étant donné une note liée à un rappel
  - Quand je la supprime
  - Alors un avertissement indique que le rappel est conservé
- Scénario : suppression multiple
  - Étant donné la liste
  - Quand je sélectionne plusieurs notes (appui long)
  - Alors je peux les supprimer ou les mettre en favori en lot

**Hors périmètre** : historique des versions (Phase 4).
**Questions ouvertes** : aucune (Q19 décidée : corbeille vidée après 30 jours).
**Notes UX / accessibilité** : la sélection multiple est accessible par actions personnalisées TalkBack, pas seulement par appui long.

### US-MEM-04 — Ajouter des photos à une note
**En tant que** Youssef
**je veux** joindre une ou plusieurs photos (caméra ou galerie) à une note
**afin de** garder une trace visuelle (ticket, objet, tableau blanc)

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : galerie
  - Étant donné une note
  - Quand j'ajoute des photos via le Photo Picker
  - Alors elles sont copiées en local (TEC-07) et affichées en miniatures
- Scénario : caméra
  - Étant donné une note
  - Quand je prends une photo
  - Alors elle est ajoutée. Si la permission caméra est refusée, la galerie est proposée.
- Scénario : plein écran
  - Étant donné une photo jointe
  - Quand je la touche
  - Alors elle s'ouvre en plein écran avec zoom
- Scénario : retrait
  - Étant donné une photo jointe
  - Quand je la retire
  - Alors elle disparaît de la note et le fichier est nettoyé à la purge
- Scénario : limite (Q19)
  - Étant donné 20 photos déjà jointes
  - Quand j'en ajoute une 21e (ou que j'en sélectionne plusieurs qui feraient dépasser 20)
  - Alors un message indique la limite de 20 photos par note ; seules les photos dans la limite sont ajoutées, et le Photo Picker est ouvert avec le nombre maximal restant
- Scénario : localisation supprimée (Q18)
  - Étant donné une photo prise avec la localisation activée
  - Quand je la joins à une note
  - Alors la copie stockée ne contient plus aucune métadonnée EXIF, notamment GPS (TEC-07), et la photo s'affiche dans le bon sens

**Hors périmètre** : retouche d'image, OCR des photos de notes (Phase 2).
**Questions ouvertes** : aucune (Q18 et Q19 décidées).
**Notes UX / accessibilité** : description alternative éditable optionnelle pour chaque photo.

### US-MEM-05 — Note vocale (enregistrement audio)
**En tant que** Youssef
**je veux** enregistrer une note vocale
**afin de** capturer une idée sans taper, par exemple en marchant

**Priorité** : Should
**Estimation** : M

**Critères d'acceptation**
- Scénario : enregistrement
  - Étant donné la permission micro accordée
  - Quand j'appuie sur « Enregistrer »
  - Alors l'enregistrement démarre, avec la durée et l'onde affichées. Je peux mettre en pause et arrêter.
- Scénario : permission refusée
  - Étant donné la permission micro refusée
  - Quand je lance l'enregistrement
  - Alors une explication s'affiche, avec un lien vers les paramètres
- Scénario : interruption
  - Étant donné un enregistrement en cours
  - Quand un appel entrant survient
  - Alors l'enregistrement est mis en pause et la partie déjà enregistrée est conservée
- Scénario : lecture
  - Étant donné une note vocale
  - Quand je la lis
  - Alors le lecteur offre lecture, pause et une barre de progression
- Scénario : durée maximale
  - Étant donné 10 minutes d'enregistrement
  - Quand la limite est atteinte
  - Alors l'enregistrement s'arrête et est sauvegardé

**Hors périmètre** : transcription parole-texte (Phase 2, CAP-06, sur l'appareil : Q16 décidée), enregistrement écran éteint.
**Questions ouvertes** : —
**Notes UX / accessibilité** : le bouton d'enregistrement annonce son état (« Enregistrement en cours, 00:35 »). Une note vocale sans transcription n'est pas consultable par recherche : à indiquer à l'utilisateur.

### US-MEM-06 — Ajouter un lien Internet
**En tant que** Youssef
**je veux** enregistrer un lien web dans une note
**afin de** retrouver un article, un produit ou une page plus tard

**Priorité** : Should
**Estimation** : S

**Critères d'acceptation**
- Scénario : ajout
  - Étant donné une URL valide
  - Quand je l'ajoute
  - Alors elle s'affiche comme un lien cliquable, et son domaine est visible
- Scénario : titre non récupéré par défaut (Q17)
  - Étant donné l'option « Récupérer le titre des liens » désactivée (valeur par défaut, Paramètres > Confidentialité, SET-10)
  - Quand j'ajoute un lien
  - Alors aucune requête réseau n'est faite vers le site ; seuls l'URL et son domaine sont affichés
- Scénario : titre récupéré sur opt-in (Q17, Could)
  - Étant donné l'option activée et une connexion disponible
  - Quand le lien est ajouté
  - Alors le titre de la page est récupéré (sans cookie ni identifiant). Hors ligne ou en cas d'échec, l'URL seule est conservée, sans erreur bloquante.
- Scénario : proposition contextuelle
  - Étant donné l'option désactivée
  - Quand j'ajoute mon premier lien
  - Alors une invite discrète explique que l'activation contacte le site concerné, avec « Activer » et « Non merci » de poids égal ; le choix est mémorisé
- Scénario : URL invalide
  - Étant donné le texte « abc »
  - Quand je l'ajoute comme lien
  - Alors un message « Lien invalide » s'affiche
- Scénario : ouverture
  - Étant donné un lien
  - Quand je le touche
  - Alors il s'ouvre dans un Custom Tab ou le navigateur

**Hors périmètre** : archivage du contenu de la page.
**Questions ouvertes** : aucune (Q17 décidée : opt-in).
**Notes UX / accessibilité** : —

### US-MEM-07 — Tags
**En tant que** Camille
**je veux** ajouter des tags libres à mes notes (et à mes documents)
**afin de** regrouper des informations transverses (« maison », « voiture »)

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : ajout
  - Étant donné une note
  - Quand je tape « mai »
  - Alors les tags existants correspondants (« maison ») sont suggérés, et je peux en créer un nouveau
- Scénario : filtre
  - Étant donné la liste
  - Quand je sélectionne le tag « maison »
  - Alors seuls les éléments taggés s'affichent (notes et documents)
- Scénario : gestion
  - Étant donné l'écran de gestion des tags
  - Quand je renomme ou fusionne un tag
  - Alors tous les éléments sont mis à jour
- Scénario : doublon
  - Étant donné le tag « Maison »
  - Quand je crée « maison »
  - Alors le tag existant est réutilisé (insensible à la casse)

**Hors périmètre** : couleurs de tags (Could).
**Questions ouvertes** : —
**Notes UX / accessibilité** : les chips de tags sont annoncées « Tag maison, bouton supprimer ».

### US-MEM-08 — Catégories
**En tant que** Martine
**je veux** classer une note dans une catégorie (Maison, Santé, Travail, Achats, Administratif, Autre)
**afin de** naviguer par grands thèmes

**Priorité** : Should
**Estimation** : S

**Critères d'acceptation**
- Scénario : catégories par défaut
  - Étant donné une installation neuve
  - Quand je crée une note
  - Alors je peux choisir une catégorie parmi la liste par défaut, traduite
- Scénario : une seule catégorie, plusieurs tags (Q15)
  - Étant donné une note
  - Quand je la classe
  - Alors je ne peux choisir qu'une catégorie (ou aucune, équivalent à « Autre »), mais autant de tags que je veux (MEM-07)
- Scénario : liste commune avec Documents (Q15)
  - Étant donné la catégorie « Vélo » créée depuis Memory
  - Quand je classe un document (DOC-02, DOC-09)
  - Alors « Vélo » est proposée ; renommer ou supprimer une catégorie s'applique aux notes et aux documents
- Scénario : catégorie personnalisée
  - Étant donné l'écran de gestion
  - Quand je crée la catégorie « Vélo »
  - Alors elle est disponible
- Scénario : suppression d'une catégorie utilisée
  - Étant donné une catégorie utilisée par 5 éléments
  - Quand je la supprime
  - Alors les éléments passent en « Autre », après confirmation

**Hors périmètre** : —
**Questions ouvertes** : aucune (Q15 décidée : une catégorie, plusieurs tags, référentiel commun à Memory et Documents).
**Notes UX / accessibilité** : —

### US-MEM-09 — Favoris
**En tant que** Camille
**je veux** marquer une note en favori
**afin d'**accéder rapidement aux informations que je consulte souvent (numéro de contrat, code Wi-Fi)

**Priorité** : Must
**Estimation** : XS

**Critères d'acceptation**
- Scénario : bascule
  - Étant donné une note
  - Quand je touche l'étoile
  - Alors elle est ajoutée aux favoris, et l'état est visible dans la liste
- Scénario : filtre
  - Étant donné le filtre « Favoris »
  - Quand je l'active
  - Alors seuls les favoris s'affichent. S'il n'y en a aucun : « Aucun favori ».

**Hors périmètre** : épinglage en haut de Home.
**Questions ouvertes** : —
**Notes UX / accessibilité** : le bouton est un toggle annoncé « Favori, activé / désactivé ».

### US-MEM-10 — Recherche locale rapide
**En tant que** Youssef
**je veux** chercher dans mes notes (et à terme tous les éléments) par mot-clé, hors ligne
**afin de** retrouver « téléviseur » des mois plus tard

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : recherche
  - Étant donné la note « J'ai acheté mon téléviseur Samsung en mars 2026 pour 650 € »
  - Quand je tape « samsung »
  - Alors la note apparaît en < 300 ms, avec le terme surligné
- Scénario : mode avion
  - Étant donné le mode avion
  - Quand je cherche
  - Alors les résultats sont identiques
- Scénario : transverse
  - Étant donné un document et une note contenant « assurance »
  - Quand je cherche « assurance »
  - Alors les résultats sont groupés par type (Notes, Documents, Rappels, Événements)
- Scénario : aucun résultat
  - Étant donné aucun élément correspondant
  - Quand je cherche « xyz »
  - Alors « Aucun résultat pour "xyz" » s'affiche
- Scénario : recherches récentes
  - Étant donné des recherches passées
  - Quand j'ouvre la recherche
  - Alors les 5 dernières sont proposées, avec la possibilité de les effacer

**Hors périmètre** : recherche sémantique ou en langage naturel (Phase 2), filtres avancés par date (Could, voir US-MEM-12).
**Questions ouvertes** : —
**Notes UX / accessibilité** : le nombre de résultats est annoncé (« 4 résultats ») via une live region.

### US-MEM-11 — Recevoir du contenu partagé depuis d'autres apps
**En tant que** Youssef
**je veux** partager un texte, un lien, une image ou un PDF vers AZYVENIA depuis n'importe quelle app
**afin de** capturer sans copier-coller

**Priorité** : Should
**Estimation** : S

**Critères d'acceptation**
- Scénario : partage d'un lien depuis le navigateur
  - Étant donné un lien partagé vers AZYVENIA
  - Quand je valide
  - Alors une note avec le lien est pré-remplie
- Scénario : partage d'un PDF
  - Étant donné un PDF partagé
  - Quand je choisis AZYVENIA
  - Alors je suis orienté vers l'import Document (DOC-01)
- Scénario : type non supporté
  - Étant donné un fichier vidéo
  - Quand il est partagé
  - Alors un message « Format non pris en charge » s'affiche

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-MEM-12 — Filtrer et trier
**En tant que** Camille
**je veux** filtrer par catégorie, tag, type et période, et trier par date ou titre
**afin d'**affiner ma recherche quand j'ai beaucoup de contenus

**Priorité** : Could
**Estimation** : S

**Critères d'acceptation**
- Scénario : combinaison
  - Étant donné les filtres catégorie « Achats » et période « 2026 »
  - Quand je les applique
  - Alors seuls les éléments correspondants s'affichent, et les filtres actifs restent visibles et retirables
- Scénario : persistance
  - Étant donné un tri choisi
  - Quand je reviens sur Memory
  - Alors le tri est conservé

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-MEM-13 — Lier une note à d'autres éléments
**En tant que** Camille
**je veux** lier une note à un document, un rappel ou un événement
**afin de** retrouver tout le contexte (la note « Achat TV » avec la facture et le rappel de garantie)

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : liaison
  - Étant donné une note
  - Quand je choisis « Lier » et cherche « facture TV »
  - Alors je peux sélectionner le document, et le lien est bidirectionnel (TEC-06)
- Scénario : création d'un rappel depuis la note
  - Étant donné une note
  - Quand je choisis « Créer un rappel »
  - Alors le formulaire de rappel est pré-lié à la note
- Scénario : navigation
  - Étant donné un élément lié
  - Quand je le touche
  - Alors son détail s'ouvre, et le retour ramène à la note

**Hors périmètre** : suggestions de liens par l'IA.
**Questions ouvertes** : —
**Notes UX / accessibilité** : —
