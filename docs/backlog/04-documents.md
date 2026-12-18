# Epic DOC — Documents

**Objectif** : un coffre local pour les papiers importants (factures, contrats, bulletins de salaire, garanties, documents administratifs, notices), avec leurs dates clés.
**Données hautement sensibles** : identité, revenus, santé. Stockage privé obligatoire. **Chiffrement des fichiers et de la base dès le MVP** (Q3 décidée : TEC-05, TEC-07, TEC-16). Ne jamais exposer dans les « Récents » du sélecteur système ni dans les sauvegardes système.
**Sans Google Play Services** (Q6 décidée le 2026-12-18, maintenue après Q28) : scan avec **CameraX + OpenCV**, OCR avec **Tesseract** (licence Apache 2.0, par exemple via tesseract4android), rendu PDF avec **`PdfRenderer`** (framework). Aucune dépendance à ML Kit. Option future : PaddleOCR via LiteRT si la qualité de Tesseract est insuffisante.
**Langues OCR** (Q24 décidée le 2026-12-18) : données Tesseract livrées avec l'app puis copiées en stockage interne. FR et EN embarqués dans les assets ; autres langues (dont l'arabe) via **Play Asset Delivery** à la demande (la distribution se fait uniquement sur Google Play, Q28). Aucun serveur d'hébergement AZYVENIA.

**Position critique sur le MVP**
| Fonction | Proposition | Justification |
|---|---|---|
| Import PDF et images | **Must** | Cœur de la valeur. Coût faible (SAF et Photo Picker). |
| Métadonnées, dates, garantie | **Must** | C'est ce qui permet les rappels, donc la différenciation. |
| Scan caméra | **Should** | CameraX + OpenCV : universel (avec ou sans GMS) et hors ligne, mais plus coûteux à développer qu'un scanner clé en main (détection des bords, perspective, contraste, ajustement manuel). En repli, une photo simple suffit au MVP. |
| OCR (texte brut pour la recherche) | **Should** | Tesseract fonctionne sur l'appareil, hors ligne, sans GMS et sans coût. FR et EN immédiatement disponibles, autres langues via Play Asset Delivery. Plus lent et un peu moins précis que ML Kit. Utile pour la recherche, mais pas indispensable pour la première release. |
| Chiffrement et verrouillage | **Must** | Décision Q3 : TEC-05, TEC-07, DOC-11, SET-11, SET-12. |
| OCR **structuré** (montant, date, commerçant) | **Won't (Phase 2)** | Relève de Smart Capture. La fiabilité est incertaine et l'UX de validation est complexe. |
| Classification automatique | **Won't (Phase 2)** | Au MVP, l'utilisateur choisit le type. |
| Catégories personnalisables | **Should** | Liste par défaut au MVP, personnalisation ensuite. |

### US-DOC-01 — Importer un PDF ou une image
**En tant que** Camille
**je veux** importer un PDF ou une image depuis mon téléphone
**afin de** conserver mes documents importants au même endroit

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : import d'un PDF
  - Étant donné le sélecteur système
  - Quand je choisis un PDF
  - Alors il est copié en local, une miniature de la première page est générée et le formulaire de métadonnées s'ouvre, avec le nom de fichier pré-rempli comme titre
- Scénario : import multiple
  - Étant donné 3 images sélectionnées
  - Quand je les importe
  - Alors je choisis entre « 1 document de 3 pages » et « 3 documents séparés »
- Scénario : PDF protégé par mot de passe
  - Étant donné un PDF chiffré
  - Quand je l'importe
  - Alors il est stocké, la miniature est remplacée par une icône générique et un message indique que l'aperçu est indisponible
- Scénario : fichier corrompu ou format non supporté
  - Étant donné un fichier .docx
  - Quand je l'importe
  - Alors un message indique les formats acceptés (PDF, JPG, PNG, HEIC, WEBP)
- Scénario : fichier trop volumineux (Q19)
  - Étant donné un PDF de plus de 50 Mo
  - Quand je l'importe
  - Alors un message indique la limite de 50 Mo par fichier, et aucun document n'est créé (TEC-07)
