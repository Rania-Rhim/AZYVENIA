# Epic TEC — Socle technique (enablers)

**Objectif** : poser les fondations Offline First, testables et prêtes pour la synchronisation, avant toute fonctionnalité.
**Valeur** : indirecte, mais conditionne la vitesse, la fiabilité et la confidentialité de tout le produit.
**Contexte** : projet vierge, thème XML/AppCompat par défaut, pas encore de Compose. minSdk 28, targetSdk 37, module `:app` unique à ce jour.
**Décisions du 2026-12-18** :
- Architecture MVVM + Clean Architecture + découpage **multi-modules** Gradle (voir 00, section 10) : TEC-02 adaptée, TEC-13, TEC-14 et TEC-15 ajoutées.
- **Sécurité dès le MVP** (Q3) : base chiffrée (TEC-05), fichiers chiffrés (TEC-07), gestion des clés dans l'Android Keystore (TEC-16, ajoutée).
- **Cœur indépendant des Google Play Services** (Q6, assoupli par Q28 : distribution uniquement sur Google Play) : aucune bibliothèque des modules cœur ne doit exiger GMS. Les bibliothèques Google ne sont admises que via une liste d'autorisation par module (TEC-15).
- **Langues OCR** (Q24) : FR et EN embarqués dans les assets, autres langues en asset packs Play Asset Delivery (TEC-13, TEC-15, DOC-08).
- **Outillage** (Q21) : Hilt, GitHub Actions, version catalog (TEC-01, TEC-02, TEC-12, TEC-14). **Apparence** (Q20) : palette AZYVENIA par défaut, Material You en option (TEC-04).
- **Crash reporting** (Q13) : Firebase Crashlytics en opt-in, dans `:app` uniquement (TEC-12, TEC-15).
- **Modèle Rappel** (Q12) : lien générique Rappel → élément (type + id) dans le schéma dès le MVP (TEC-05).
- **Alarmes exactes** (Q11) : `USE_EXACT_ALARM`, repli `SCHEDULE_EXACT_ALARM` puis alarme inexacte (TEC-09).
- **Fichiers** (Q18, Q19) : 50 Mo par fichier, EXIF et GPS supprimés à l'import (TEC-07).

> Persona des enablers : « l'équipe de développement », au service de tous les personas.

### US-TEC-01 — Mise en place de Jetpack Compose et Material 3
**En tant que** développeur
**je veux** que l'app utilise Jetpack Compose avec Material 3 et une activité unique
**afin de** construire toute l'UI de manière déclarative et cohérente

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : lancement de l'application
  - Étant donné une installation neuve
  - Quand je lance l'app
  - Alors une `ComponentActivity` unique affiche un écran Compose, en edge-to-edge, avec les insets système respectés
- Scénario : thème système
  - Étant donné que le téléphone est en mode sombre
  - Quand je lance l'app
  - Alors le splash screen (API SplashScreen) puis l'écran utilisent le thème sombre, sans flash blanc
- Scénario : retour prédictif
  - Étant donné Android 14 ou plus
  - Quand je fais le geste retour
  - Alors l'animation de retour prédictif est supportée (`enableOnBackInvokedCallback`)

**Hors périmètre** : design system complet (voir TEC-04).
**Questions ouvertes** : aucune. Version catalog décidé (Q21, voir TEC-14) ; versions du Compose BOM et de Kotlin au choix de l'équipe de développement.
**Notes UX / accessibilité** : le thème XML ne sert plus qu'au splash et à la fenêtre.

### US-TEC-02 — Architecture MVVM + Clean Architecture
**En tant que** développeur
**je veux** une architecture en couches (ui → domain → data), avec des ViewModels exposant un `StateFlow<UiState>`, des use cases dans le domain et une injection de dépendances
**afin de** tester la logique indépendamment de l'UI et d'ajouter une source distante plus tard

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : séparation des couches
  - Étant donné le code d'une fonctionnalité
  - Quand on inspecte ses dépendances
  - Alors l'UI ne dépend que du domain. Le domain n'a aucune dépendance Android. Le data implémente des interfaces Repository du domain.
- Scénario : règle métier dans un use case
  - Étant donné une règle métier (par exemple le calcul de la fin de garantie)
  - Quand on cherche où elle est implémentée
  - Alors elle se trouve dans un use case de `:core:domain`, et non dans un ViewModel ou un DAO
- Scénario : flux unidirectionnel
  - Étant donné un écran
  - Quand l'utilisateur agit
  - Alors l'action est transmise au ViewModel sous forme d'événement, et l'écran se redessine uniquement à partir du nouvel `UiState`
- Scénario : testabilité
  - Étant donné un ViewModel
  - Quand on le teste avec un faux Repository
  - Alors le test s'exécute en JVM pur (sans appareil)
