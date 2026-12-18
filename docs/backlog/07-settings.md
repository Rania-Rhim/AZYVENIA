# Epic SET — Settings

**Position critique sur le MVP**
| Fonction | Proposition | Justification |
|---|---|---|
| **Création de compte** | **Won't au MVP** (Q1 validée). Connexion Google **optionnelle** en Phase 2 pour l'IA en ligne (ACC-05, ACC-06, Q26) ; compte complet en Phase 4. | Un compte n'a de valeur qu'avec un service en ligne (IA cloud, synchronisation). Il impose un backend, l'authentification, le RGPD (responsable de traitement, hébergement de données potentiellement sensibles), la suppression de compte exigée par Google Play et la sécurité des sessions. C'est énorme pour un MVP local. |
| **Mode invité** | **Must, implicite** | Au MVP, tout le monde est en « mode local ». On ne parle pas d'« invité » pour ne pas suggérer une expérience dégradée. Il reste complet après l'arrivée de la connexion Google (Phase 2). |
| **Sauvegarde et synchronisation** | **Sync : Won't (Phase 4)**. **Sauvegarde : Must**, sous forme d'export et d'import local chiffré, complétée par un **export lisible** (JSON, CSV, fichiers) avec avertissement (Q10). | Sans compte, le risque n°1 est la perte des données lors d'un changement de téléphone. Un export ou import de fichier couvre ce risque sans backend. L'export lisible couvre la portabilité (RGPD). |
| Profil | Should, local | Prénom pour la salutation. |
| Langue, thème, notifications, stockage, confidentialité | Must | — |
| **Verrouillage de l'app (biométrie, code de l'appareil, code PIN AZYVENIA)** | **Must**, **gratuit** (décisions Q3 et Q25 du 2026-12-18) | Données très sensibles : un téléphone prêté ou déverrouillé ne doit pas donner accès aux documents. La sécurité de base n'est jamais réservée à Premium. SET-11 et SET-12 (récupération du PIN : biométrie, phrase de récupération, réinitialisation). |

### US-SET-01 — Écran Paramètres
**En tant qu'** utilisateur
**je veux** un écran Paramètres organisé (Profil, Apparence, Langue, Notifications, Sécurité, Stockage et sauvegarde, Confidentialité, À propos)
**afin de** configurer l'app facilement

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : accès
  - Étant donné Home
  - Quand je touche l'avatar ou l'icône paramètres
  - Alors l'écran Paramètres s'ouvre
- Scénario : À propos
  - Étant donné la section À propos
  - Quand je l'ouvre
  - Alors je vois la version, les licences open source et la politique de confidentialité

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-SET-02 — Onboarding et premier lancement (mode local)
**En tant que** Martine
**je veux** comprendre en 2 ou 3 écrans ce que fait l'app et que mes données restent sur mon téléphone
**afin de** démarrer en confiance, sans créer de compte

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : premier lancement
  - Étant donné une installation neuve
  - Quand j'ouvre l'app
  - Alors 2 ou 3 écrans présentent la valeur et le message « Vos données restent sur cet appareil ». Chaque écran est passable.
- Scénario : relance
  - Étant donné l'onboarding terminé
  - Quand je relance l'app
  - Alors je vais directement sur Home
- Scénario : prénom optionnel
  - Étant donné le dernier écran
  - Quand je saisis un prénom ou passe l'étape
  - Alors le profil local est créé dans les deux cas

**Hors périmètre** : connexion ou inscription.
**Questions ouvertes** : demander la permission de notifications à l'onboarding, ou au premier rappel ? Recommandation : au premier rappel (contexte).
**Notes UX / accessibilité** : —

### US-SET-03 — Profil local
**En tant que** Camille
**je veux** renseigner mon prénom et, optionnellement, un avatar
**afin d'**avoir une expérience personnalisée

**Priorité** : Should
**Estimation** : XS