- Scénario : image sans métadonnées (Q18)
  - Étant donné une image contenant une localisation GPS
  - Quand je l'importe comme document
  - Alors la copie stockée ne contient plus de métadonnées EXIF (TEC-07)
- Scénario : interruption
  - Étant donné un import en cours
  - Quand je pivote l'écran ou quitte l'app
  - Alors l'import se termine ou est proprement annulé, sans document fantôme

**Hors périmètre** : formats bureautiques (Could en Phase 3), e-mails.
**Questions ouvertes** : support des formats Office (Phase 3, Could). La limite de taille est décidée (Q19 : 50 Mo).
**Notes UX / accessibilité** : progression annoncée.

### US-DOC-02 — Renseigner les informations d'un document
**En tant que** Camille
**je veux** saisir le type, l'émetteur, la date d'émission, la date d'expiration, le montant et des notes
**afin de** retrouver et exploiter le document (échéances, montants)

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : champs
  - Étant donné le formulaire
  - Quand je l'ouvre
  - Alors les champs sont : titre (requis), type (Facture, Contrat, Bulletin de salaire, Garantie, Administratif, Identité, Santé, Notice, Autre), catégorie, émetteur, date d'émission, date d'expiration, montant et devise (par défaut ceux de la locale), tags et notes
- Scénario : incohérence de dates
  - Étant donné une date d'expiration antérieure à la date d'émission
  - Quand je valide
  - Alors une erreur explicite s'affiche sur le champ
- Scénario : enregistrement minimal
  - Étant donné seulement un titre
  - Quand je valide
  - Alors le document est enregistré (tous les autres champs sont optionnels)
- Scénario : montant
  - Étant donné la locale FR
  - Quand je saisis « 650,50 »
  - Alors le montant est interprété comme 650,50 €. Il est stocké en unités mineures, sans flottant.

**Hors périmètre** : pré-remplissage par OCR (Phase 2).
**Questions ouvertes** : aucune au MVP. Le verrouillage par élément des types « Identité » et « Santé » reste en Phase 4 (SEC-03) : au MVP, toute l'app est chiffrée et verrouillable (Q3).
**Notes UX / accessibilité** : sélecteurs de date accessibles (DatePicker Material 3, saisie clavier possible).

### US-DOC-03 — Proposer un rappel à partir d'une date d'expiration
**En tant que** Camille
**je veux** que l'app me propose un rappel quand je saisis une date d'expiration
**afin de** ne plus découvrir trop tard qu'un document a expiré

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : proposition
  - Étant donné un document de type Contrat avec une date d'expiration au 01/06/2027
  - Quand j'enregistre le document
  - Alors l'app propose « Me rappeler 60 jours avant » (délai par défaut du type Contrat). Le délai est modifiable pour ce document (7, 30, 60, 90 jours, 6 mois ou personnalisé), et l'option est cochée par défaut.