- Scénario : mort du processus
  - Étant donné un formulaire en cours
  - Quand le système tue le processus puis que l'utilisateur revient
  - Alors la saisie est restaurée (SavedStateHandle)

**Hors périmètre** : création des modules Gradle (TEC-13), convention plugins (TEC-14), vérification des règles de dépendances (TEC-15).
**Décision (Q21)** : injection de dépendances avec **Hilt** (compatible multi-modules, appliquée par le convention plugin de TEC-14).
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-TEC-03 — Navigation principale et bouton « + »
**En tant qu'** utilisateur
**je veux** une barre de navigation inférieure et un bouton « + » toujours accessible
**afin de** passer d'un module à l'autre et capturer une information depuis n'importe où

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : onglets MVP
  - Étant donné l'app ouverte
  - Quand j'observe la barre inférieure
  - Alors je vois Home, Memory et Planning, ainsi qu'un bouton « + »
- Scénario : conservation de l'état par onglet
  - Étant donné que j'ai défilé dans Memory
  - Quand je vais sur Home puis reviens à Memory
  - Alors la position de défilement est conservée
- Scénario : bouton « + »
  - Étant donné n'importe quel écran principal
  - Quand j'appuie sur « + »
  - Alors une feuille de capture s'ouvre (voir US-DSH-07)
- Scénario : grand écran
  - Étant donné une tablette ou un pliable déplié (largeur Expanded)
  - Quand j'ouvre l'app
  - Alors la navigation devient un NavigationRail
- Scénario : liens profonds
  - Étant donné une notification de rappel
  - Quand je la touche
  - Alors l'app ouvre directement le détail du rappel, avec une pile de retour cohérente (retour vers Home)

**Hors périmètre** : onglets Finance et Assistant (Phase 2 et 3).
**Questions ouvertes** : aucune. Q5 décidée : 3 onglets et « + », FAB central intégré sous réserve de tests d'accessibilité concluants (sinon FAB standard en bas à droite).
**Note d'architecture** : chaque `:feature:*` expose ses propres destinations ; `:app` assemble le graphe de navigation, car les features ne dépendent pas entre elles (TEC-15).
**Notes UX / accessibilité** : onglets annoncés « Onglet, 1 sur 3, sélectionné ». Le « + » est libellé « Ajouter ».

### US-TEC-04 — Design system et thèmes clair/sombre
**En tant qu'** utilisateur
**je veux** une interface cohérente en thème clair et sombre
**afin de** utiliser l'app confortablement de jour comme de nuit

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : jetons de design
  - Étant donné le thème AZYVENIA
  - Quand un écran est construit
  - Alors il utilise exclusivement les jetons (couleurs, typographie, formes, espacements) du `AzyveniaTheme`
- Scénario : palette par défaut (Q20)
  - Étant donné une installation neuve, quelle que soit la version d'Android
  - Quand j'ouvre l'app
  - Alors la palette AZYVENIA s'applique (les couleurs dynamiques sont désactivées par défaut)
- Scénario : couleurs dynamiques en option (Q20)
  - Étant donné Android 12 ou plus
  - Quand j'active « Couleurs dynamiques (Material You) » (SET-04)
  - Alors la palette Material You est utilisée. Sous Android 12, l'option n'est pas proposée.
- Scénario : contraste
  - Étant donné les deux thèmes
  - Quand on mesure les contrastes
  - Alors le texte atteint ≥ 4,5:1 et les composants ≥ 3:1

**Hors périmètre** : identité de marque finale (logo, illustrations).
**Questions ouvertes** : aucune (Q20 décidée). Les valeurs exactes de la palette AZYVENIA (clair et sombre) sont à fournir par le design ; en attendant, une palette provisoire conforme aux contrastes est utilisée.
**Notes UX / accessibilité** : typographie en `sp`, aucune taille figée. Composants de catalogue avec previews clair, sombre et grande police.

### US-TEC-05 — Base de données Room chiffrée et entités communes
**En tant que** développeur
**je veux** une base Room **chiffrée** (SQLCipher ou équivalent) avec les entités MVP (Note, Document, Rappel, Événement, Tag, Catégorie, Pièce jointe) et des métadonnées communes, dans le module `:core:database`
**afin de** disposer d'une source de vérité locale prête pour la synchronisation, illisible si le fichier de base est extrait de l'appareil

**Priorité** : Must
**Estimation** : L (inchangée : la gestion des clés est portée par TEC-16 ; le chiffrement ajoute l'intégration et les tests de performance, compensés par l'absence de données existantes à migrer)

**Critères d'acceptation**
- Scénario : métadonnées
  - Étant donné toute entité métier
  - Quand elle est créée
  - Alors elle porte un `id` UUID, `createdAt`, `updatedAt` (UTC) et `deletedAt` (nullable)