**Critères d'acceptation**
- Scénario : modification
  - Étant donné le profil
  - Quand je change mon prénom
  - Alors la salutation de Home est mise à jour
- Scénario : vide
  - Étant donné aucun prénom
  - Quand j'ouvre Home
  - Alors la salutation est générique (« Bonjour »)

**Hors périmètre** : e-mail, compte.
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-SET-04 — Thème clair, sombre ou système
**En tant que** Youssef
**je veux** choisir le thème clair, sombre ou « comme le système »
**afin d'**adapter l'app à mes préférences

**Priorité** : Must
**Estimation** : XS

**Critères d'acceptation**
- Scénario : changement
  - Étant donné le choix « Sombre »
  - Quand je le sélectionne
  - Alors le thème change immédiatement, sans redémarrage, et persiste (TEC-08)
- Scénario : par défaut
  - Étant donné une installation neuve
  - Quand j'ouvre l'app
  - Alors le thème suit le système
- Scénario : couleurs dynamiques en option (Q20)
  - Étant donné Android 12 ou plus
  - Quand j'active « Couleurs dynamiques (Material You) », désactivée par défaut
  - Alors la palette Material You remplace la palette AZYVENIA, immédiatement ; en la désactivant, la palette AZYVENIA revient. Sous Android 12, l'option est masquée.

**Hors périmètre** : thèmes personnalisés (Premium, Phase 4).
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-SET-05 — Langue de l'application
**En tant que** Youssef
**je veux** choisir la langue de l'app indépendamment de celle du téléphone
**afin d'**utiliser l'app dans ma langue préférée

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : choix
  - Étant donné les langues FR et EN
  - Quand je choisis EN
  - Alors l'app passe en anglais (API de locales par app, AppCompat sur minSdk 28)
- Scénario : système
  - Étant donné Android 13 ou plus
  - Quand je règle la langue dans les paramètres système de l'app
  - Alors l'app la respecte (`locales_config`)
- Scénario : langue non supportée (Q8)
  - Étant donné un téléphone en italien et aucun choix de langue dans l'app
  - Quand j'ouvre l'app
  - Alors elle s'affiche en anglais (TEC-11)
- Scénario : langue par défaut
  - Étant donné un téléphone en français ou en anglais
  - Quand j'ouvre l'app pour la première fois
  - Alors elle suit la langue du téléphone