- Scénario : délai par type de document (Q22)
  - Étant donné un document de type Identité (passeport, carte d'identité, titre de séjour) qui expire le 01/06/2027
  - Quand j'enregistre le document
  - Alors le rappel proposé est « 6 mois avant », soit le 01/12/2026
- Scénario : délais modifiables (Q22)
  - Étant donné Paramètres > Notifications > « Délais de rappel par type de document » (SET-06)
  - Quand je passe le délai du type Contrat à 90 jours
  - Alors les prochains documents de ce type proposent 90 jours. Les rappels déjà créés ne changent pas.
- Scénario : délai supérieur au temps restant
  - Étant donné un passeport qui expire dans 2 mois (délai par défaut : 6 mois)
  - Quand j'enregistre le document
  - Alors l'app propose un rappel demain matin (heure par défaut des rappels), avec la mention « Expire dans 2 mois », plutôt qu'un rappel dans le passé
- Scénario : liaison
  - Étant donné que j'accepte
  - Quand le rappel est créé
  - Alors il est lié au document (TEC-06) et apparaît dans Reminders
- Scénario : modification de la date
  - Étant donné un rappel automatique
  - Quand je change la date d'expiration
  - Alors l'app propose de décaler le rappel
- Scénario : date passée
  - Étant donné une date d'expiration déjà passée
  - Quand j'enregistre
  - Alors aucun rappel n'est proposé, et le document est marqué « Expiré »

**Délais par défaut (Q22 décidée, valeurs initiales modifiables)**
| Type | Délai proposé avant la date d'expiration ou d'échéance |
|---|---|
| Identité (passeport, carte d'identité, titre de séjour) | 6 mois |
| Contrat | 60 jours (laisse le temps de résilier) |
| Facture (échéance de paiement) | 3 jours |
| Garantie | 30 jours (voir DOC-04) |
| Administratif, Santé, Autre | 30 jours |
| Bulletin de salaire, Notice | Aucun rappel proposé par défaut |

**Hors périmètre** : —
**Questions ouvertes** : aucune (Q22 décidée). Les valeurs du tableau sont des propositions du PO, ajustables sans nouvelle décision.
**Notes UX / accessibilité** : —

### US-DOC-04 — Gestion des garanties
**En tant que** Camille
**je veux** indiquer qu'un document est une preuve d'achat avec une garantie (produit, date d'achat, durée)
**afin d'**être prévenue avant la fin de garantie et de retrouver la facture si le produit tombe en panne

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : calcul
  - Étant donné un achat le 15/03/2026 avec une garantie de 24 mois
  - Quand j'enregistre
  - Alors la fin de garantie est calculée au 15/03/2028 et un rappel est proposé 30 jours avant
- Scénario : vue garanties
  - Étant donné plusieurs garanties
  - Quand j'ouvre le filtre « Garanties actives »
  - Alors je vois les produits triés par date de fin, avec « Expire dans X mois »
- Scénario : garantie expirée
  - Étant donné une garantie passée
  - Quand j'affiche la liste
  - Alors elle est dans « Expirées » et ne déclenche plus de rappel
- Scénario : durée par défaut
  - Étant donné la locale FR
  - Quand je coche « Garantie »
  - Alors la durée proposée par défaut est 24 mois (garantie légale de conformité UE), modifiable
- Scénario : type de garantie (Q23)
  - Étant donné une garantie en cours de saisie
  - Quand j'ouvre le champ optionnel « Type de garantie »
  - Alors je peux choisir « Légale » ou « Commerciale » (extension du vendeur ou du fabricant), ou ne rien choisir. Le type est affiché dans la fiche et dans la vue « Garanties actives ».

**Hors périmètre** : retours produits et lien vers un Achat (Phase 3, Shopping).
**Questions ouvertes** : aucune (Q23 décidée : champ optionnel « type de garantie », légale ou commerciale). Aucun conseil juridique n'est donné par l'app sur l'étendue de chaque garantie.
**Notes UX / accessibilité** : —

### US-DOC-05 — Liste et consultation des documents
**En tant que** Martine
**je veux** parcourir mes documents par type ou catégorie et les ouvrir
**afin de** présenter un justificatif rapidement

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : liste
  - Étant donné des documents
  - Quand j'ouvre Memory > Documents
  - Alors je vois les miniatures, le titre, le type, la date et des badges (« Expire bientôt », « Expiré »)
- Scénario : visionneuse
  - Étant donné un PDF de plusieurs pages
  - Quand je l'ouvre
  - Alors une visionneuse intégrée (`PdfRenderer` du framework, sans bibliothèque tierce ni GMS) permet de défiler et de zoomer, sans réseau, à partir du fichier déchiffré de manière temporaire (TEC-07)
- Scénario : ouvrir avec une autre app
  - Étant donné un document
  - Quand je choisis « Ouvrir avec »
  - Alors il est partagé via un FileProvider avec une permission temporaire de lecture
- Scénario : vide
  - Étant donné aucun document
  - Quand j'ouvre la liste
  - Alors une invite à importer ou scanner s'affiche

**Hors périmètre** : annotation de PDF.
**Questions ouvertes** : —
**Notes UX / accessibilité** : la visionneuse annonce « Page 2 sur 5 ».

### US-DOC-06 — Modifier, partager, supprimer un document
**En tant que** Camille
**je veux** modifier les informations, partager ou supprimer un document
**afin de** garder un coffre à jour et envoyer un justificatif

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : partage
  - Étant donné un document
  - Quand je choisis « Partager »
  - Alors la feuille de partage système s'ouvre avec le fichier d'origine, et un avertissement de confidentialité s'affiche pour les types Identité et Salaire
- Scénario : suppression
  - Étant donné un document lié à un rappel de garantie
  - Quand je le supprime
  - Alors il va dans la corbeille, et l'app propose de supprimer aussi le rappel auto-généré (case cochée)
- Scénario : remplacement du fichier
  - Étant donné un document
  - Quand je remplace le fichier (nouvelle version)
  - Alors les métadonnées et les liens sont conservés

**Hors périmètre** : —
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-DOC-07 — Scanner un document avec l'appareil photo (CameraX + OpenCV, sans GMS)
**En tant que** Youssef
**je veux** scanner un papier avec détection des bords, correction de perspective et amélioration du contraste, sur n'importe quel téléphone Android et sans connexion
**afin d'**obtenir un document lisible sans scanner, même sur un appareil sans Google Play Services

**Priorité** : Should
**Estimation** : L (réestimée depuis M : le scanner est développé par l'équipe au lieu d'être fourni par ML Kit)

**Critères d'acceptation**
- Scénario : fonctionne sans GMS
  - Étant donné un appareil dont les Google Play Services sont désactivés ou obsolètes
  - Quand je choisis « Scanner »
  - Alors le scanner fonctionne exactement comme sur un appareil avec GMS
- Scénario : hors ligne
  - Étant donné le mode avion
  - Quand je scanne un document
  - Alors tout le traitement (capture, détection, recadrage, amélioration) s'effectue sur l'appareil, et aucune image n'est envoyée
- Scénario : détection des bords en direct
  - Étant donné l'aperçu caméra (CameraX) pointé sur une feuille posée sur une table contrastée
  - Quand le document est dans le cadre
  - Alors son contour est détecté et surligné en direct (OpenCV), sans saccade perceptible de l'aperçu
- Scénario : capture et correction de perspective
  - Étant donné un contour détecté
  - Quand je déclenche la capture (bouton, ou capture automatique quand l'image est stable, si l'option est activée)
  - Alors la page est recadrée et redressée (correction de perspective) en un rectangle
- Scénario : ajustement manuel
  - Étant donné une détection imparfaite ou absente (fond uni, faible lumière, document froissé)
  - Quand j'arrive sur l'écran de recadrage
  - Alors je peux déplacer les 4 coins à la main. Si aucun bord n'est détecté, l'image entière est proposée par défaut.
- Scénario : amélioration du contraste
  - Étant donné une page recadrée
  - Quand je choisis un filtre
  - Alors je peux choisir entre « Original », « Couleur améliorée » et « Noir et blanc (document) ». Le filtre par défaut est « Couleur améliorée ».
- Scénario : scan multipage
  - Étant donné le scanner
  - Quand je scanne 3 pages, puis en réordonne ou en supprime une
  - Alors un PDF des pages restantes est créé dans l'ordre choisi, puis chiffré (TEC-07), et le formulaire de métadonnées s'ouvre (DOC-02)
- Scénario : permission caméra refusée
  - Étant donné que j'ai refusé la permission caméra
  - Quand je choisis « Scanner »
  - Alors une explication s'affiche, avec un lien vers les réglages et l'alternative « Importer une image » (DOC-01)
- Scénario : annulation et interruption
  - Étant donné un scan en cours
  - Quand j'annule, pivote l'écran ou reçois un appel
  - Alors aucun document n'est créé en cas d'annulation. En cas de rotation ou d'interruption, les pages déjà capturées sont conservées.
- Scénario : appareil d'entrée de gamme
  - Étant donné un appareil modeste (proposition : 3 Go de RAM)
  - Quand je scanne
  - Alors la détection en direct peut être allégée (fréquence réduite), mais le scan aboutit sans crash ni erreur de mémoire
- Scénario : aucune copie en clair
  - Étant donné les images intermédiaires du scan
  - Quand le PDF est enregistré ou le scan annulé
  - Alors les fichiers temporaires sont supprimés, et rien n'est écrit dans la galerie

**Hors périmètre** : OCR (DOC-08). Scanner basé sur un modèle de segmentation par IA (option future si la détection OpenCV est insuffisante). Scanner ML Kit (abandonné, Q6).
**Questions ouvertes** : capture automatique activée par défaut ? Format de sortie : PDF uniquement, ou aussi JPEG pour une page unique ? Qualité ou résolution cible du PDF (compromis lisibilité et taille) ?
**Notes UX / accessibilité** : l'écran de scan est entièrement développé par l'équipe, son accessibilité est donc à notre charge. TalkBack annonce « Document détecté », « Aucun document détecté, rapprochez-vous » et « Page 2 capturée ». Le déclenchement manuel est toujours disponible (pas uniquement l'automatique). Les coins de recadrage sont des cibles d'au moins 48 dp, avec une alternative accessible (bouton « Utiliser la détection automatique » ou « Image entière »). Le flash est contrôlable et annoncé.
**Données sensibles** : oui (documents scannés).

### US-DOC-08 — OCR local pour la recherche par contenu (Tesseract, sans GMS)
**En tant que** Camille
**je veux** que le texte de mes documents soit reconnu automatiquement sur mon téléphone, dans ma langue
**afin de** retrouver une facture en cherchant un mot qu'elle contient (« Darty »), sans que mes documents quittent l'appareil

**Priorité** : Should
**Estimation** : L (réestimée depuis M : intégration native de Tesseract, prétraitement OpenCV, gestion du téléchargement des langues)

**Critères d'acceptation**
- Scénario : fonctionne sans GMS
  - Étant donné un appareil dont les Google Play Services sont désactivés ou obsolètes
  - Quand un document en français ou en anglais est importé ou scanné
  - Alors l'OCR fonctionne exactement comme sur un appareil avec GMS (Tesseract, aucune dépendance ML Kit). Seul le téléchargement de langues supplémentaires dépend de Google Play.
- Scénario : reconnaissance en arrière-plan
  - Étant donné une image ou un PDF importé (les pages PDF sont rendues en images via `PdfRenderer`)
  - Quand l'OCR s'exécute en arrière-plan (WorkManager), après un prétraitement OpenCV (redressement, binarisation)
  - Alors le texte extrait est indexé (TEC-10), sans bloquer l'UI, et un indicateur « Analyse du texte en cours » est visible sur la fiche
- Scénario : recherche
  - Étant donné une facture contenant « Darty »
  - Quand je cherche « darty »
  - Alors le document apparaît, avec un extrait du passage
- Scénario : hors ligne
  - Étant donné le mode avion et la langue du document déjà installée
  - Quand l'OCR s'exécute
  - Alors il fonctionne entièrement sur l'appareil, et aucune donnée n'est envoyée
- Scénario : langues embarquées disponibles dès l'installation (Q24)
  - Étant donné une installation neuve, en mode avion
  - Quand j'importe un document en français ou en anglais
  - Alors l'OCR fonctionne sans aucun téléchargement : les données FR et EN (variante compacte « fast ») sont livrées dans les assets de l'app
- Scénario : copie en stockage interne
  - Étant donné le premier lancement, ou une mise à jour de l'app qui change la version des données de langue
  - Quand l'OCR est initialisé (en arrière-plan, sans bloquer le démarrage)
  - Alors les fichiers `traineddata` FR et EN sont copiés des assets vers le stockage interne privé de l'app (Tesseract a besoin d'un chemin de fichier). La copie est atomique (fichier temporaire puis renommage), vérifiée (taille ou empreinte) et refaite si elle est absente ou corrompue. Un import pendant la copie est mis en file d'attente, sans erreur.
- Scénario : téléchargement d'une langue à la demande (Play Asset Delivery)
  - Étant donné l'écran « Langues de reconnaissance du texte » (Settings > Stockage, ou depuis la fiche d'un document)
  - Quand je choisis « Arabe »
  - Alors la taille du téléchargement est affichée avant confirmation, l'asset pack de la langue est demandé à Google Play (mode `on-demand`) avec une progression annoncée, puis le fichier est copié en stockage interne et la langue devient disponible hors ligne. Aucune donnée utilisateur n'est envoyée ; seule la demande du pack de langue transite par Google Play.
- Scénario : téléchargement impossible
  - Étant donné l'absence de réseau, une coupure, un espace insuffisant ou Google Play indisponible sur l'appareil
  - Quand le téléchargement d'une langue échoue
  - Alors un message clair s'affiche selon la cause (réseau, espace, Google Play à mettre à jour), le téléchargement peut être relancé, aucun fichier partiel n'est utilisé, et les documents en attente de cette langue sont traités dès que la langue est installée. FR et EN restent utilisables.
- Scénario : réseau mobile
  - Étant donné un pack de langue volumineux et une connexion en données mobiles
  - Quand je demande la langue
  - Alors l'app respecte la demande de confirmation de Google Play pour les téléchargements en données mobiles, et me propose d'attendre le Wi-Fi
- Scénario : suppression d'une langue
  - Étant donné une langue téléchargée
  - Quand je la supprime
  - Alors la copie en stockage interne et l'asset pack sont supprimés, et l'espace est libéré. Le texte déjà reconnu reste indexé. FR et EN, embarqués, ne peuvent pas être supprimés.
- Scénario : restauration sur un nouveau téléphone
  - Étant donné une sauvegarde restaurée (SET-09) contenant des documents en arabe
  - Quand je relance l'OCR de ces documents
  - Alors l'app propose de télécharger la langue manquante (les packs de langue ne font pas partie de l'export)
- Scénario : choix de la langue d'un document
  - Étant donné un document
  - Quand l'OCR s'exécute
  - Alors il utilise par défaut la langue de l'app et les langues installées choisies dans les réglages. Je peux relancer l'OCR d'un document avec une autre langue depuis sa fiche.
- Scénario : performance et batterie
  - Étant donné un PDF de 20 pages
  - Quand l'OCR s'exécute
  - Alors les pages sont traitées une par une, en arrière-plan, avec les contraintes WorkManager (batterie non faible), sans erreur de mémoire. Le traitement reprend où il s'était arrêté s'il est interrompu. Proposition de cible : < 5 s par page A4 sur l'appareil de référence.
- Scénario : échec
  - Étant donné une image illisible
  - Quand l'OCR échoue ou ne trouve rien
  - Alors le document reste utilisable, avec le libellé « Texte non reconnu »
- Scénario : PDF texte
  - Étant donné un PDF contenant déjà du texte
  - Quand il est importé
  - Alors le texte est extrait directement, sans OCR, lorsque la plateforme le permet (extraction de texte de `PdfRenderer` sur les versions récentes d'Android). Sinon, l'OCR est utilisé. (Could)
- Scénario : arabe et écriture de droite à gauche
  - Étant donné un document en arabe et la langue arabe installée
  - Quand l'OCR s'exécute puis que je cherche un mot arabe
  - Alors le document est trouvé (à valider avec le tokenizer FTS, TEC-10)

**Hors périmètre** : extraction structurée (montant, date, commerçant : Phase 2, CAP-02). Reconnaissance de l'écriture manuscrite. PaddleOCR via LiteRT (option future si la qualité de Tesseract est jugée insuffisante sur le jeu de référence).
**Questions ouvertes** : afficher ou corriger le texte OCR dans la fiche ? Liste des langues proposées en asset packs au MVP (proposition : AR, ES, DE, IT, PT) ? Variante des données (« fast » recommandée pour la taille ; « best » si la qualité est insuffisante sur le jeu de référence) ? Q24 décidée.
**Notes techniques** : les asset packs se testent en local avec `bundletool --local-testing`. Les fichiers embarqués doivent être stockés non compressés ou copiés en flux pour limiter le temps de première initialisation.
**Notes UX / accessibilité** : la progression du téléchargement et l'état « Analyse en cours » sont annoncés par TalkBack. Chaque langue est affichée dans sa propre langue (« العربية »), avec sa taille.
**Données sensibles** : oui, le texte OCR est stocké dans la base chiffrée (TEC-05).

### US-DOC-09 — Catégories de documents personnalisables
**En tant que** Martine
**je veux** créer mes propres catégories (« Maison Bretagne », « Mutuelle »)
**afin d'**organiser mes papiers à ma façon

**Priorité** : Should
**Estimation** : S

**Critères d'acceptation**
- Scénario : CRUD
  - Étant donné la gestion des catégories
  - Quand je crée, renomme ou supprime une catégorie
  - Alors les documents sont mis à jour. À la suppression, les éléments passent en « Autre », après confirmation.
- Scénario : nom en doublon
  - Étant donné la catégorie « Maison »
  - Quand j'en crée une autre « maison »
  - Alors un message signale le doublon
- Scénario : référentiel commun avec Memory (Q15)
  - Étant donné la catégorie « Mutuelle » créée depuis Documents
  - Quand je classe une note (MEM-08)
  - Alors « Mutuelle » est proposée ; un document a une seule catégorie et plusieurs tags

**Hors périmètre** : sous-catégories.
**Questions ouvertes** : aucune (Q15 décidée : référentiel commun avec Memory, US-MEM-08).
**Notes UX / accessibilité** : —

### US-DOC-10 — Recherche de documents par nom, métadonnées ou contenu
**En tant que** Camille
**je veux** chercher un document par titre, émetteur, type, tags ou contenu OCR
**afin de** le retrouver en quelques secondes

**Priorité** : Must
**Estimation** : S

**Critères d'acceptation**
- Scénario : par émetteur
  - Étant donné un document dont l'émetteur est « EDF »
  - Quand je cherche « edf »
  - Alors il est trouvé
- Scénario : filtre « Expire bientôt »
  - Étant donné des documents expirant dans moins de 60 jours
  - Quand j'active le filtre
  - Alors ils sont listés par date d'expiration

**Hors périmètre** : recherche sémantique.
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

### US-DOC-11 — Protection du coffre documents
**En tant que** Camille
**je veux** que mes documents soient chiffrés, inaccessibles aux autres apps, protégés par le verrouillage de l'app et masqués dans l'aperçu des apps récentes
**afin de** protéger mes informations sensibles, même si quelqu'un emprunte ou vole mon téléphone

**Priorité** : Must
**Estimation** : M (réestimée depuis S : intégration du chiffrement et du verrouillage dans tous les parcours Documents ; les briques sont livrées par TEC-07, TEC-16, SET-11 et SET-12)

**Critères d'acceptation**
- Scénario : stockage
  - Étant donné un document importé
  - Quand une autre app tente d'y accéder
  - Alors c'est impossible : stockage interne, FileProvider non exporté, URI temporaires uniquement
- Scénario : sauvegarde système
  - Étant donné la configuration par défaut
  - Quand Android réalise une sauvegarde cloud ou un transfert d'appareil
  - Alors les documents sont exclus (Q3 décidée). La sauvegarde passe par l'export chiffré (SET-08).
- Scénario : fichiers chiffrés au repos
  - Étant donné un document, sa miniature et son texte OCR
  - Quand on extrait le stockage de l'app
  - Alors aucun de ces éléments n'est lisible en clair (TEC-05, TEC-07)
- Scénario : verrouillage
  - Étant donné le verrouillage de l'app activé (SET-11 ou SET-12)
  - Quand j'ouvre un document depuis une notification de rappel ou un lien profond
  - Alors je dois d'abord me déverrouiller, puis le document s'ouvre directement
- Scénario : partage d'un document déchiffré
  - Étant donné « Partager » ou « Ouvrir avec »
  - Quand l'autre app a reçu le fichier
  - Alors seule une copie temporaire déchiffrée est exposée via le FileProvider, avec une permission de lecture limitée, et elle est purgée ensuite (TEC-07)
- Scénario : apps récentes
  - Étant donné la visionneuse d'un document ouverte
  - Quand j'ouvre le sélecteur d'apps récentes
  - Alors l'aperçu est masqué (FLAG_SECURE sur la visionneuse). Le masquage est actif par défaut sur la visionneuse et désactivable dans Settings.

**Hors périmètre** : déverrouillage par élément pour les types Identité et Santé (SEC-03, Phase 4). FLAG_SECURE global sur toute l'app (SEC-06).
**Questions ouvertes** : aucune (Q3 décidée).
**Notes UX / accessibilité** : FLAG_SECURE bloque aussi les captures d'écran : le dire à l'utilisateur.

### US-DOC-12 — Lier un document à d'autres éléments
**En tant que** Camille
**je veux** lier un document à un événement, un rappel ou une note
**afin d'**avoir le contrat sous la main lors du rendez-vous chez le notaire

**Priorité** : Must
**Estimation** : XS

**Critères d'acceptation**
- Scénario : liaison
  - Étant donné un document
  - Quand je le lie à un événement
  - Alors le document apparaît dans la fiche de l'événement, et inversement
- Scénario : création contextuelle
  - Étant donné la fiche d'un document
  - Quand je choisis « Créer un rappel » ou « Créer un événement »
  - Alors le nouvel élément est pré-lié

**Hors périmètre** : liaison à une Dépense ou un Achat (Phase 3).
**Questions ouvertes** : —
**Notes UX / accessibilité** : —

## Risques (scan et OCR sans GMS, chiffrement)
| Risque | Impact | Mitigation |
|---|---|---|
| **Taille de l'APK ou AAB** : bibliothèques natives OpenCV et Tesseract (plusieurs Mo par architecture), plus les données de langue FR et EN embarquées (quelques Mo en variante « fast », à mesurer) | Moyen (taux d'installation, appareils à faible stockage) | Distribution en AAB avec découpage par ABI. N'embarquer que les modules OpenCV utiles. Seules FR et EN dans les assets, en variante compacte ; autres langues en asset packs à la demande (Q24). Budget de taille à suivre en CI (taille de téléchargement et taille installée). |
| **Double occupation sur l'appareil** : les données FR et EN existent dans l'APK et dans leur copie en stockage interne | Faible | Variante compacte. Espace affiché dans Settings > Stockage (SET-07). Copie en flux, sans charger le fichier en mémoire. |
| **Dépendance à Google Play pour les langues supplémentaires** (Play Asset Delivery) | Faible à moyen (installation hors Play, Play Store obsolète, tests internes) | Distribution exclusivement sur Google Play (Q28). FR et EN toujours disponibles. Message clair en cas d'échec. Tests avec `bundletool --local-testing` et la piste de test interne. |
| **Performance** : Tesseract est plus lent que ML Kit, la détection de bords en direct consomme du CPU | Moyen (batterie, chauffe, attente avant que le document soit trouvable par recherche) | OCR en arrière-plan page par page, avec contraintes WorkManager. Prétraitement OpenCV et réduction de résolution. Détection en direct à fréquence réduite sur les appareils modestes. Le document est utilisable immédiatement, l'OCR suit. |
| **Précision inférieure à ML Kit** (photos inclinées, faible lumière, tickets de caisse thermiques, arabe) | Moyen (recherche par contenu moins fiable ; impact plus fort en Phase 2 pour l'extraction structurée) | Prétraitement OpenCV (redressement, binarisation adaptative). Jeu de référence de documents réels (FR, EN, AR) pour mesurer la qualité. Seuil de décision : si la qualité est insuffisante, évaluer PaddleOCR via LiteRT. La recherche continue de couvrir titre et métadonnées. |
| **Coût de développement du scanner** (pas de solution clé en main) | Moyen (DOC-07 passe de M à L) | Scan en Should : repli « photo simple » au MVP si la capacité manque. Ajustement manuel des coins pour compenser les détections imparfaites. |
| **Surcoût du chiffrement** (ouverture de la base, déchiffrement des fichiers et miniatures) | Faible à moyen | Mesures de performance sur l'appareil de référence (ENF-5). Miniatures en cache mémoire. |
| **Accessibilité du scanner maison** | Moyen (Martine, TalkBack) | Annonces vocales, déclenchement manuel, alternatives au glisser des coins (DOC-07). Tests TalkBack dédiés. |