- Scénario : migrations
  - Étant donné une version N de la base avec des données
  - Quand l'app passe en version N+1
  - Alors une migration testée (MigrationTestHelper) préserve 100 % des données. `fallbackToDestructiveMigration` est interdit en release.
- Scénario : schéma exporté
  - Étant donné le build
  - Quand il est compilé
  - Alors le schéma JSON est exporté et versionné
- Scénario : disque plein
  - Étant donné un stockage saturé
  - Quand une écriture échoue
  - Alors l'erreur est remontée à l'UI avec un message compréhensible, sans crash ni corruption
- Scénario : base chiffrée dès la première installation
  - Étant donné une installation neuve
  - Quand la base est créée
  - Alors elle est chiffrée avec une clé fournie par `:core:security` (TEC-16). Le fichier de base copié hors de l'appareil ne peut pas être ouvert par un outil SQLite standard et aucun texte en clair n'y apparaît.
- Scénario : recherche et performance sur base chiffrée
  - Étant donné 10 000 éléments dans la base chiffrée
  - Quand je fais une recherche plein texte
  - Alors l'index FTS fonctionne et les budgets de l'ENF-5 sont tenus (< 300 ms ; démarrage à froid < 1,5 s)
- Scénario : accès en arrière-plan
  - Étant donné l'app verrouillée (SET-11) ou le téléphone redémarré et pas encore déverrouillé par l'utilisateur de l'app
  - Quand une alarme de rappel se déclenche
  - Alors la base est lisible pour construire la notification. La clé de base n'est pas liée à l'authentification biométrique (le verrouillage de l'app est un contrôle d'accès à l'interface, voir TEC-16).
- Scénario : clé inutilisable
  - Étant donné une clé du Keystore perdue ou invalidée (cas rare : restauration système, défaillance matérielle)
  - Quand l'app tente d'ouvrir la base
  - Alors l'app ne plante pas : un écran explique que les données locales ne peuvent plus être déchiffrées et propose de restaurer une sauvegarde (SET-09) ou de repartir de zéro, après confirmation
- Scénario : exclusion de la sauvegarde système
  - Étant donné la configuration de sauvegarde Android
  - Quand Auto Backup ou le transfert d'appareil s'exécute
  - Alors la base n'est pas incluse (Q3 décidée)
- Scénario : lien générique Rappel → élément (Q12)
  - Étant donné l'entité Rappel du schéma MVP
  - Quand on inspecte le schéma exporté
  - Alors un rappel porte un élément cible optionnel composé d'un **type** (valeurs MVP : NOTE, DOCUMENT, EVENT) et d'un **identifiant** (UUID), indexés. Ajouter le type TASK en Phase 3 ne modifie pas la structure de la table (simple nouvelle valeur). La Tâche reste une entité distincte du Rappel.
- Scénario : cible d'un rappel supprimée
  - Étant donné un rappel dont l'élément cible est supprimé (corbeille ou définitivement)
  - Quand le rappel est lu
  - Alors il reste valide : la cible est considérée comme absente, sans erreur ni suppression en cascade non demandée (voir REM-06 et la règle des rappels générés automatiquement, section 7.2 du document 00)

**Hors périmètre** : entités des Phases 3 et 4 (Dépense, Achat, Tâche, Membre). Chiffrement des données synchronisées (Phase 4).
**Questions ouvertes** : bibliothèque retenue (SQLCipher for Android ou équivalent) : à valider par l'équipe de développement (licence, compatibilité Room, taille, absence de dépendance GMS).
**Notes UX / accessibilité** : l'écran « données indéchiffrables » doit être compréhensible sans jargon et accessible avec TalkBack.
**Données sensibles** : oui, toute la base.

### US-TEC-06 — Modèle de liens entre entités
**En tant qu'** utilisateur
**je veux** que mes notes, documents, rappels et événements puissent être reliés entre eux
**afin de** retrouver tout le contexte d'une information depuis n'importe lequel de ses éléments

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : création d'un lien
  - Étant donné un document et un rappel
  - Quand je lie le rappel au document
  - Alors le lien apparaît dans « Éléments liés » des deux fiches
- Scénario : suppression d'une extrémité
  - Étant donné un document lié à 2 éléments
  - Quand je supprime le document
  - Alors les 2 éléments subsistent, les liens sont retirés et j'ai été averti « 2 éléments liés ne seront pas supprimés »
- Scénario : doublon
  - Étant donné un lien existant entre A et B
  - Quand je tente de recréer le même lien
  - Alors aucun doublon n'est créé
- Scénario : extensibilité
  - Étant donné un nouveau type d'entité (Dépense, en Phase 3)
  - Quand il est ajouté
  - Alors il peut être lié sans modifier le schéma de la table de liens

**Hors périmètre** : liens automatiques suggérés par l'IA (Phase 2).
**Questions ouvertes** : liens typés (« justificatif de », « rappel de ») ou génériques dans le MVP ? Recommandation : génériques avec un champ de rôle optionnel.
**Notes UX / accessibilité** : chaque élément lié est annoncé avec son type (« Document, Facture TV »).

### US-TEC-07 — Stockage local chiffré des fichiers
**En tant qu'** utilisateur
**je veux** que mes photos, PDF et enregistrements soient copiés **chiffrés** dans l'espace privé de l'app
**afin qu'**ils restent disponibles même si le fichier d'origine est supprimé, qu'ils ne soient pas visibles des autres apps et qu'ils restent illisibles s'ils sont extraits de l'appareil

**Priorité** : Must
**Estimation** : L (réestimée depuis M : chiffrement et déchiffrement en flux, miniatures chiffrées, copies temporaires pour la visionneuse et le partage)

**Critères d'acceptation**
- Scénario : import
  - Étant donné un fichier choisi via le Photo Picker ou le sélecteur système (SAF)
  - Quand il est importé
  - Alors une copie est stockée dans le stockage interne de l'app, référencée par identifiant, avec génération d'une miniature
- Scénario : fichier d'origine supprimé
  - Étant donné un document importé
  - Quand le fichier source est supprimé de la galerie
  - Alors le document reste consultable dans AZYVENIA
- Scénario : nettoyage
  - Étant donné une pièce jointe dont l'élément est supprimé définitivement
  - Quand le nettoyage s'exécute
  - Alors le fichier est effacé du disque (pas de fichiers orphelins)
- Scénario : fichier trop volumineux (Q19)
  - Étant donné un fichier de plus de 50 Mo
  - Quand je l'importe
  - Alors un message explique la limite (« 50 Mo maximum par fichier »), aucun fichier partiel n'est conservé, sans crash
- Scénario : suppression des métadonnées EXIF (Q18)
  - Étant donné une photo ou une image contenant des métadonnées EXIF (localisation GPS, modèle d'appareil, date)
  - Quand elle est importée (note, document ou scan)
  - Alors la copie stockée ne contient plus de métadonnées EXIF, en particulier aucune coordonnée GPS. L'orientation est appliquée à l'image avant suppression pour que l'affichage reste correct. Le fichier d'origine n'est pas modifié.
- Scénario : aucune permission de stockage
  - Étant donné l'app installée
  - Quand j'importe un fichier
  - Alors aucune permission de stockage globale n'est demandée (Photo Picker et SAF uniquement)
- Scénario : fichier chiffré au repos
  - Étant donné un document, une photo, une miniature ou un enregistrement audio importé
  - Quand on examine le stockage interne de l'app (appareil rooté ou extraction)
  - Alors le contenu est chiffré avec une clé protégée par l'Android Keystore (TEC-16), et le nom du fichier sur disque ne révèle pas le nom d'origine
- Scénario : consultation
  - Étant donné un fichier chiffré
  - Quand je l'ouvre dans la visionneuse
  - Alors il s'affiche sans délai perceptible supplémentaire (proposition : < 1 s pour un PDF de 5 Mo sur l'appareil de référence)
- Scénario : copies temporaires
  - Étant donné un fichier déchiffré temporairement (visionneuse PDF, « Ouvrir avec », « Partager »)
  - Quand l'usage est terminé, ou au prochain démarrage de l'app au plus tard
  - Alors la copie en clair est supprimée du cache
- Scénario : interruption pendant le chiffrement
  - Étant donné un import en cours de chiffrement
  - Quand l'app est tuée
  - Alors aucun fichier partiel ou en clair ne subsiste, et aucun document fantôme n'est créé

**Hors périmètre** : stockage cloud. Chiffrement par élément avec déverrouillage individuel (SEC-03, Phase 4).
**Questions ouvertes** : compression des photos (qualité ou résolution maximale) : au choix de l'équipe, à valider sur l'appareil de référence. La limite de taille est décidée (Q19 : 50 Mo).
**Notes UX / accessibilité** : progression d'import annoncée.
**Données sensibles** : oui (documents d'identité, santé, salaires).

### US-TEC-08 — Préférences avec DataStore
**En tant que** développeur
**je veux** stocker les préférences (thème, langue, notifications, onboarding vu) dans DataStore
**afin d'**avoir une lecture asynchrone et réactive, sans SharedPreferences

**Priorité** : Must
**Estimation** : XS

**Critères d'acceptation**
- Scénario : persistance
  - Étant donné que je change le thème
  - Quand je redémarre l'app
  - Alors le choix est conservé et appliqué dès le premier rendu, sans scintillement
- Scénario : fichier corrompu
  - Étant donné un fichier de préférences corrompu
  - Quand l'app démarre
  - Alors les valeurs par défaut s'appliquent (CorruptionHandler) et l'app ne plante pas

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-TEC-09 — Planification des tâches de fond et des alarmes
**En tant que** développeur
**je veux** un service de planification unifié : AlarmManager pour les rappels à heure précise, WorkManager pour les tâches différables (nettoyage, OCR, indexation)
**afin de** garantir des notifications fiables et un traitement de fond économe en batterie

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : redémarrage
  - Étant donné des rappels programmés
  - Quand le téléphone redémarre ou que l'app est mise à jour
  - Alors toutes les alarmes futures sont reprogrammées (BOOT_COMPLETED et MY_PACKAGE_REPLACED)
- Scénario : alarmes exactes par `USE_EXACT_ALARM` (Q11)
  - Étant donné l'app déclarée sur Google Play comme app d'agenda et de rappels (déclaration de la permission acceptée)
  - Quand un rappel ou une alerte d'événement est programmé
  - Alors une alarme exacte est utilisée sans aucune demande à l'utilisateur
- Scénario : repli sur `SCHEDULE_EXACT_ALARM` (Q11)
  - Étant donné que Google Play a refusé `USE_EXACT_ALARM` et que le manifeste déclare `SCHEDULE_EXACT_ALARM`
  - Quand je crée mon premier rappel ou événement avec alerte
  - Alors un écran explique pourquoi l'autorisation « Alarmes et rappels » est utile (rappel à l'heure pile), puis ouvre le réglage système ; l'état est vérifié au retour (`canScheduleExactAlarms`) et suivi par `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`
- Scénario : alarmes exactes refusées
  - Étant donné que la permission d'alarme exacte n'est pas accordée (ou révoquée)
  - Quand un rappel est programmé
  - Alors une alarme inexacte (fenêtre) est utilisée et l'utilisateur est informé que l'heure peut varier de quelques minutes. Si la permission est accordée plus tard, les alarmes futures sont reprogrammées en mode exact.
- Scénario : changement de fuseau ou d'heure
  - Étant donné un rappel à 9 h heure locale
  - Quand le fuseau change
  - Alors le rappel se déclenche à 9 h dans le nouveau fuseau (sauf événement ancré dans un fuseau, voir CAL)
- Scénario : tâche de fond
  - Étant donné une indexation planifiée
  - Quand la batterie est faible
  - Alors WorkManager la diffère (contraintes)

**Hors périmètre** : synchronisation périodique (Phase 4).
**Questions ouvertes** : aucune (Q11 décidée : `USE_EXACT_ALARM`, justifiée par la fonction agenda et rappels ; repli `SCHEDULE_EXACT_ALARM` puis alarme inexacte). Le choix entre les deux permissions se fait au moment de la publication ; le code gère les trois cas.
**Notes UX / accessibilité** : —

### US-TEC-10 — Recherche plein texte locale (index FTS)
**En tant qu'** utilisateur
**je veux** que toutes mes données soient indexées localement
**afin de** les retrouver instantanément, même hors connexion

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : indexation
  - Étant donné une note, un document (titre, métadonnées, texte OCR s'il existe), un rappel ou un événement
  - Quand il est créé ou modifié
  - Alors l'index FTS4 de Room est mis à jour
- Scénario : insensibilité aux accents et à la casse
  - Étant donné une note « Téléviseur Samsung »
  - Quand je cherche « televiseur »
  - Alors elle est trouvée
- Scénario : performance
  - Étant donné 10 000 éléments
  - Quand je tape une requête
  - Alors les résultats s'affichent en < 300 ms
- Scénario : éléments supprimés
  - Étant donné un élément dans la corbeille
  - Quand je cherche
  - Alors il n'apparaît pas dans les résultats

**Hors périmètre** : recherche sémantique (Phase 2).
**Questions ouvertes** : tokenizer `unicode61` avec `remove_diacritics` : à valider pour l'arabe en Phase 4.
**Notes UX / accessibilité** : —

### US-TEC-11 — Internationalisation technique
**En tant qu'** utilisateur
**je veux** une app entièrement traduisible et localisée (FR, EN)
**afin de** l'utiliser dans ma langue, avec mes formats de date et de nombre

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : aucune chaîne en dur
  - Étant donné le code
  - Quand le lint s'exécute
  - Alors aucune chaîne en dur n'est signalée (`HardcodedText` en erreur)
- Scénario : formats
  - Étant donné la langue EN-US
  - Quand une date s'affiche
  - Alors le format est celui de la locale (java.time, `DateTimeFormatter.ofLocalizedDate`)
- Scénario : préparation RTL
  - Étant donné une pseudo-locale RTL (`ar-XB`)
  - Quand on parcourt les écrans
  - Alors la mise en page est miroir sans chevauchement
- Scénario : repli sur l'anglais (Q8)
  - Étant donné un téléphone réglé dans une langue non prise en charge (italien, par exemple)
  - Quand j'ouvre l'app
  - Alors elle s'affiche en anglais : les ressources par défaut (`values/`) sont en anglais et le français est dans `values-fr/`. Les formats de date et de nombre suivent tout de même la région du téléphone.

**Hors périmètre** : traduction AR (Phase 4, avec le RTL), ES, DE (Phase 4).
**Questions ouvertes** : aucune (Q8 décidée : FR et EN, repli sur l'anglais).
**Notes UX / accessibilité** : —

### US-TEC-12 — Qualité, CI et observabilité respectueuse de la vie privée
**En tant que** développeur
**je veux** une CI (build, lint, tests, detekt/ktlint) et un rapport de plantage sans données personnelles
**afin de** livrer en confiance sans compromettre la vie privée

**Priorité** : Should
**Estimation** : M

**Critères d'acceptation**
- Scénario : pull request
  - Étant donné une PR
  - Quand la CI s'exécute
  - Alors build, lint, tests unitaires et analyse statique doivent passer
- Scénario : rapport de plantage
  - Étant donné un crash
  - Quand il est remonté (si l'utilisateur a donné son accord)
  - Alors aucun contenu utilisateur (texte de note, nom de fichier, OCR) n'est inclus
- Scénario : release
  - Étant donné un build de release
  - Quand il est généré
  - Alors R8 est actif, les logs de debug sont retirés et des Baseline Profiles sont inclus

- Scénario : CI sur GitHub Actions (Q21)
  - Étant donné le dépôt
  - Quand une PR est ouverte ou mise à jour
  - Alors un workflow GitHub Actions exécute build, lint, tests unitaires, analyse statique et vérification des règles de dépendances (TEC-15) ; les secrets de signature ne sont jamais exposés aux PR externes
- Scénario : Crashlytics en opt-in (Q13)
  - Étant donné une installation neuve
  - Quand l'app démarre
  - Alors la collecte Crashlytics est désactivée (`firebase_crashlytics_collection_enabled` à false dans le manifeste) et n'est activée qu'après l'accord de l'utilisateur (SET-10). Aucun identifiant utilisateur, aucune clé personnalisée ni aucun log ne contient de contenu utilisateur ; les rapports non envoyés sont supprimés si l'utilisateur refuse.

**Hors périmètre** : analytics produit (aucun analytics tiers au MVP, Q13).
**Questions ouvertes** : aucune. Q13 décidée : Firebase Crashlytics, opt-in, dans `:app` uniquement (liste d'autorisation de TEC-15), déclaré dans la section Data Safety de Google Play (diagnostics de plantage). Q21 décidée : GitHub Actions.
**Notes UX / accessibilité** : —

### US-TEC-13 — Découpage multi-modules Gradle
**En tant que** développeur
**je veux** que le projet soit découpé en modules `:app`, `:core:*` et `:feature:*` selon la cartographie de la section 10 du document 00
**afin de** réduire les temps de build incrémentaux, isoler les responsabilités, permettre le travail en parallèle et préparer l'ajout des modules des Phases 2 à 4

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : modules présents
  - Étant donné le projet
  - Quand on liste les modules Gradle
  - Alors on trouve `:app`, `:core:model`, `:core:domain`, `:core:data`, `:core:database`, `:core:datastore`, `:core:security`, `:core:designsystem`, `:core:ui`, `:core:notifications`, `:core:testing`, `:feature:dashboard`, `:feature:memory`, `:feature:documents`, `:feature:reminders`, `:feature:calendar`, `:feature:settings` et `:feature:capture`
- Scénario : modules Kotlin purs
  - Étant donné `:core:model` et `:core:domain`
  - Quand ils sont compilés
  - Alors ce sont des modules Kotlin/JVM sans plugin Android, et leurs tests s'exécutent sans appareil ni Robolectric
- Scénario : feature autonome
  - Étant donné un module `:feature:*`
  - Quand on le compile seul
  - Alors il compile sans aucun autre module `:feature:*`, et ses écrans ont des previews Compose alimentées par des données de `:core:testing` ou des faux
- Scénario : navigation inter-features
  - Étant donné la carte « Prochains rappels » du Dashboard
  - Quand je touche un rappel
  - Alors le détail du rappel (feature Reminders) s'ouvre, grâce à une navigation assemblée dans `:app`, sans dépendance entre `:feature:dashboard` et `:feature:reminders`
- Scénario : modules vides tolérés
  - Étant donné une feature pas encore développée
  - Quand le module est créé
  - Alors il contient au minimum son point d'entrée de navigation et compile, pour que les règles de TEC-15 s'appliquent dès le départ
- Scénario : build de release
  - Étant donné le découpage
  - Quand on génère l'AAB de release
  - Alors R8 fonctionne sur l'ensemble (règles de conservation portées par chaque module concerné) et l'app se comporte comme en debug

**Hors périmètre** : modules de fonctionnalités dynamiques (Play Feature Delivery : non nécessaires à ce stade) ; modules des Phases 2 à 4 (`:feature:assistant`, `:core:ai`, `:core:auth`, `:feature:finance`...), qui seront créés à leur phase.
**Note (Q24)** : les langues OCR à la demande sont livrées par des modules **asset packs** Play Asset Delivery (un par langue ou groupe de langues, par exemple `:assetpacks:ocr-ar`, plugin `com.android.asset-pack`, mode `on-demand`), déclarés par `:app`. Ils sont créés avec DOC-08 et ne contiennent que des données, sans code.
**Questions ouvertes** : `:core:notifications` porte-t-il aussi la planification des alarmes (TEC-09), ou faut-il un module `:core:scheduling` dédié ? Recommandation PO : regrouper au MVP, séparer si le module grossit.
**Notes UX / accessibilité** : aucun impact visible pour l'utilisateur. Les composants d'accessibilité communs vivent dans `:core:designsystem` et `:core:ui`.

### US-TEC-14 — Convention plugins dans `build-logic`
**En tant que** développeur
**je veux** des convention plugins Gradle centralisés dans un build inclus `build-logic`, et un catalogue de versions unique
**afin de** configurer chaque module en une ligne, sans duplication, et de changer une version ou un réglage (SDK, Compose, lint) à un seul endroit

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : plugins disponibles
  - Étant donné `build-logic`
  - Quand on liste ses plugins
  - Alors on trouve au minimum : application Android, bibliothèque Android, bibliothèque Compose, feature (bibliothèque Android + Compose + dépendances communes aux features), bibliothèque Kotlin pure (JVM), injection de dépendances (Hilt, Q21), Room, tests et qualité (lint, analyse statique)
- Scénario : réglages uniques
  - Étant donné minSdk 28, targetSdk 37, la version de Java et les options du compilateur Kotlin
  - Quand on les cherche
  - Alors ils ne sont définis qu'une seule fois, dans `build-logic`, et aucun module ne les redéfinit
- Scénario : ajout d'une feature
  - Étant donné un nouveau module `:feature:x`
  - Quand le développeur applique le plugin feature
  - Alors le module est opérationnel (Compose, DI, tests, dépendances `:core:*` standard) sans autre configuration
- Scénario : versions (Q21)
  - Étant donné le version catalog Gradle (`gradle/libs.versions.toml`), partagé avec `build-logic`
  - Quand on monte la version d'une bibliothèque
  - Alors un seul fichier est modifié

**Hors périmètre** : publication des plugins hors du projet.
**Questions ouvertes** : —
**Notes UX / accessibilité** : le plugin qualité active les règles lint d'accessibilité et `HardcodedText` en erreur (TEC-11).

### US-TEC-15 — Règles de dépendances entre modules vérifiées automatiquement
**En tant que** développeur
**je veux** que les règles d'architecture (section 10.3 du document 00) soient vérifiées à chaque build et en CI
**afin que** l'architecture ne se dégrade pas avec le temps, sans dépendre de la vigilance en revue de code

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : feature vers feature
  - Étant donné `:feature:dashboard`
  - Quand un développeur y ajoute une dépendance vers `:feature:memory`
  - Alors la vérification échoue avec un message qui cite la règle enfreinte et les deux modules
- Scénario : domain pur
  - Étant donné `:core:domain` ou `:core:model`
  - Quand une dépendance Android, AndroidX ou Compose y est ajoutée
  - Alors la vérification échoue
- Scénario : accès direct aux données
  - Étant donné un module `:feature:*`
  - Quand il dépend directement de `:core:database` ou `:core:datastore`
  - Alors la vérification échoue (passage obligatoire par `:core:domain`)
- Scénario : dépendance inversée
  - Étant donné un module `:core:*`
  - Quand il dépend d'un `:feature:*` ou de `:app`
  - Alors la vérification échoue
- Scénario : module de test
  - Étant donné `:core:testing`
  - Quand il est déclaré en dépendance de production
  - Alors la vérification échoue
- Scénario : modules cœur sans bibliothèque Google (Q6, Q28)
  - Étant donné les modules `:core:model`, `:core:domain`, `:core:data`, `:core:database`, `:core:datastore`, `:core:security`, `:core:designsystem`, `:core:ui` et `:core:notifications`
  - Quand la vérification s'exécute sur leur graphe de dépendances de release
  - Alors aucune bibliothèque `com.google.android.gms`, `com.google.mlkit`, `com.google.firebase` ou `com.google.android.play` n'est présente
- Scénario : liste d'autorisation des bibliothèques Google (Q28)
  - Étant donné une liste d'autorisation versionnée dans `build-logic`, qui associe chaque bibliothèque Google admise à un ou plusieurs modules (au MVP : `com.google.android.play:asset-delivery` dans le module qui gère les langues OCR, et **Firebase Crashlytics dans `:app` uniquement** (Q13) ; en Phase 2 : Credential Manager, `googleid` et Play Integrity dans `:core:auth` et `:core:ai`, **ML Kit GenAI (Gemini Nano) dans `:core:ai` uniquement** (Q29) ; en Phase 4 : Play Billing)
  - Quand un module dépend d'une bibliothèque `com.google.android.gms`, `com.google.mlkit`, `com.google.firebase` ou `com.google.android.play` absente de la liste, ou depuis un module non désigné
  - Alors la vérification échoue en citant la bibliothèque et le module. Toute modification de la liste passe par une PR revue (impact Data Safety et vie privée).
- Scénario : services Google indisponibles
  - Étant donné un appareil où les Google Play Services sont désactivés ou obsolètes
  - Quand on exécute les parcours du MVP (capture, documents, scan, OCR FR et EN, rappels, agenda, verrouillage, export)
  - Alors ils fonctionnent tous ; seules les fonctions connectées affichent un message d'indisponibilité. L'absence de Crashlytics ne provoque aucune erreur (aucun rapport n'est simplement envoyé).
- Scénario : CI
  - Étant donné une PR qui enfreint une règle
  - Quand la CI s'exécute (TEC-12)
  - Alors la PR est bloquée

**Hors périmètre** : règles sur les packages internes d'un module.
**Questions ouvertes** : outil de vérification (tâche Gradle maison, plugin de graphe de modules, tests d'architecture) : au choix de l'équipe de développement.
**Notes UX / accessibilité** : —

### US-TEC-16 — Gestion des clés de chiffrement (`:core:security`)
**En tant que** développeur
**je veux** un module unique qui génère, protège (Android Keystore) et fournit les clés de chiffrement de la base et des fichiers
**afin que** toutes les données soient chiffrées au repos de façon cohérente, sans qu'aucune clé n'apparaisse en clair dans le code, les préférences ou les journaux

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : première ouverture
  - Étant donné une installation neuve
  - Quand l'app démarre pour la première fois
  - Alors une clé aléatoire est générée pour la base et une pour les fichiers. Elles ne sont stockées que sous forme protégée par une clé non exportable de l'Android Keystore (matérielle, StrongBox si disponible).
- Scénario : aucune clé en clair
  - Étant donné le code, les préférences, les journaux et les rapports de plantage
  - Quand on les inspecte
  - Alors aucune clé ni phrase secrète n'apparaît en clair
- Scénario : disponibilité en arrière-plan
  - Étant donné le téléphone déverrouillé au moins une fois depuis le démarrage et l'app verrouillée (SET-11)
  - Quand un rappel ou une tâche de fond (OCR, nettoyage) s'exécute
  - Alors les clés sont accessibles. Elles ne sont pas liées à une authentification biométrique à chaque usage.
- Scénario : appareil sans Keystore matériel
  - Étant donné un appareil qui ne fournit qu'un Keystore logiciel
  - Quand les clés sont créées
  - Alors le chiffrement fonctionne quand même, et l'information est disponible pour l'écran Confidentialité (SET-10)
- Scénario : effacement total
  - Étant donné « Effacer toutes mes données » (SET-10)
  - Quand l'effacement s'exécute
  - Alors les clés sont aussi détruites, et de nouvelles clés sont générées au redémarrage
- Scénario : sauvegarde exportée
  - Étant donné un export (SET-08)
  - Quand l'archive est créée
  - Alors elle est rechiffrée avec une clé dérivée du mot de passe choisi par l'utilisateur (et non avec la clé du Keystore, propre à l'appareil), pour être restaurable sur un autre téléphone

**Hors périmètre** : rotation des clés, chiffrement de bout en bout pour la synchronisation (Phase 4, décidé par Q30 : SYN, SEC-01). La clé Keystore de récupération biométrique du PIN, liée à l'enrôlement (Q34), est portée par ce module mais spécifiée dans SET-12.
**Questions ouvertes** : —
**Notes UX / accessibilité** : invisible pour l'utilisateur, sauf l'écran d'erreur « données indéchiffrables » (TEC-05).
**Données sensibles** : oui, ce module protège l'ensemble des données.