**Hors périmètre** : contenu utilisateur (non traduit). Arabe et RTL (Phase 4, I18N).
**Questions ouvertes** : aucune (Q8 décidée : FR et EN, repli sur l'anglais).
**Notes UX / accessibilité** : chaque langue est affichée dans sa propre langue (« English », « Français »).

### US-SET-06 — Préférences de notifications
**En tant que** Martine
**je veux** régler l'heure par défaut des rappels, l'alerte par défaut des événements et l'accès aux canaux
**afin de** contrôler quand et comment je suis dérangée

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : statut des autorisations
  - Étant donné la section Notifications
  - Quand je l'ouvre
  - Alors je vois l'état de la permission de notifications et des alarmes exactes, avec un bouton pour corriger. Avec `USE_EXACT_ALARM` (Q11), la ligne « Alarmes exactes » indique « Actives » sans action ; en repli `SCHEDULE_EXACT_ALARM`, elle indique l'état et ouvre le réglage système « Alarmes et rappels ».
- Scénario : canaux
  - Étant donné un canal
  - Quand je le touche
  - Alors les réglages système du canal s'ouvrent
- Scénario : contenu sur l'écran de verrouillage
  - Étant donné l'option « Masquer le contenu sur l'écran verrouillé » (activée par défaut)
  - Quand une notification arrive téléphone verrouillé
  - Alors seul « Rappel AZYVENIA » est visible
- Scénario : délais de rappel par type de document (Q22)
  - Étant donné l'écran « Délais de rappel par type de document »
  - Quand je l'ouvre
  - Alors je vois chaque type avec son délai (par exemple « Identité : 6 mois avant », voir DOC-03), je peux le modifier ou choisir « Aucun rappel », et « Rétablir les valeurs par défaut » est disponible

**Hors périmètre** : « Ne pas déranger » interne.
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-SET-07 — Stockage et corbeille
**En tant que** Camille
**je veux** voir l'espace occupé par mes données et gérer la corbeille
**afin de** maîtriser la place prise sur mon téléphone

**Priorité** : Should
**Estimation** : S

**Critères d'acceptation**
- Scénario : détail
  - Étant donné la section Stockage
  - Quand je l'ouvre
  - Alors je vois l'espace occupé par les documents, les photos, l'audio et la base
- Scénario : corbeille
  - Étant donné des éléments en corbeille
  - Quand je choisis « Vider la corbeille »
  - Alors les éléments et leurs fichiers sont supprimés définitivement, après confirmation
- Scénario : purge automatique (Q19)
  - Étant donné la section Corbeille
  - Quand je l'ouvre
  - Alors un texte indique que les éléments sont supprimés définitivement 30 jours après leur mise à la corbeille (voir MEM-03)
- Scénario : espace faible
  - Étant donné moins de 200 Mo libres sur l'appareil
  - Quand j'importe un document
  - Alors un avertissement s'affiche

**Hors périmètre** : stockage cloud.
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-SET-08 — Export de sauvegarde locale (chiffrée)
**En tant que** Camille
**je veux** exporter toutes mes données dans un fichier protégé par mot de passe
**afin de** ne rien perdre si je change ou perds mon téléphone

**Priorité** : Must
**Estimation** : L

**Critères d'acceptation**
- Scénario : export
  - Étant donné la section Sauvegarde
  - Quand je choisis « Exporter » et un mot de passe (confirmé, force minimale)
  - Alors une archive chiffrée (base et fichiers) est créée à l'emplacement choisi via SAF (Drive, carte SD, téléchargements)
- Scénario : volume important
  - Étant donné 2 Go de documents
  - Quand j'exporte
  - Alors l'opération tourne en arrière-plan avec une notification de progression (service de premier plan ou travail WorkManager de longue durée), et peut être annulée
- Scénario : espace insuffisant
  - Étant donné un emplacement plein
  - Quand l'export échoue
  - Alors un message clair s'affiche, et aucun fichier partiel n'est laissé
- Scénario : rappel de sauvegarde
  - Étant donné aucune sauvegarde depuis 30 jours
  - Quand j'ouvre l'app
  - Alors une suggestion discrète de sauvegarde s'affiche (Could)
- Scénario : mot de passe oublié
  - Étant donné la saisie du mot de passe d'export
  - Quand je le confirme
  - Alors un message explicite indique qu'un mot de passe oublié rend la sauvegarde irrécupérable
- Scénario : export lisible (Q10)
  - Étant donné la section Sauvegarde
  - Quand je choisis « Exporter dans un format lisible »
  - Alors un avertissement s'affiche avant l'export : le fichier ne sera **pas chiffré**, toute personne ou app qui y accède pourra lire mes documents (identité, santé, salaires), il ne peut pas être restauré dans AZYVENIA et il est déconseillé de le stocker dans un cloud non chiffré. Après confirmation explicite (case à cocher et authentification si le verrouillage est actif), une archive ZIP est créée via SAF.
- Scénario : contenu de l'export lisible (Q10)
  - Étant donné l'archive lisible
  - Quand je l'ouvre sur un ordinateur
  - Alors elle contient un fichier JSON complet (notes, documents, rappels, événements, tags, catégories, liens, avec leurs UUID et dates en ISO 8601), des fichiers CSV par type d'élément (ouvrables dans un tableur, encodage UTF-8), et les fichiers joints déchiffrés dans leur format d'origine (PDF, images, audio), avec des noms lisibles. Aucune clé, aucun PIN ni code de récupération n'y figure.
- Scénario : interruption de l'export lisible
  - Étant donné un export lisible en cours
  - Quand il échoue ou est annulé
  - Alors aucune archive partielle n'est laissée, et les fichiers temporaires déchiffrés sont purgés (TEC-07)

**Hors périmètre** : sauvegarde automatique planifiée (Could), cloud (Phase 4), import d'un export lisible.
**Questions ouvertes** : aucune (Q10 décidée : export chiffré et export lisible avec avertissement).
**Notes UX / accessibilité** : —

### US-SET-09 — Restaurer une sauvegarde
**En tant que** Camille
**je veux** importer une sauvegarde sur un nouveau téléphone
**afin de** retrouver toutes mes données

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : restauration
  - Étant donné un fichier de sauvegarde et le bon mot de passe
  - Quand je restaure
  - Alors toutes les données, fichiers, rappels et alarmes sont restaurés, et les alarmes futures reprogrammées
- Scénario : mauvais mot de passe
  - Étant donné un mot de passe erroné
  - Quand je restaure
  - Alors « Mot de passe incorrect » s'affiche et aucune donnée n'est modifiée
- Scénario : données existantes
  - Étant donné des données déjà présentes
  - Quand je restaure
  - Alors je choisis « Remplacer » (avec confirmation) ou « Fusionner » (Could, dédoublonnage par UUID)
- Scénario : version plus récente
  - Étant donné une sauvegarde créée par une version plus récente de l'app
  - Quand je restaure
  - Alors un message demande de mettre à jour l'app
- Scénario : fichier corrompu
  - Étant donné une archive corrompue
  - Quand je restaure
  - Alors l'opération échoue proprement, sans état partiel (transaction)

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-SET-10 — Confidentialité : informations et suppression des données
**En tant que** Youssef
**je veux** savoir quelles données sont stockées et où, et pouvoir tout effacer
**afin de** garder le contrôle de mes informations personnelles

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : transparence
  - Étant donné la section Confidentialité
  - Quand je l'ouvre
  - Alors un texte clair explique : données locales et chiffrées sur l'appareil, aucun envoi de données personnelles au MVP, permissions utilisées et leur raison, politique de confidentialité (cohérente avec la section Data Safety de Google Play)
- Scénario : téléchargements techniques
  - Étant donné la section Confidentialité
  - Quand je la lis
  - Alors elle indique que les seuls échanges réseau possibles au MVP sont : les langues supplémentaires de reconnaissance du texte, fournies par Google Play (DOC-08, Play Asset Delivery), les rapports de plantage Firebase Crashlytics si je les ai activés, et la récupération du titre des liens si je l'ai activée (MEM-06). Aucune donnée personnelle n'est envoyée à ces occasions. Le texte sera complété en Phase 2 pour l'IA en ligne (Google Gemini sur Vertex AI, région UE, sur consentement : AI-12).
- Scénario : titre des liens (Q17)
  - Étant donné l'option « Récupérer le titre des liens », désactivée par défaut
  - Quand je l'active
  - Alors un texte explique que l'app contactera le site de chaque lien ajouté pour lire son titre (MEM-06)
- Scénario : tout effacer
  - Étant donné « Effacer toutes mes données »
  - Quand je confirme (double confirmation, saisie de « EFFACER »)
  - Alors la base, les fichiers, les préférences et les alarmes sont supprimés, et l'app revient à l'onboarding
- Scénario : rapports de plantage (Q13)
  - Étant donné l'option « Envoyer les rapports de plantage anonymes », désactivée par défaut
  - Quand je l'active
  - Alors un texte indique que les rapports sont transmis à Google (Firebase Crashlytics) et ne contiennent aucun contenu personnel ; la collecte démarre (TEC-12)
- Scénario : désactivation des rapports de plantage
  - Étant donné l'option activée
  - Quand je la désactive
  - Alors plus aucun rapport n'est envoyé et les rapports en attente sont supprimés
- Scénario : proposition à l'onboarding
  - Étant donné l'onboarding (SET-02)
  - Quand il se termine
  - Alors l'option peut être proposée une fois, avec « Oui » et « Non » de poids égal, jamais pré-cochée

**Hors périmètre** : verrouillage de l'app (SET-11, SET-12), permissions de l'IA (Phase 2), analytics produit (aucun au MVP).
**Questions ouvertes** : aucune (Q13 décidée : Firebase Crashlytics, opt-in).
**Notes UX / accessibilité** : —

### US-SET-11 — Verrouillage de l'app (biométrie / code de l'appareil)
**En tant que** Camille
**je veux** protéger l'ouverture de l'app par biométrie ou par le code du téléphone
**afin qu'**une personne qui emprunte mon téléphone ne voie pas mes documents

**Priorité** : Must (remontée depuis Could, décision Q3 du 2026-12-18)
**Estimation** : M (inchangée après Q37 : la gestion des clés Keystore invalidées à l'enrôlement est mutualisée avec SET-12 dans `:core:security`)

**Critères d'acceptation**
- Scénario : activation
  - Étant donné l'option activée sans code PIN AZYVENIA
  - Quand j'ouvre l'app ou y reviens après 1 min d'inactivité (délai paramétrable)
  - Alors BiometricPrompt s'affiche, avec le code de l'appareil en repli (DEVICE_CREDENTIAL). Si un PIN AZYVENIA est défini (SET-12), le repli est le PIN AZYVENIA et non le code de l'appareil (Q25).
- Scénario : gratuit
  - Étant donné un utilisateur sans abonnement (y compris après l'arrivée de Premium en Phase 4)
  - Quand il ouvre Paramètres > Sécurité
  - Alors le verrouillage par biométrie, code de l'appareil et PIN AZYVENIA est disponible sans restriction (Q25)
- Scénario : aucune biométrie configurée
  - Étant donné un appareil sans biométrie ni code
  - Quand j'active l'option
  - Alors un message invite à configurer un verrouillage d'écran
- Scénario : apps récentes
  - Étant donné le verrouillage actif
  - Quand j'affiche les apps récentes
  - Alors le contenu est masqué
- Scénario : proposition à l'onboarding
  - Étant donné le dernier écran d'onboarding (SET-02)
  - Quand je le parcours
  - Alors l'app me propose d'activer le verrouillage (biométrie ou code PIN AZYVENIA), avec « Plus tard » possible
- Scénario : désactivation
  - Étant donné le verrouillage actif
  - Quand je le désactive dans Paramètres > Sécurité
  - Alors une authentification est d'abord exigée
- Scénario : échecs répétés
  - Étant donné plusieurs échecs biométriques
  - Quand le système bloque temporairement la biométrie
  - Alors le repli vers le code de l'appareil ou le code PIN AZYVENIA reste proposé
- Scénario : rappels pendant le verrouillage
  - Étant donné l'app verrouillée
  - Quand un rappel se déclenche
  - Alors la notification arrive normalement (sans contenu sensible si l'option SET-06 est active). Toucher la notification ouvre d'abord l'écran de déverrouillage, puis le rappel.
- Scénario : clé de déverrouillage biométrique liée à l'enrôlement (Q37)
  - Étant donné l'activation du déverrouillage biométrique
  - Quand l'option est mise en place
  - Alors une clé Android Keystore dédiée est créée avec `setUserAuthenticationRequired(true)` et `setInvalidatedByBiometricEnrollment(true)` (`:core:security`), et chaque déverrouillage biométrique passe par un `CryptoObject` utilisant cette clé (biométrie de classe forte, BIOMETRIC_STRONG). Cette clé ne protège que l'accès à l'interface, jamais les données (TEC-16) ; elle est distincte de la clé de récupération du PIN (SET-12).
- Scénario : nouvelle biométrie enregistrée sur le téléphone (Q37)
  - Étant donné qu'une empreinte ou un visage a été ajouté dans les réglages du téléphone après l'activation du déverrouillage biométrique
  - Quand j'ouvre l'app ou y reviens après le délai de reverrouillage
  - Alors la biométrie n'est **pas** proposée (clé invalidée, `KeyPermanentlyInvalidatedException` gérée sans crash) : l'app affiche directement la saisie du **code PIN AZYVENIA** (ou, si aucun PIN AZYVENIA n'est défini, le **code de l'appareil**), avec un message neutre : « Une nouvelle empreinte ou un nouveau visage a été enregistré sur ce téléphone. Saisissez votre code pour réactiver le déverrouillage biométrique. » La biométrie nouvellement ajoutée n'ouvre donc jamais l'app sans code.
- Scénario : réactivation de la biométrie après saisie du code (Q37)
  - Étant donné un déverrouillage biométrique invalidé
  - Quand je saisis une fois mon code PIN AZYVENIA (ou le code de l'appareil sans PIN AZYVENIA) avec succès
  - Alors l'app crée une nouvelle clé, réactive le déverrouillage biométrique et me le confirme ; les ouvertures suivantes proposent de nouveau la biométrie. Si un PIN AZYVENIA est défini, la récupération biométrique du PIN reste soumise à sa propre réactivation (Q34, SET-12), proposée dans le même parcours.
- Scénario : biométrie retirée ou changée pendant l'activation
  - Étant donné toutes les biométries supprimées du téléphone
  - Quand j'ouvre l'app
  - Alors le repli (PIN AZYVENIA ou code de l'appareil) est proposé, sans crash ; l'option biométrique reste affichée comme « à réactiver » dans Paramètres > Sécurité
- Scénario : Android 9 et 10
  - Étant donné un appareil sous Android 9 ou 10
  - Quand le verrouillage est actif
  - Alors la biométrie et le repli sur le code de l'appareil fonctionnent (bibliothèque AndroidX Biometric, sans Google Play Services)

**Hors périmètre** : code PIN propre à l'app et sa récupération (SET-12). Déverrouillage par élément (SEC-03, Phase 4). Code de l'appareil oublié : géré par le système Android, hors app.
**Questions ouvertes** : délai de reverrouillage par défaut (proposition : 1 min) et valeurs proposées (immédiat, 1 min, 5 min, 15 min) ? Q41 (appareils ne disposant que d'une biométrie de classe faible, incompatible avec une clé invalidée à l'enrôlement). Q34 et Q37 sont décidées (D21, D27).
**Notes UX / accessibilité** : l'écran de verrouillage est compatible TalkBack (« AZYVENIA est verrouillée. Déverrouiller »). Aucun contenu n'apparaît derrière l'écran de verrouillage pendant l'animation d'ouverture.

### US-SET-12 — Code PIN propre à AZYVENIA
**En tant que** Martine
**je veux** protéger l'app par un code PIN qui lui est propre, différent du code de mon téléphone
**afin que** mes proches, qui connaissent le code de mon téléphone, ne puissent pas consulter mes documents, et que je puisse protéger l'app même sans biométrie

**Priorité** : Must (décision Q3 du 2026-12-18), gratuit (Q25)
**Estimation** : L (réestimée depuis M : phrase de récupération, parcours de récupération biométrique et réinitialisation, décision Q25)

**Critères d'acceptation**
- Scénario : création
  - Étant donné Paramètres > Sécurité
  - Quand je choisis « Code PIN AZYVENIA »
  - Alors je saisis un code de 6 chiffres puis le confirme. Les codes trop simples (123456, 000000...) sont refusés avec une explication.
- Scénario : déverrouillage
  - Étant donné le PIN actif
  - Quand j'ouvre l'app ou y reviens après le délai de reverrouillage (SET-11)
  - Alors l'écran de saisie du PIN s'affiche. Si la biométrie est aussi activée, elle est proposée en premier, et le PIN AZYVENIA sert de repli (à la place du code de l'appareil).
- Scénario : stockage sécurisé du PIN
  - Étant donné un PIN défini
  - Quand on inspecte les données de l'app
  - Alors le PIN n'est stocké nulle part en clair (empreinte salée et dérivation lente, protégée par `:core:security`)
- Scénario : tentatives échouées
  - Étant donné 5 PIN erronés consécutifs
  - Quand je réessaie
  - Alors un délai d'attente croissant s'applique (par exemple 30 s, puis 1 min, puis 5 min), affiché avec un compte à rebours. Le délai survit au redémarrage de l'app.
- Scénario : phrase de récupération générée à l'activation (Q25)
  - Étant donné que je viens de confirmer mon PIN
  - Quand l'activation se termine
  - Alors l'app génère un code de récupération aléatoire (format décidé, Q35 : voir le scénario suivant), l'affiche une seule fois avec la consigne de le noter hors du téléphone, puis me demande de ressaisir un groupe tiré au hasard pour vérifier que je l'ai noté. Je peux choisir « Je la noterai plus tard » : l'app me le rappelle alors discrètement dans Paramètres > Sécurité, et je peux en générer une nouvelle (l'ancienne devient invalide) après saisie du PIN.
- Scénario : format du code de récupération (Q35)
  - Étant donné un code de récupération généré
  - Quand il s'affiche
  - Alors il compte **24 caractères en 6 groupes de 4** séparés par des tirets (par exemple `7KQM-R4TZ-...`), tirés par un générateur cryptographique (`SecureRandom`) dans un alphabet de majuscules et de chiffres **sans caractères ambigus** (ni O ni 0, ni I ni 1, ni L), soit au moins 115 bits d'entropie. Il est identique quelle que soit la langue de l'app.
- Scénario : saisie tolérante du code
  - Étant donné l'écran de saisie du code de récupération
  - Quand je le tape en minuscules, sans tirets ou avec des espaces
  - Alors il est accepté (normalisation avant vérification). Un caractère hors alphabet est signalé sur le groupe concerné.
- Scénario : stockage de la phrase
  - Étant donné une phrase de récupération générée
  - Quand on inspecte les données de l'app, les journaux et les exports
  - Alors elle n'apparaît nulle part en clair (empreinte salée et dérivation lente, comme le PIN). L'écran qui l'affiche est protégé par FLAG_SECURE (ni capture d'écran ni aperçu dans les apps récentes).
- Scénario : PIN oublié, récupération par biométrie
  - Étant donné que la biométrie est activée dans AZYVENIA, qu'aucune nouvelle biométrie n'a été enregistrée depuis, et que j'ai oublié mon PIN
  - Quand je touche « Code oublié » puis m'authentifie par biométrie (classe forte, BIOMETRIC_STRONG, via un `CryptoObject` utilisant la clé de récupération)
  - Alors je définis un nouveau PIN (avec confirmation), sans perte de données. La phrase de récupération existante reste valide.
- Scénario : clé de récupération biométrique liée à l'enrôlement (Q34)
  - Étant donné l'activation de la biométrie avec un PIN AZYVENIA défini
  - Quand la récupération biométrique est mise en place
  - Alors une clé Android Keystore dédiée est créée avec `setUserAuthenticationRequired(true)` et `setInvalidatedByBiometricEnrollment(true)` (`:core:security`). Cette clé ne protège que la récupération du PIN, jamais les données (TEC-16).
- Scénario : nouvelle biométrie enregistrée (Q34)
  - Étant donné qu'une empreinte ou un visage a été ajouté dans les réglages du téléphone après la mise en place de la récupération
  - Quand je touche « Code oublié »
  - Alors la récupération par biométrie n'est plus proposée (clé invalidée, `KeyPermanentlyInvalidatedException` gérée sans crash) ; un message explique pourquoi et propose la phrase de récupération, qui reste valable, puis la réinitialisation en dernier recours
- Scénario : réactivation de la récupération biométrique
  - Étant donné une récupération biométrique invalidée
  - Quand je me déverrouille ensuite avec mon PIN
  - Alors l'app signale une fois que la récupération par biométrie a été désactivée à la suite d'un changement de biométrie, et me propose de la réactiver (nouvelle clé, après saisie du PIN)
- Scénario : PIN oublié, récupération par phrase
  - Étant donné que la biométrie n'est pas configurée (ou est bloquée) et que j'ai noté ma phrase
  - Quand je touche « Code oublié » puis saisis la phrase
  - Alors je définis un nouveau PIN, sans perte de données, et une nouvelle phrase de récupération est générée (l'ancienne est invalidée). Les saisies de phrase erronées sont soumises aux mêmes délais croissants que le PIN.
- Scénario : PIN oublié, réinitialisation des données (dernier recours)
  - Étant donné que je n'ai ni biométrie configurée ni phrase de récupération
  - Quand je choisis « Réinitialiser l'application »
  - Alors un avertissement clair indique que **toutes les données de cet appareil seront définitivement effacées** et qu'elles ne pourront être récupérées qu'à partir d'une sauvegarde exportée (SET-08), avec la date de la dernière sauvegarde si elle est connue. Après une double confirmation (saisie de « EFFACER »), l'effacement est identique à SET-10 (base, fichiers, clés, alarmes), puis l'app propose « Restaurer une sauvegarde » (SET-09) ou « Recommencer ».
- Scénario : avertissement à la création
  - Étant donné la création du PIN
  - Quand je le confirme
  - Alors l'app explique les trois voies de récupération et recommande d'activer aussi la biométrie et de faire un export de sauvegarde
- Scénario : code de l'appareil non accepté
  - Étant donné un PIN AZYVENIA défini
  - Quand je cherche à déverrouiller ou récupérer l'accès avec le code du téléphone
  - Alors ce n'est pas possible (sinon le PIN perdrait son intérêt face aux proches qui connaissent ce code)
- Scénario : changement du PIN
  - Étant donné le PIN actif
  - Quand je le change
  - Alors l'ancien PIN est d'abord exigé
- Scénario : rotation et mort du processus
  - Étant donné une saisie de PIN en cours
  - Quand je pivote l'écran ou que le processus est tué
  - Alors l'app reste verrouillée et la saisie partielle n'est jamais conservée sur le disque

**Hors périmètre** : mot de passe alphanumérique, déverrouillage par élément (SEC-03), effacement automatique après N échecs, récupération par e-mail ou par compte (aucun compte au MVP).
**Questions ouvertes** : Q25, Q34, Q35 et Q37 décidées (Q37 : voir SET-11, le PIN AZYVENIA sert à réactiver le déverrouillage biométrique après l'enregistrement d'une nouvelle biométrie). Reste : longueur du PIN, 6 chiffres imposés ou 4 à 8 au choix (recommandation : 6 imposés) ?
**Note de sécurité** : le verrouillage est un contrôle d'accès à l'interface ; les clés de données ne dépendent ni du PIN ni de la phrase (TEC-16). Changer de PIN ne rechiffre donc rien, et la réinitialisation est la seule voie lorsque aucune récupération n'est possible.
**Notes UX / accessibilité** : le code de récupération est lisible par TalkBack caractère par caractère et groupe par groupe (« Groupe 1 : 7, K, Q, M »), affiché en police à chasse fixe, sans troncature à 200 %. Pavé numérique avec cibles de 48 dp minimum, compatible TalkBack (chiffres annoncés, puis « 3 chiffres saisis sur 6 », sans répéter les chiffres saisis). Le clavier peut être mélangé (option, désactivée par défaut pour l'accessibilité). Les erreurs sont annoncées et ne reposent pas uniquement sur une vibration ou une couleur.
**Données sensibles** : oui (secrets d'authentification : PIN et phrase de récupération).
