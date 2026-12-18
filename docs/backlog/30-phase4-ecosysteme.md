# Phase 4 — Écosystème et Premium

**Objectif** : multi-appareils, partage (Family), sécurité avancée, monétisation.
**Changement majeur** : le **backend** (Cloud Run en région UE, même projet GCP que Vertex AI, Q32) et la **connexion Google** (16 ans et plus, Q33), introduits en Phase 2 pour l'IA en ligne (AI-11, ACC-05, ACC-06), sont étendus à l'hébergement des données synchronisées, **chiffrées de bout en bout** (Q30). AZYVENIA devient hébergeur de données qu'il ne peut pas lire.
**Décisions du 2026-12-18 appliquées ici** : chiffrement de bout en bout (Q30) et récupération de sa clé par code de récupération (Q38), Firestore UE pour les données de compte (Q39), Family après Cloud Sync (Q9), aucune publicité et modèle freemium (Q14), arabe et RTL en Phase 4 (Q8), quota IA élargi en Premium (Q31), export lisible déjà livré au MVP (Q10).

## Epic ACC — Compte (déplacé depuis le MVP ; ACC-05 et ACC-06 anticipées en Phase 2, document 10)
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-ACC-01 | Étendre le compte au-delà de la connexion Google de la Phase 2 (ACC-05) : e-mail et passkeys via Credential Manager, rattachement de plusieurs méthodes au même compte. | Must | M (réduite depuis L : Sign in with Google livré en Phase 2) |
| US-ACC-02 | Passer du mode local au compte, sans perte de données (upload initial). | Must | L |
| US-ACC-03 | Étendre la suppression de compte (ACC-06, Phase 2) aux données synchronisées et aux fichiers hébergés, depuis l'app **et** via la page web (exigence Google Play). | Must | M |
| US-ACC-04 | Gérer les sessions et appareils connectés, avec déconnexion à distance. | Should | M |

## Epic SYN — Cloud Sync
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-SYN-01 | Synchroniser automatiquement mes données entre mes appareils (Offline First : la base locale est la source de vérité et une file de modifications est maintenue). | Must | XL |
| US-SYN-02 | Synchroniser les fichiers (documents, photos), avec option Wi-Fi seulement. | Must | L |
| US-SYN-03 | Gestion des conflits : last-write-wins par champ par défaut. Pour les conflits de texte, les deux versions sont conservées et l'utilisateur choisit. | Must | L |
| US-SYN-04 | Historique des modifications et restauration d'une version. | Should | L |
| US-SYN-05 | Sauvegarde cloud et restauration complète sur un nouvel appareil. | Must | M |
| US-SYN-06 | Indicateur d'état de synchronisation (à jour, en attente, erreur). | Must | S |

**Décision clé (Q30, décidée le 2026-12-18)** : **chiffrement de bout en bout**. Les données et fichiers sont chiffrés sur l'appareil avant tout envoi ; le serveur ne stocke que des données chiffrées et des métadonnées techniques minimales (identifiants opaques, horodatages, tailles) et ne détient jamais les clés. Ce choix reste **compatible avec l'IA en ligne de la Phase 2** (Q27) : Gemini ne reçoit que des extraits envoyés ponctuellement par l'app avec consentement, jamais la base synchronisée.

**Récupération de la clé de synchronisation (Q38, décidée le 2026-12-18)** : la clé de chiffrement de bout en bout est récupérable grâce à un **code de récupération de synchronisation de 24 caractères**, au **même format** que le code de récupération du PIN (D21 : 6 groupes de 4, alphabet sans caractères ambigus, `SecureRandom`, au moins 115 bits d'entropie, saisie tolérante) mais **distinct de celui-ci** : il est généré séparément à l'activation de la synchronisation, et n'en est pas dérivé. Justification : le code du PIN (SET-12) n'existe que si un PIN AZYVENIA est défini, il est régénéré après chaque utilisation et ne protège que l'accès à l'interface d'un appareil ; le lier à la clé de synchronisation couplérait deux secrets de portées différentes et ferait d'une seule fuite une compromission totale. Principe technique : une clé de données de synchronisation aléatoire est « enveloppée » par une clé dérivée du code (dérivation lente, de type Argon2id) ; seule cette enveloppe chiffrée est stockée côté serveur, jamais le code ni la clé en clair. **Sans ce code et sans appareil autorisé, les données synchronisées sont irrécupérables** (les données locales d'un appareil encore en main ne sont pas concernées).
Critères d'acceptation transverses à SYN :
- Étant donné un accès complet à la base et au stockage du serveur, quand on les inspecte, alors aucun contenu (texte de note, métadonnée de document, fichier, nom de fichier) n'est lisible.
- Étant donné un nouvel appareil, quand je me connecte, alors il ne peut déchiffrer les données qu'après une autorisation depuis un appareil déjà connecté ou la saisie du code de récupération de synchronisation (Q38).
- Étant donné l'activation de la synchronisation, quand la clé est créée, alors l'app affiche le code de récupération de synchronisation **une seule fois** (écran protégé par FLAG_SECURE), avec un **avertissement clair** : « Sans ce code et sans un autre appareil connecté, vos données synchronisées seront définitivement irrécupérables. AZYVENIA ne peut pas les récupérer pour vous. » ; puis demande de ressaisir un groupe tiré au hasard. La synchronisation ne démarre qu'après cette vérification et une case « J'ai compris » non pré-cochée (Q38).
- Étant donné l'écran d'activation, quand je compare les codes, alors l'app précise que ce code est différent du code de récupération du PIN (SET-12) et qu'aucun des deux ne remplace l'autre.
- Étant donné un appareil autorisé, quand je régénère le code de récupération de synchronisation (après déverrouillage de l'app), alors une nouvelle enveloppe est créée et l'ancien code devient invalide, sans rechiffrer les données.
- Étant donné des saisies erronées du code de récupération sur un nouvel appareil, quand elles se répètent, alors le backend limite les tentatives de récupération de l'enveloppe (délais croissants), et le code n'est jamais transmis au serveur (déchiffrement de l'enveloppe sur l'appareil).
- Étant donné la perte de tous les appareils et du code, quand je me connecte sur un nouvel appareil, alors l'app explique que les données synchronisées ne peuvent pas être déchiffrées, propose de restaurer une sauvegarde exportée (SET-09) ou de réinitialiser la synchronisation (suppression des données chiffrées sur le serveur, nouvelle clé, nouveau code), après double confirmation.
- La résolution des conflits (SYN-03) s'effectue sur l'appareil, après déchiffrement.
Backend : extension du backend AZYVENIA de la Phase 2 (Cloud Run UE, Q32) ; stockage des données chiffrées et des fichiers en région UE, dans le même projet GCP. Le backend reste sans état. Les données de compte (identifiant, consentements, confirmation d'âge, compteurs de quota) sont dans **Firestore UE** depuis la Phase 2 (Q39) ; l'enveloppe chiffrée de la clé de synchronisation (Q38) peut y être rattachée au compte. Support des données synchronisées (Décidé D31) : **Firestore UE** pour les enregistrements chiffrés de bout en bout et **Cloud Storage for Firebase UE** pour les fichiers chiffrés (Firestore limite chaque document à 1 Mo), dans le même projet. Les règles de sécurité Firestore et Storage limitent l'accès de chaque utilisateur à ses propres données.
Index de la recherche sémantique (SRC-02, Phase 2) : les vecteurs restent locaux ; leur synchronisation chiffrée ou leur recalcul sur chaque appareil est à décider au cadrage de SYN-01 (recommandation : recalcul, pour ne pas multiplier les données dérivées hébergées).

## Epic I18N — Internationalisation étendue
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-I18N-01 | Traductions AR (prioritaire, avec le RTL, Q8), ES, DE, puis d'autres (processus de traduction, outil de type Crowdin ou Lokalise). La langue de repli reste l'anglais. | Must | M par langue |
| US-I18N-02 | Support complet RTL (arabe) : mise en page miroir, icônes directionnelles, chiffres. | Must | L |
| US-I18N-03 | Devises : devise par défaut et devise par élément. Conversion : Could, nécessite une source de taux. | Should | M |
| US-I18N-04 | Formats de date et fuseaux horaires (déjà préparés dans le MVP), y compris un calendrier hégirien en affichage secondaire (Could). | Should | M |
| US-I18N-05 | OCR et IA multilingues : Tesseract supporte l'arabe (asset pack Play Asset Delivery disponible dès le MVP, DOC-08) ; reste à valider la qualité et la recherche en arabe, ainsi que la qualité de Gemini (cloud et Nano) en arabe. | Should | M |

## Epic SEC — Sécurité
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-SEC-01 | ~~Chiffrement de la base et des fichiers~~ **Avancé au MVP** (Q3 décidée) : TEC-05, TEC-07, TEC-16. Reste en Phase 4 : rotation des clés et **chiffrement de bout en bout des données synchronisées** (Q30 décidée) : clés de synchronisation générées et conservées sur les appareils (Android Keystore), partagées entre appareils sans jamais transiter en clair par le serveur, récupération par le code de récupération de synchronisation (Q38, décidée, voir SYN). | Must | M |
| US-SEC-02 | ~~Verrouillage biométrique et code PIN propre à l'app~~ **Avancé au MVP** (Q3 décidée) : SET-11, SET-12. | — | — |
| US-SEC-03 | Coffre renforcé : déverrouillage par élément pour les documents Identité et Santé. | Should | M |
| US-SEC-04 | **Réduite (M → S)** : l'export lisible (JSON, CSV, fichiers, avec avertissement) est livré au MVP (SET-08, Q10). Reste en Phase 4 : inclure les données du compte (identifiant, consentements, confirmation d'âge, historique d'abonnement) et l'état de synchronisation dans l'export, pour la portabilité RGPD. | Must | S |
| US-SEC-05 | Tableau de bord des autorisations accordées à l'IA, avec journal des accès de l'IA. | Must | M |
| US-SEC-06 | Bloquer les captures d'écran (FLAG_SECURE global, en option). | Should | XS |

## Epic PRM — Premium
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-PRM-01 | Abonnement via Google Play Billing (mensuel ou annuel, essai gratuit). | Must | L |
| US-PRM-02 | Gating des fonctions : quota d'IA en ligne élargi (Gemini Flash sur Vertex AI ; environ 20 requêtes par jour en gratuit, valeur Premium à fixer dans cette story selon le coût mesuré, Q31, AI-11, AI-13), recherche intelligente illimitée, stockage cloud étendu, sync multi-appareils, analyse documentaire avancée, Family, rapports avancés, personnalisation. **Jamais gatés** : verrouillage de l'app (SET-11, SET-12, Q25), chiffrement local, export et suppression des données. | Must | M |
| US-PRM-03 | Écran de présentation de l'offre (paywall) clair, sans dark patterns. | Must | M |
| US-PRM-04 | Restauration des achats sur un nouvel appareil. | Must | S |
| US-PRM-05 | « Suppression des publicités ». **Abandonnée (Q14 décidée)** : **aucune publicité**, ni SDK publicitaire, dans aucune version ; modèle **freemium**. | Won't (décidé) | – |

## Epic FAM — Family (déplacée depuis la Phase 3, Q9 décidée)
Family est réalisée **après Cloud Sync** (SYN), une fois le compte et la synchronisation disponibles.
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-FAM-01 | Créer un espace familial et inviter des membres. | Must | L |
| US-FAM-02 | Calendrier partagé. | Must | L |
| US-FAM-03 | Listes de courses partagées, en temps réel. | Should | L |
| US-FAM-04 | Documents familiaux partagés, avec un choix explicite par document. | Should | L |
| US-FAM-05 | Rappels et tâches partagés ou assignés. | Should | M |
| US-FAM-06 | Rôles et gestion de l'espace (administrateur, membre), départ et exclusion d'un membre. | Should | M |

Contraintes : le partage respecte le chiffrement de bout en bout (Q30) : les éléments partagés sont chiffrés avec une clé d'espace familial, jamais lisible par le serveur. Chaque membre connecté doit avoir 16 ans ou plus (Q33) ; les comptes enfants sont hors périmètre tant que le consentement parental n'est pas spécifié.

## Dépendances
- SYN dépend de TEC-05 (UUID, horodatages, suppression logique), déjà préparé.
- PRM dépend de ACC (lien entre l'abonnement et le compte, connexion Google dès la Phase 2) et de la stratégie IA : coût Gemini par utilisateur et quotas (AI-11, AI-13, Q31).
- FAM dépend de SYN et ACC, et du chiffrement de bout en bout (SEC-01) pour les clés d'espace familial.

## Risques
| Risque | Mitigation |
|---|---|
| Perte ou corruption de données lors de la synchronisation | Tests de conflits automatisés, tombstones, sauvegardes serveur, déploiement progressif. |
| RGPD et hébergement de données sensibles (santé, identité) | Analyse d'impact (AIPD/DPIA), hébergement UE (HDS si santé en France ?), chiffrement, DPO ou conseil juridique. |
| Coûts d'infrastructure (stockage des documents, consommation Gemini) | Quota gratuit d'environ 20 requêtes par jour, alerte de budget et coupure (Q31), Premium, compression, suivi du coût par utilisateur actif. |
| Monétisation versus confiance | Aucune publicité (Q14), freemium, transparence et données exportables à tout moment. |
| Perte de la clé de chiffrement de bout en bout (tous les appareils et le code perdus : données synchronisées irrécupérables) | Décidé (Q38) : code de récupération de synchronisation de 24 caractères, distinct du code du PIN, vérifié à l'activation ; autorisation par un appareil déjà connecté ; avertissement explicite à l'activation ; rappel périodique discret de vérifier le code ; export de sauvegarde local (SET-08) comme filet. |
| Attaque hors ligne de l'enveloppe de clé stockée sur le serveur | Code d'au moins 115 bits d'entropie et dérivation lente : force brute irréaliste ; accès à l'enveloppe réservé au compte authentifié et limité en tentatives. |
| Confusion entre les deux codes de récupération (PIN et synchronisation) | Libellés distincts, écran qui explique la différence, préfixe visuel différent à l'affichage (non inclus dans le code). |
| Sécurité du compte (prise de contrôle) | Passkeys, 2FA, alertes de connexion. |
