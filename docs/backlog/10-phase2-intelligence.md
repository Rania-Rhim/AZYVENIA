# Phase 2 — Intelligence et automatisation

**Objectif** : rendre AZYVENIA proactif (capture qui comprend le contenu, recherche qui comprend la question, assistant qui répond en citant ses sources).
**Prérequis** : MVP livré, données liées (TEC-06), index FTS (TEC-10), OCR sur l'appareil (DOC-08, Tesseract), base et fichiers chiffrés (TEC-05, TEC-07).
**Nouveaux modules prévus** (règles de la section 10.3 du document 00) : `:feature:assistant`, `:core:ai` (orchestration local / cloud, règles, Gemini Nano en bonus via ML Kit GenAI, client du backend AZYVENIA), `:core:auth` (connexion Google optionnelle, ACC-05). Les dépendances Google (Credential Manager, Play Integrity, Play Age Signals, ML Kit GenAI) ne sont autorisées que dans ces modules, via la liste d'autorisation de TEC-15 (Q28, Q29).

## Décision structurante (Q27, validée le 2026-12-18) : local par défaut, Gemini cloud avec consentement
Cette décision **remplace** la décision D2 précédente (« aucun envoi à un service tiers, backend auto-hébergé avec modèles open source »). L'IA cloud repose désormais sur **Gemini (Google)**. AZYVENIA n'héberge plus de modèle.

**Décisions complémentaires du 2026-12-18**
- **Offre de production (Q31)** : **Vertex AI en région UE**, modèle **Gemini Flash**, avec **DPA** signé avec Google. Quota gratuit d'**environ 20 requêtes par jour** et par utilisateur ; **quota élargi en Premium** (PRM-02). **Alerte de budget** sur Google Cloud et **coupure** des appels au-delà du quota global. L'offre gratuite de l'API Gemini sert **uniquement au développement, avec des données fictives**.
- **Hébergement du backend (Q32)** : **Cloud Run en région UE** (europe-west1 ou europe-west9), **dans le même projet GCP que Vertex AI** ; serveur **sans état** ; secrets dans **Secret Manager** ; **exploitation assurée par l'utilisateur** (porteur du projet), avec des **alertes de base**.
- **Stockage persistant du backend (Q39)** : **Firestore** (mode natif) **en région UE**, **dans le même projet GCP**, pour l'identifiant de compte, les consentements, la confirmation d'âge et les compteurs de quota. **Aucun contenu utilisateur** (notes, documents, requêtes, réponses, embeddings) n'y est stocké. Le serveur Cloud Run reste sans état.
- **IA sur l'appareil (Q29)** : **pas de modèle de langage embarqué** au démarrage de la Phase 2 (règles + FTS + Gemini cloud). **Essai de Gemini Nano** (ML Kit GenAI / AICore) **en bonus** sur les appareils compatibles, **sans téléchargement de modèle par l'app** (AI-09, AI-10).
- **Âge minimal (Q33)** : **16 ans** pour l'IA en ligne et la connexion Google ; **aucune limite** pour les fonctions locales.
- **Vérification de l'âge (Q36)** : **âge déclaré** par l'utilisateur (confirmation « J'ai 16 ans ou plus », sans date de naissance), **complété par le signal d'âge de Google Play (Play Age Signals API) quand il est disponible** (pays, compte). Un signal indiquant moins de 16 ans l'emporte sur la déclaration (ACC-05).
- **Recherche sémantique (Q40)** : embeddings calculés **côté serveur par Vertex AI** (région UE, via le backend AZYVENIA), **uniquement pour les utilisateurs qui l'activent** (opt-in, consentement AI-12, connexion ACC-05). Les vecteurs sont renvoyés à l'app et stockés **uniquement dans la base locale chiffrée** ; la comparaison se fait sur l'appareil. Sans activation : recherche par mots-clés (FTS) locale (SRC-02).

| Niveau | Où | Technologie (orientation) | Usage | Conditions |
|---|---|---|---|---|
| **1. Règles et recherche locale (socle, toujours disponible)** | Téléphone | FTS (TEC-10), expressions régulières, règles métier, OCR Tesseract (DOC-08). | Extraction simple (dates, montants, émetteurs connus), échéances, briefing par règles, recherche par mots. | Aucune. Hors ligne. Aucune donnée ne quitte l'appareil. |
| **2. Gemini Nano sur l'appareil (bonus, Q29)** | Téléphone compatible | **Gemini Nano** fourni par le système (AICore), appelé via **ML Kit GenAI** (AI-09, AI-10). **Aucun modèle de langage embarqué ni téléchargé par l'app**, ni modèle d'embeddings : SRC-02 utilise les embeddings de Vertex AI (niveau 3, Q40). | Résumé court, reformulation, catégorisation, aide à l'extraction. | Hors ligne. Uniquement si l'appareil le prend en charge et que le modèle est déjà disponible. **Pas un prérequis** de la Phase 2 : aucune fonction ne dépend uniquement de ce niveau. |
| **3. Gemini cloud (optionnel)** | Google (Vertex AI, région UE), via le backend AZYVENIA (Cloud Run UE) | **Gemini Flash sur Vertex AI** appelé **uniquement par le backend AZYVENIA** (proxy), jamais directement par l'app avec une clé embarquée. | Assistant conversationnel (AI-02), résumés longs (AI-04), extraction difficile (CAP-02), questions sur les échéances et montants, **calcul des embeddings de la recherche sémantique** (SRC-02, modèle d'embeddings de Vertex AI, Q40). | **Connexion Google** (ACC-05, 16 ans et plus), **opt-in explicite par fonction** (AI-12), données sensibles exclues par défaut, envoi minimal, journal des envois, **Vertex AI payant avec DPA**, quotas (environ 20 requêtes par jour en gratuit). |

### Option d'intégration cloud : comparaison et recommandation
| Critère | **Option A — Backend AZYVENIA (proxy)** | Option B — Firebase AI Logic + App Check |
|---|---|---|
| Clé API | Gardée côté serveur, jamais dans l'APK. | Pas de clé dans l'app ; accès protégé par App Check (Play Integrity). |
| Quotas et rate limiting | Par **utilisateur** (compte Google vérifié), par fonction, par offre (gratuit / Premium). Totalement maîtrisés. | Limites par utilisateur ou par instance configurables dans Firebase, moins fines ; pas de lien natif avec l'abonnement Premium. |
| Minimisation et contrôle des données | Double contrôle côté serveur (refus des types sensibles, taille maximale, suppression d'identifiants), politique « aucun contenu journalisé » appliquée par AZYVENIA. | Le contenu part directement de l'app vers Google : tout le contrôle repose sur le client. |
| Changement de modèle ou de fournisseur | Sans mise à jour de l'app (configuration serveur). Réduit la dépendance à Google. | Modèle et prompts côté client (sauf modèles de prompt serveur), mise à jour d'app souvent nécessaire ; couplage fort à Firebase. |
| Lien Premium (Phase 4) et synchronisation | Même backend que le compte, la synchronisation et la vérification des droits Premium. | Nécessite Firebase Auth et d'autres services Firebase pour aller plus loin. |
| Coût de mise en œuvre | Plus élevé : un service serveur à développer, héberger (UE), sécuriser et exploiter. | Plus faible : pas de serveur à opérer. |
| Région et offre | **Vertex AI en région UE**, Gemini Flash (Q31). | Choix entre API Gemini Developer et Vertex AI Gemini, configurable dans Firebase. |

**Décision : option A (backend AZYVENIA sur Cloud Run UE, proxy vers Gemini Flash sur Vertex AI en région UE)**, validée par Q27, Q31 et Q32.
Justification : les exigences non négociables de ce document (quotas par utilisateur liés à Premium, double filtrage des données sensibles, aucune journalisation de contenu, possibilité de changer de modèle sans mise à jour) ne sont pleinement tenables qu'avec un point de passage maîtrisé. Ce backend servira aussi au compte, à la synchronisation et à Premium (Phase 4) : l'investissement n'est pas perdu.
L'option B reste acceptable pour une **preuve de concept interne**, avec des données fictives, afin de valider la valeur de l'assistant avant de construire le backend.

### Principes non négociables
1. **Local par défaut** : une fonction n'utilise le cloud que si le traitement local ne suffit pas **et** que l'utilisateur y a consenti pour cette fonction.
2. **Consentement explicite, granulaire et révocable** : par source (notes, documents ; finances en Phase 3) et par fonction. Désactivé par défaut. Le consentement nomme Google (Gemini) comme sous-traitant.
3. **Données sensibles exclues par défaut** (types Identité, Santé, Bulletin de salaire ; finances en Phase 3), même avec le cloud activé. Le backend refuse aussi ces contenus (double contrôle).
4. **Transparence** : aperçu de ce qui est envoyé avant envoi, et journal des envois consultable et effaçable.
5. **Minimisation** : seuls les extraits nécessaires sont envoyés, jamais la base entière ni des fichiers complets sans action explicite. AZYVENIA ne stocke ni ne journalise le contenu des requêtes et des réponses. **Exception encadrée (Q40)** : si l'utilisateur active la recherche sémantique (SRC-02), le texte des éléments autorisés (hors types sensibles) est envoyé progressivement, par fragments, pour le calcul des embeddings ; ce consentement est distinct et l'écran l'explique explicitement (AI-12). Les embeddings ne sont conservés ni par AZYVENIA ni dans Firestore.
6. **Pas d'offre gratuite Gemini en production** : l'offre gratuite de l'API Gemini n'est utilisée que pour le développement et les tests, avec des données fictives ; la production utilise Vertex AI payant en région UE (Q31).
7. Réponses **sourcées** : liens vers les éléments utilisés.
8. **Aucune écriture sans validation** de l'utilisateur.
9. **Mode invité complet** : sans connexion, toutes les fonctions locales (niveaux 1 et 2) restent disponibles.
10. Fonctionnement dégradé hors ligne (recherche FTS, règles).

Conséquence sur les textes du MVP : le message d'onboarding « Vos données restent sur cet appareil » (SET-02) et l'écran Confidentialité (SET-10) restent vrais tant que l'IA cloud n'est pas activée. Ils doivent être complétés en Phase 2 (« sauf si vous activez l'assistant en ligne »), en même temps que la politique de confidentialité et la section Data Safety de Google Play.

## Epic AI — AI Assistant
| ID | Story (légère) | Priorité | Est. |
|---|---|---|---|
| US-AI-01 | En tant qu'utilisateur, je veux un écran de chat (onglet Assistant) afin de poser des questions en langage naturel. | Must | M |
| US-AI-02 | Je veux que l'assistant réponde à partir de mes données autorisées (RAG : recherche locale, puis génération par **Gemini via le backend AZYVENIA** si j'y ai consenti ; sur un appareil compatible, **Gemini Nano** peut traiter les demandes simples sans envoi, Q29) en **citant les sources** (éléments cliquables) afin de pouvoir vérifier. Exemple : « Quand expire la garantie de mon téléviseur ? » | Must | L |
| US-AI-03 | Je veux configurer les sources accessibles à l'IA (notes, documents, types sensibles exclus par défaut : Identité, Santé, Salaire) afin de contrôler ma vie privée. | Must | M |
| US-AI-04 | Je veux un résumé d'un document long ou d'un ensemble de notes. | Should | M |
| US-AI-05 | Je veux que l'assistant identifie mes échéances (« Quels documents dois-je renouveler ? ») et me suggère des rappels, que je valide. Réalisable par règles locales en première version. | Should | M |
| US-AI-06 | Je veux poser des questions sur mes montants (« Combien ai-je payé mon téléphone ? »). Au MVP, cela s'appuie sur les montants des documents, puis sur Finance en Phase 3. | Should | M |
| US-AI-07 | Je veux que l'assistant dise clairement « Je n'ai pas trouvé » plutôt qu'inventer. | Must | S |
| US-AI-08 | Je veux un historique des conversations que je peux effacer. Il est stocké dans la base chiffrée, jamais côté serveur. | Should | S |
| US-AI-09 | **Réécrite (Should → Could, Q29).** Sur un téléphone compatible, je veux bénéficier de fonctions IA sur l'appareil grâce à **Gemini Nano** (fourni par le système, via ML Kit GenAI / AICore), **sans que l'app télécharge de modèle**, afin d'obtenir des résumés courts et des suggestions hors ligne, sans rien envoyer. Bonus, non requis par les autres stories. | Could | S |
| US-AI-10 | **Réécrite (Should → Could, Q29).** Je veux que l'app détecte si Gemini Nano est disponible sur mon téléphone et choisisse le bon mode (Nano, règles et recherche locale, ou assistant en ligne) afin de ne jamais subir d'erreur ou de lenteur sur un appareil non compatible. | Could | S |
| US-AI-11 | **Réécrite (Q27).** En tant qu'équipe, nous voulons un backend AZYVENIA servant de proxy vers l'API Gemini (clé secrète côté serveur, quotas, rate limiting, filtrage, aucune journalisation de contenu) afin d'offrir l'IA cloud de façon sûre et maîtrisée. | Must | L (à découper avant le sprint) |
| US-AI-12 | Je veux donner un consentement explicite avant tout envoi à l'IA en ligne (Gemini, via AZYVENIA), voir ce qui est envoyé et consulter le journal des envois afin de garder le contrôle. | Must | M |
| US-AI-13 | **Nouvelle.** Je veux voir mon quota d'utilisation de l'IA en ligne et être prévenu avant de l'atteindre afin de ne pas être bloqué sans explication. | Should | S |

**Stories de compte anticipées en Phase 2 (Q26)** : voir la section « Epic ACC (anticipé) » plus bas (ACC-05, ACC-06).

### Critères d'acceptation détaillés

**US-AI-09 — Gemini Nano sur l'appareil (bonus, Q29)**
- Scénario : aucun modèle embarqué ni téléchargé par l'app
  - Étant donné l'AAB de release et l'usage de l'app
  - Quand on inspecte le paquet et le trafic réseau
  - Alors l'app ne contient aucun modèle de langage et n'en télécharge aucun (ni asset pack ni source AZYVENIA). Gemini Nano est uniquement celui fourni par le système (AICore).
- Scénario : utilisation sur un appareil compatible
  - Étant donné un appareil sur lequel ML Kit GenAI indique que Gemini Nano est disponible et prêt (AI-10)
  - Quand je demande le résumé court d'une note ou d'un document autorisé (AI-03)
  - Alors le traitement s'effectue sur l'appareil, sans connexion Google ni consentement cloud, et l'interface indique « Traité sur votre téléphone »
- Scénario : modèle non encore disponible
  - Étant donné un appareil compatible dont le système n'a pas encore rendu Gemini Nano disponible
  - Quand j'utilise une fonction qui pourrait en bénéficier
  - Alors l'app ne déclenche aucun téléchargement et utilise le mode suivant (règles et recherche locale, ou assistant en ligne si j'y ai consenti), sans message d'erreur
- Scénario : échec ou limite
  - Étant donné une inférence Gemini Nano qui échoue, dépasse sa limite d'entrée ou est refusée par le système (quota, batterie, app en arrière-plan)
  - Quand je fais ma demande
  - Alors l'app bascule proprement sur le mode suivant, sans crash, et ma demande n'est pas perdue
- Scénario : services Google indisponibles
  - Étant donné Google Play Services ou AICore absents ou obsolètes
  - Quand j'utilise l'assistant
  - Alors le niveau Gemini Nano est simplement ignoré (TEC-15 : ML Kit GenAI uniquement dans `:core:ai`)
- Hors périmètre : modèle de langage embarqué (LiteRT-LM ou autre), téléchargement de modèle par l'app, modèle d'embeddings sur l'appareil (SRC-02 utilise Vertex AI, Q40).
- Notes UX / accessibilité : la mention du mode (« Sur votre téléphone », « En ligne ») est textuelle et annoncée par TalkBack.

**US-AI-10 — Détection de Gemini Nano et choix du mode (Q29)**
- Scénario : appareil compatible
  - Étant donné un appareil où ML Kit GenAI signale Gemini Nano disponible
  - Quand j'active l'IA
  - Alors le mode « Sur l'appareil » est proposé en premier pour les fonctions qu'il couvre
- Scénario : appareil non compatible
  - Étant donné un appareil sans Gemini Nano
  - Quand j'active l'IA
  - Alors l'option « Sur l'appareil » n'est pas affichée. L'app propose « Règles et recherche locale » (toujours disponible) ou « Assistant en ligne » (16 ans et plus, connexion Google et consentement requis), en expliquant la différence.
- Scénario : détection sans impact
  - Étant donné le démarrage de l'app
  - Quand la disponibilité de Gemini Nano est vérifiée
  - Alors la vérification est asynchrone, mise en cache, et ne retarde pas le démarrage (ENF-5)
- Scénario : choix manuel
  - Étant donné Paramètres > IA
  - Quand je consulte le mode
  - Alors je vois le mode actif et je peux en changer, y compris « Ne jamais utiliser l'IA en ligne »

**US-AI-11 — Backend AZYVENIA proxy vers Gemini (enabler)**
- Scénario : clé API secrète
  - Étant donné l'APK ou l'AAB de release
  - Quand on le décompile ou qu'on inspecte le trafic
  - Alors aucune clé d'API Gemini ni identifiant de compte de service n'est présent. Seul le backend détient les secrets (gestionnaire de secrets, rotation possible).
- Scénario : appel authentifié
  - Étant donné une requête de l'app
  - Quand elle arrive au backend
  - Alors elle n'est acceptée que si elle porte un jeton d'identité Google valide (ACC-05) **et** un verdict Play Integrity valide. Sinon, elle est refusée (401 ou 403) sans appel à Gemini.
- Scénario : quotas et rate limiting (Q31)
  - Étant donné un utilisateur gratuit, avec un quota d'environ 20 requêtes par jour (valeur paramétrable côté serveur, sans mise à jour de l'app)
  - Quand il dépasse son quota ou envoie des requêtes en rafale
  - Alors le backend répond « quota atteint » ou « trop de requêtes » avec la date de réinitialisation, sans appeler Gemini
- Scénario : quota Premium (Q31)
  - Étant donné un utilisateur Premium (Phase 4, PRM-02)
  - Quand il utilise l'assistant en ligne
  - Alors le quota élargi s'applique (valeur fixée avec PRM-02). Avant la Phase 4, seul le quota gratuit existe.
- Scénario : alerte de budget et coupure (Q31)
  - Étant donné un budget mensuel défini sur Google Cloud et un quota global d'appels
  - Quand la consommation atteint les seuils d'alerte (par exemple 50 %, 90 % et 100 % du budget)
  - Alors une alerte est envoyée à l'exploitant ; au-delà du quota global, le backend **coupe** les appels à Gemini et répond « service temporairement indisponible ». L'app bascule alors en mode local (scénario « indisponibilité »). La coupure ne dépend pas d'une action manuelle.
- Scénario : filtrage côté serveur
  - Étant donné une requête contenant un extrait marqué d'un type sensible exclu, ou dépassant la taille maximale
  - Quand le backend la reçoit
  - Alors elle est rejetée (double contrôle de AI-12)
- Scénario : aucune conservation de contenu
  - Étant donné une requête traitée
  - Quand la réponse est renvoyée
  - Alors AZYVENIA ne stocke ni ne journalise le contenu des requêtes et des réponses. Seules des métriques techniques sont conservées (durée, taille, code d'erreur, consommation de jetons par utilisateur pour les quotas et les coûts), sans lien avec le contenu.
- Scénario : offre, modèle et région (Q31)
  - Étant donné l'environnement de production
  - Quand on audite la configuration
  - Alors le backend appelle **Gemini Flash sur Vertex AI**, avec un point de terminaison en **région UE**, dans le cadre d'un accord de traitement des données (DPA) avec Google. L'offre gratuite de l'API Gemini n'est configurée que dans l'environnement de développement, alimenté **uniquement par des données fictives** ; aucun compte de test réel n'y est rattaché.
- Scénario : hébergement et secrets (Q32)
  - Étant donné le déploiement de production
  - Quand on audite l'infrastructure
  - Alors le backend tourne sur **Cloud Run en région UE** (europe-west1 ou europe-west9), **dans le même projet GCP que Vertex AI** ; les instances sont **sans état** (aucune donnée sur le disque de l'instance ; stockage persistant dans Firestore, Q39) ; les secrets (identifiants, clés de vérification) sont dans **Secret Manager**, jamais dans l'image ni dans les variables en clair ; le compte de service a les droits minimaux.
- Scénario : exploitation et alertes de base (Q32)
  - Étant donné le backend en production, exploité par l'utilisateur (porteur du projet)
  - Quand le taux d'erreur, la latence ou le budget dépasse un seuil
  - Alors une alerte (Cloud Monitoring, e-mail) prévient l'exploitant. Un document d'exploitation court décrit les gestes de base : couper l'IA en ligne, faire tourner un secret, revenir à la version précédente. Les journaux techniques ne contiennent aucun contenu utilisateur.
- Scénario : stockage persistant dans Firestore (Q39)
  - Étant donné le backend en production
  - Quand on audite les données persistantes
  - Alors elles se trouvent dans **Firestore en mode natif, en région UE, dans le même projet GCP** que Cloud Run et Vertex AI, et se limitent à : identifiant de compte (sub Google, adresse e-mail facultative pour le support), consentements (fonction, version des conditions, date), confirmation d'âge (date, source : déclaration et, le cas échéant, signal Google Play), compteurs de quota (assistant et indexation SRC-02). Aucun contenu utilisateur, aucune requête ni réponse, aucun embedding. Les compteurs de quota sont mis à jour de façon transactionnelle (pas de dépassement en cas de requêtes simultanées). L'accès est réservé au compte de service du backend (aucun accès direct depuis l'app, règles de sécurité Firestore fermant l'accès client).
- Scénario : embeddings pour la recherche sémantique (Q40)
  - Étant donné un utilisateur connecté ayant activé la recherche sémantique (SRC-02, AI-12)
  - Quand l'app envoie des fragments de texte ou une requête de recherche au point d'entrée « embeddings » du backend
  - Alors le backend applique les mêmes contrôles que pour l'assistant (jeton, Play Integrity, filtrage des types sensibles, taille maximale), appelle le modèle d'embeddings de **Vertex AI en région UE**, renvoie les vecteurs avec l'identifiant de version du modèle, et ne conserve ni le texte ni les vecteurs. Un quota d'indexation distinct du quota de l'assistant s'applique (valeurs paramétrables côté serveur).
- Scénario : abstraction du fournisseur
  - Étant donné un changement de modèle Gemini (dépréciation, nouvelle version) ou de fournisseur
  - Quand l'équipe le déploie
  - Alors il ne nécessite pas de mise à jour de l'app (contrat d'API AZYVENIA stable entre l'app et le backend)
- Scénario : indisponibilité et latence
  - Étant donné Gemini ou le backend indisponible, lent (au-delà d'un délai à fixer, par exemple 20 s) ou hors quota
  - Quand je pose une question
  - Alors l'app bascule sur le mode local (Gemini Nano si l'appareil est compatible, sinon recherche FTS et règles), avec un message clair, sans perte de la question. Les réponses longues sont affichées en flux (streaming) pour limiter la latence perçue.
- Scénario : transport sécurisé
  - Étant donné un envoi
  - Quand il transite
  - Alors il est chiffré (TLS récent)
- Hors périmètre : synchronisation (Phase 4), facturation Premium (PRM), astreinte 24 h/24 (l'exploitation repose sur des alertes de base, Q32).
- Questions ouvertes : aucune de niveau produit (Q39 décidée : Firestore UE ; Q40 décidée : embeddings Vertex AI).
- Données sensibles : oui. AZYVENIA devient responsable de traitement et Google sous-traitant pour des données potentiellement sensibles : **AIPD (DPIA) obligatoire avant ouverture**, analyse des transferts hors UE (traitement Vertex AI en région UE).

**US-AI-12 — Consentement et transparence des envois**
- Scénario : désactivé par défaut
  - Étant donné une installation neuve, connectée ou non
  - Quand j'utilise l'IA
  - Alors aucun envoi vers le cloud n'est possible tant que je ne l'ai pas activé explicitement, par fonction (assistant, résumé, extraction)
- Scénario : connexion requise
  - Étant donné que je ne suis pas connecté
  - Quand j'active l'assistant en ligne
  - Alors l'app me propose d'abord la connexion Google (ACC-05, avec la condition d'âge de 16 ans, Q33), puis l'écran de consentement. Refuser l'un ou l'autre me laisse en mode local, sans blocage.
- Scénario : écran de consentement
  - Étant donné que j'active l'IA en ligne
  - Quand l'écran de consentement s'affiche
  - Alors il explique en langage clair : ce qui est envoyé (extraits), à qui (AZYVENIA, puis **Google, via son service Gemini sur Vertex AI**), où (région UE, transferts éventuels hors UE selon les conditions de Google), combien de temps (aucune conservation par AZYVENIA ; conservation limitée chez Google selon ses conditions), que les données ne servent pas à entraîner les modèles (offre payante, DPA), le quota quotidien, et rappelle les types sensibles exclus. Un lien mène à la politique de confidentialité. Le refus n'empêche pas d'utiliser l'app.
- Scénario : aperçu avant envoi
  - Étant donné une question qui nécessite le cloud
  - Quand l'envoi est préparé
  - Alors je peux voir les extraits qui seront envoyés (option « Toujours me demander », activée par défaut) et annuler
- Scénario : données sensibles
  - Étant donné un document de type Identité, Santé ou Bulletin de salaire
  - Quand une requête cloud est construite
  - Alors aucun extrait de ce document n'est envoyé, sauf si j'ai levé explicitement l'exclusion pour ce type (avec un avertissement)
- Scénario : révocation et journal
  - Étant donné le consentement accordé
  - Quand je le retire, me déconnecte, ou ouvre « Journal des envois »
  - Alors plus aucun envoi n'a lieu immédiatement ; le journal (stocké localement et chiffré) liste la date, la fonction et les éléments concernés, et peut être effacé
- Scénario : consentement spécifique à la recherche sémantique (Q40)
  - Étant donné que j'active la recherche sémantique (SRC-02)
  - Quand l'écran de consentement s'affiche
  - Alors il précise, en plus des mentions générales, que **le texte de tous mes éléments autorisés** (notes, documents, texte OCR ; hors types sensibles exclus) sera envoyé progressivement à Google (Vertex AI, région UE) via AZYVENIA pour être indexé, puis chacune de mes recherches ; que les résultats (embeddings) sont conservés uniquement sur mon téléphone, chiffrés ; et que je peux désactiver la fonction à tout moment. Ce consentement est distinct de celui de l'assistant : accepter l'un n'active pas l'autre.
- Scénario : mise à jour des conditions
  - Étant donné un changement significatif (fournisseur, région, conditions de Google)
  - Quand j'ouvre l'assistant en ligne
  - Alors un nouveau consentement m'est demandé avant tout envoi
- Notes UX / accessibilité : écrans sans dark pattern (boutons de poids égal), compatibles TalkBack et police à 200 %.

**US-AI-13 — Quotas visibles**
- Scénario : affichage
  - Étant donné l'assistant en ligne activé
  - Quand j'ouvre Paramètres > IA ou l'en-tête de l'assistant
  - Alors je vois le quota restant (par exemple « 12 questions restantes aujourd'hui ») et sa date de réinitialisation
- Scénario : seuil
  - Étant donné 80 % du quota consommé
  - Quand je pose une question
  - Alors un avertissement discret s'affiche
- Scénario : quota atteint
  - Étant donné le quota épuisé
  - Quand je pose une question
  - Alors l'app répond avec les moyens locaux (recherche, règles) et explique quand le quota sera rétabli. En Phase 4, l'offre Premium est mentionnée sans dark pattern.
- Notes UX / accessibilité : le quota n'est pas exprimé uniquement par une jauge de couleur.

Critères transverses : hors ligne, l'assistant fonctionne en local (règles, FTS, Gemini Nano si l'appareil est compatible) et indique que le mode en ligne est indisponible. Il gère les quotas et les erreurs réseau du backend.
Les exemples « Résume mes dépenses du mois dernier » et « Combien ai-je payé… » dépendent de Finance (Phase 3), sinon la qualité est partielle. Il faut le communiquer.

## Epic ACC (anticipé) — Connexion Google optionnelle (Q26)
Ces stories avancent une partie de l'epic ACC (Phase 4, document 30). Le compte reste **facultatif** : l'app est entièrement utilisable en mode invité. La connexion sert à accéder à l'IA en ligne, puis à la synchronisation et à Premium en Phase 4.

| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-ACC-05 | Se connecter avec Google (Credential Manager, Sign in with Google), de façon optionnelle, pour accéder à l'IA en ligne. | Must | M |
| US-ACC-06 | Supprimer mon compte AZYVENIA (données côté serveur) depuis l'app et via une page web (exigence Google Play dès qu'un compte peut être créé). | Must | S |

### US-ACC-05 — Connexion Google optionnelle
**En tant que** Youssef
**je veux** me connecter avec mon compte Google en un geste, uniquement si je veux utiliser l'assistant en ligne
**afin d'**accéder à l'IA cloud sans créer de mot de passe, tout en pouvant continuer à utiliser l'app sans compte

**Priorité** : Must
**Estimation** : M

**Critères d'acceptation**
- Scénario : mode invité par défaut
  - Étant donné une installation neuve
  - Quand j'utilise l'app sans me connecter
  - Alors toutes les fonctions du MVP et les fonctions IA locales sont disponibles, sans aucune condition d'âge (Q33) ; aucun écran n'impose la connexion
- Scénario : âge minimal de 16 ans (Q33)
  - Étant donné que je lance la connexion Google pour la première fois
  - Quand l'app me demande de confirmer que j'ai 16 ans ou plus (âge déclaré, Q36)
  - Alors, si je confirme, la connexion se poursuit et la confirmation est enregistrée côté serveur (Firestore, Q39) avec sa date et sa source ; si je ne confirme pas, aucune connexion n'est établie, l'IA en ligne reste indisponible, et un message neutre explique que toutes les fonctions locales restent utilisables. Le backend refuse toute requête IA d'un compte sans confirmation d'âge. Aucune date de naissance n'est demandée ni conservée (minimisation).
- Scénario : signal d'âge de Google Play disponible (Q36)
  - Étant donné que l'API Play Age Signals renvoie un signal pour mon compte (pays et compte couverts)
  - Quand je lance la connexion
  - Alors, si le signal indique 16 ans ou plus, la déclaration reste demandée et les deux sont enregistrées ; si le signal indique moins de 16 ans (ou un compte supervisé sans autorisation applicable), **le signal l'emporte** : la connexion est refusée même si j'ai coché la case, avec le même message neutre, et l'app reste entièrement utilisable en local
- Scénario : signal d'âge indisponible (Q36)
  - Étant donné que l'API Play Age Signals n'est pas disponible (pays non couvert, erreur, Google Play Services absents ou trop anciens, délai dépassé)
  - Quand je lance la connexion
  - Alors la déclaration seule s'applique, sans message d'erreur ni blocage. Le recours au signal est vérifié à chaque nouvelle connexion, pas en arrière-plan.
- Scénario : signal d'âge modifié après la connexion
  - Étant donné un compte déjà connecté
  - Quand une nouvelle vérification (reconnexion) renvoie un signal indiquant moins de 16 ans
  - Alors l'IA en ligne est désactivée et la session fermée ; les données locales restent intactes
- Scénario : connexion au moment utile
  - Étant donné que je ne suis pas connecté
  - Quand j'active l'assistant en ligne (ou Paramètres > Compte > « Se connecter avec Google »)
  - Alors la feuille Credential Manager s'affiche avec mes comptes Google. Après sélection, l'app obtient un jeton d'identité Google, que le backend vérifie (signature, audience, expiration) avant de créer ou retrouver mon identifiant AZYVENIA.
- Scénario : données minimales
  - Étant donné une connexion réussie
  - Quand on inspecte ce que le backend conserve
  - Alors il ne garde, dans Firestore en région UE (Q39), que l'identifiant Google (sub), éventuellement l'adresse e-mail pour le support, les consentements avec leur date, la confirmation d'âge (date et source) et les compteurs de quota. Aucune donnée de l'app (notes, documents) n'est envoyée lors de la connexion.
- Scénario : annulation ou échec
  - Étant donné la feuille de connexion
  - Quand je l'annule, qu'aucun compte Google n'est présent, ou que le réseau est absent
  - Alors je reste en mode invité, avec un message clair et un bouton « Réessayer ». Aucune donnée locale n'est modifiée.
- Scénario : services Google indisponibles
  - Étant donné Google Play Services absents, désactivés ou trop anciens
  - Quand je tente de me connecter
  - Alors l'app explique que la connexion Google est indisponible sur cet appareil ; tout le reste fonctionne (Q28)
- Scénario : session persistante et sécurisée
  - Étant donné que je suis connecté
  - Quand je relance l'app ou redémarre le téléphone
  - Alors je reste connecté ; le jeton de session est stocké chiffré (`:core:security`), jamais en clair, et est exclu des sauvegardes Android
- Scénario : déconnexion
  - Étant donné que je suis connecté
  - Quand je me déconnecte (Paramètres > Compte)
  - Alors la session est supprimée, l'état Credential Manager est réinitialisé, l'IA en ligne est désactivée, et **mes données locales restent intactes**
- Scénario : verrouillage de l'app
  - Étant donné le verrouillage actif (SET-11, SET-12)
  - Quand je reviens dans l'app
  - Alors le déverrouillage AZYVENIA reste exigé ; la connexion Google ne le remplace pas
- Scénario : export et restauration
  - Étant donné une sauvegarde exportée (SET-08) puis restaurée sur un autre téléphone (SET-09)
  - Quand j'ouvre l'app
  - Alors la session n'est pas restaurée : je dois me reconnecter (le jeton n'est jamais inclus dans l'export)

**Hors périmètre** : connexion par e-mail et mot de passe, passkeys, synchronisation, Premium (Phase 4, ACC-01 et suivantes). Comptes enfants et moins de 16 ans (Q33 décidée).
**Questions ouvertes** : Q36 décidée (âge déclaré et signal Play Age Signals quand il est disponible ; validation juridique à faire avant l'ouverture de la Phase 2). Faut-il proposer la connexion à l'onboarding (recommandation : non, uniquement au moment utile) ?
**Notes UX / accessibilité** : bouton « Se connecter avec Google » conforme aux consignes de marque Google, libellé TalkBack explicite. Le mode invité n'est jamais présenté comme dégradé.
**Données sensibles** : identité (compte Google) : faible sensibilité, mais donnée personnelle à déclarer dans Data Safety.

### US-ACC-06 — Suppression du compte AZYVENIA
**En tant que** Youssef
**je veux** supprimer mon compte AZYVENIA depuis l'app ou depuis une page web
**afin de** faire valoir mon droit à l'effacement, même si j'ai désinstallé l'app

**Priorité** : Must (politique Google Play sur la suppression de compte)
**Estimation** : S

**Critères d'acceptation**
- Scénario : depuis l'app
  - Étant donné que je suis connecté
  - Quand je choisis « Supprimer mon compte » et confirme
  - Alors toutes les données côté serveur (documents Firestore du compte : identifiant, consentements, confirmation d'âge, compteurs de quota ; métriques liées) sont supprimées, je suis déconnecté, et mes données locales restent intactes (sauf si je choisis aussi « Effacer toutes mes données », SET-10)
- Scénario : depuis le web
  - Étant donné une page web publique (lien déclaré dans la fiche Google Play)
  - Quand je demande la suppression après authentification Google
  - Alors la suppression est effectuée dans le délai annoncé
- Scénario : erreur réseau
  - Étant donné l'absence de réseau
  - Quand je demande la suppression
  - Alors l'app l'indique et ne me déconnecte pas silencieusement

**Hors périmètre** : suppression des données synchronisées (Phase 4, ACC-03, qui étend cette story).
**Questions ouvertes** : —
**Notes UX / accessibilité** : la différence entre « supprimer mon compte » (serveur) et « effacer mes données » (appareil) est expliquée clairement.

## Epic CAP — Smart Capture
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-CAP-01 | Le bouton « + » (`:feature:capture`) devient Smart Capture : un point d'entrée unique (photo, scan, voix, texte, fichier, lien). | Must | M |
| US-CAP-02 | Je photographie une facture. L'app extrait le commerçant, le montant, la date, le type et la garantie éventuelle **sur l'appareil** (OCR Tesseract, puis règles, et Gemini Nano si l'appareil est compatible, AI-09). Si j'y ai consenti (AI-12), les cas difficiles peuvent être envoyés à Gemini (texte OCR uniquement, types sensibles exclus). L'app **propose** une fiche pré-remplie, avec un indice de confiance par champ. | Must | L |
| US-CAP-03 | Je valide, corrige ou rejette chaque champ avant l'enregistrement définitif. Rien n'est enregistré automatiquement. | Must | M |
| US-CAP-04 | L'app propose une catégorie et des tags. | Should | M |
| US-CAP-05 | L'app propose des rappels (fin de garantie, échéance de paiement) à cocher. | Must | S |
| US-CAP-06 | Une note vocale est transcrite **sur l'appareil** (reconnaissance vocale fournie par le système, `SpeechRecognizer` hors ligne selon la langue) et rendue consultable par recherche. Aucune transcription dans le cloud sans consentement explicite. Transcription vocale placée en Phase 2 (Q16 décidée). | Should | M |
| US-CAP-07 | Un lien importé est enrichi (titre, aperçu), uniquement si l'option « Récupérer le titre des liens » est activée (opt-in, Q17, MEM-06). | Could | S |
| US-CAP-08 | Détection de doublons (la même facture importée deux fois). | Could | M |

## Epic BRF — Daily Briefing
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-BRF-01 | Je reçois chaque matin (heure configurable, opt-in) une notification « Votre journée » : RDV, rappels importants, retards, échéances à 30 jours. | Should | M |
| US-BRF-02 | Le briefing est consultable en tête de Home. | Should | S |
| US-BRF-03 | Le briefing inclut des suggestions (« Votre garantie TV expire dans 1 mois »), générées **sur l'appareil** (règles, Gemini Nano si l'appareil est compatible). Le briefing n'appelle jamais le cloud en arrière-plan. | Could | M |

Note : la version sans IA (US-BRF-01 et 02) est réalisable par règles simples. Elle pourrait être avancée juste après le MVP.

## Epic SRC — Smart Search
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-SRC-01 | Recherche unifiée avec filtres par type, date et catégorie (extension de MEM-10). | Must | M |
| US-SRC-02 | **Réécrite (Q40).** Recherche sémantique en **opt-in** : « assurance voiture » trouve contrats, factures et rappels même sans le mot exact. Embeddings calculés **côté serveur par Vertex AI** (région UE, via le backend AZYVENIA), stockés **uniquement dans la base locale chiffrée**, comparaison sur l'appareil. Réservée aux utilisateurs connectés (16 ans et plus) ayant donné le consentement dédié (AI-12). Sinon : recherche par mots-clés (FTS) locale. | Should | L |
| US-SRC-03 | Recherche par date en langage naturel (« en mars 2026 »), par règles locales. | Could | M |

### US-SRC-02 — Recherche sémantique (embeddings Vertex AI, opt-in, Q40)
**En tant que** Youssef
**je veux** retrouver mes éléments par le sens de ma question et non par le mot exact
**afin de** trouver un contrat ou une facture même si je ne me souviens plus des termes employés

**Priorité** : Should (inchangée)
**Estimation** : L (inchangée : point d'entrée d'embeddings dans AI-11, indexation progressive, stockage local des vecteurs, recherche hybride)

**Critères d'acceptation**
- Scénario : désactivée par défaut
  - Étant donné une installation neuve, connectée ou non
  - Quand je cherche
  - Alors la recherche utilise uniquement l'index FTS local (MEM-10, SRC-01) ; aucun texte n'est envoyé pour l'indexation
- Scénario : activation
  - Étant donné Paramètres > IA > « Recherche intelligente »
  - Quand je l'active
  - Alors l'app exige la connexion Google (ACC-05, 16 ans et plus) puis le consentement dédié (AI-12) ; refuser l'un ou l'autre laisse la recherche FTS, sans blocage
- Scénario : indexation initiale et incrémentale
  - Étant donné la recherche sémantique activée
  - Quand l'indexation s'exécute (WorkManager, réseau disponible, option « Wi-Fi uniquement » activée par défaut)
  - Alors seuls les éléments autorisés (AI-03) sont envoyés, découpés en fragments de taille limitée, sans pièce jointe binaire (texte et texte OCR uniquement) ; les vecteurs reçus sont stockés dans la base chiffrée (TEC-05) avec la version du modèle. Les créations, modifications et suppressions sont réindexées ou retirées de l'index. Une progression est visible (« 320 éléments indexés sur 410 ») et l'indexation reprend après interruption sans tout recommencer.
- Scénario : types sensibles
  - Étant donné un document Identité, Santé ou Bulletin de salaire (exclusion par défaut)
  - Quand l'indexation s'exécute
  - Alors il n'est pas envoyé et reste trouvable par la recherche FTS ; le backend rejette aussi ces contenus (double contrôle, AI-11)
- Scénario : recherche
  - Étant donné un index sémantique construit
  - Quand je tape « assurance voiture »
  - Alors la requête est convertie en embedding par le backend, la similarité est calculée **sur l'appareil**, et les résultats combinent correspondances sémantiques et FTS (les correspondances exactes restent en tête). Le temps de réponse cible est inférieur à 2 s sur un réseau 4G.
- Scénario : hors ligne, quota ou backend indisponible
  - Étant donné l'absence de réseau, un quota d'indexation atteint ou la coupure budgétaire (AI-11)
  - Quand je cherche
  - Alors l'app bascule sur la recherche FTS avec une mention discrète (« Recherche par mots-clés »), sans erreur bloquante ; l'indexation reprend plus tard
- Scénario : désactivation, révocation, déconnexion
  - Étant donné la recherche sémantique active
  - Quand je la désactive, retire le consentement ou me déconnecte
  - Alors plus aucun envoi n'a lieu immédiatement, l'index sémantique local est supprimé, et la recherche FTS reste disponible
- Scénario : changement de modèle d'embeddings
  - Étant donné que le backend passe à une nouvelle version du modèle
  - Quand l'app détecte une version différente de celle de l'index
  - Alors l'index est reconstruit progressivement ; pendant la reconstruction, les vecteurs de versions différentes ne sont jamais comparés entre eux (repli FTS)
- Scénario : export et sauvegarde
  - Étant donné un export (SET-08)
  - Quand il est généré
  - Alors l'index sémantique n'est pas inclus (il est recalculable) ; après restauration, l'indexation est relancée seulement si la fonction est réactivée avec consentement

**Hors périmètre** : modèle d'embeddings sur l'appareil, stockage des embeddings côté serveur (ni Firestore ni base vectorielle), indexation des fichiers binaires (images, PDF sans texte OCR), synchronisation de l'index entre appareils (Phase 4 : à traiter avec SYN).
**Questions ouvertes** : valeurs du quota d'indexation et de recherche (à fixer avec la modélisation des coûts, AI-11) ; modèle d'embeddings Vertex AI exact (choisi au cadrage, multilingue FR et EN au minimum).
**Notes UX / accessibilité** : la nature de la recherche (« Recherche intelligente » ou « Recherche par mots-clés ») est textuelle et annoncée par TalkBack ; la progression d'indexation n'est pas exprimée uniquement par une barre de couleur.
**Données sensibles** : oui. L'indexation envoie potentiellement l'ensemble du texte autorisé ; les embeddings peuvent permettre de reconstituer partiellement le texte, d'où leur stockage uniquement local et chiffré. À couvrir par l'AIPD et la section Data Safety.

## Dépendances
- CAP-02 dépend de DOC-08 (OCR Tesseract). Gemini Nano (AI-09, AI-10) et le cloud (AI-11, AI-12, ACC-05) l'améliorent mais ne sont pas requis pour une première version par règles.
- AI-02 dépend de TEC-10 et, pour la génération, d'AI-11, AI-12 et ACC-05 (mode cloud). AI-09 et AI-10 (Gemini Nano) sont un bonus et ne bloquent aucune story. Idéalement de SRC-02.
- AI-11 dépend de la mise en place du projet GCP (Cloud Run UE, Vertex AI UE, **Firestore UE** (Q39), Secret Manager, alertes de budget).
- SRC-02 dépend d'AI-11 (point d'entrée d'embeddings), d'AI-12 (consentement dédié), d'ACC-05 (connexion, 16 ans et plus), d'AI-03 (sources autorisées) et de SRC-01 (recherche FTS en repli). AI-02 peut s'appuyer sur SRC-02 quand il est activé, sans en dépendre.
- ACC-05 utilise l'API Play Age Signals (Q36) dans `:core:auth`, à ajouter à la liste d'autorisation de TEC-15.
- AI-11 dépend d'ACC-05 (jeton d'identité) et de Play Integrity ; il est le premier composant du backend qui servira au compte, à la synchronisation et à Premium (Phase 4).
- ACC-06 est livrée en même temps qu'ACC-05 (politique Google Play).
- AI-13 et les quotas d'AI-11 préparent PRM-02 (Premium, Phase 4).
- AI-06 dépend de la Phase 3 (Finance) pour être complet.
- Le chiffrement de bout en bout de la future synchronisation (Q30, décidé) reste compatible : l'IA cloud ne reçoit que des extraits envoyés par l'app avec consentement (ponctuellement pour l'assistant, progressivement pour l'indexation SRC-02), jamais la base synchronisée ni ses clés.
- SEC-05 (Phase 4, tableau de bord des autorisations de l'IA) prolonge AI-12 ; le journal des envois est livré dès AI-12.
- Mise à jour obligatoire, avant l'ouverture de l'IA cloud : politique de confidentialité, section Data Safety de Google Play, textes SET-02 et SET-10.

## Risques
| Risque | Impact | Mitigation |
|---|---|---|
| **Offre gratuite Gemini : Google peut utiliser les contenus envoyés et les réponses pour améliorer ses produits, et des relecteurs humains peuvent les lire** (conditions additionnelles de l'API Gemini pour les services non payants) | **Critique** (RGPD, confiance, données personnelles potentiellement sensibles) | Décidé (Q31) : offre gratuite de l'API Gemini réservée au développement, **avec des données fictives uniquement** ; **Vertex AI payant en région UE, avec DPA, avant tout lancement public**, même en bêta ouverte. Vérifier les conditions en vigueur au moment du lancement. |
| **Offre gratuite non autorisée pour des utilisateurs de l'EEE, de la Suisse et du Royaume-Uni** (les versions des conditions consultées imposent les services payants pour les apps proposées à ces utilisateurs) | **Bloquant** pour un lancement en France et dans l'UE | Même mitigation : Vertex AI payant (Q31). À confirmer juridiquement sur la version en vigueur des conditions. |
| **RGPD** : données de catégories particulières (santé, identité), sous-traitance à Google, transferts hors UE | Critique | AIPD avant ouverture. DPA avec Google. Vertex AI et Cloud Run en région UE (Q31, Q32). Types sensibles exclus par défaut et double contrôle serveur. Minimisation. Base légale : consentement explicite (AI-12). Registre des traitements. |
| **Confiance et cohérence du discours** : l'app se présente comme privée, et une partie des données peut partir chez Google | Élevé | Principe reformulé honnêtement (« local par défaut, cloud Google avec consentement », document 00). Mode invité complet. Consentement nommant Google. Journal des envois. Politique de confidentialité et section **Data Safety** de Google Play mises à jour (données partagées avec un tiers pour une fonctionnalité de l'app, chiffrement en transit, suppression possible). |
| **Coût par utilisateur** (facturation par jeton, croissance non maîtrisée, abus) | Élevé | Décidé (Q31) : Gemini Flash, quota d'environ 20 requêtes par jour en gratuit, quota global, alerte de budget Google Cloud et coupure automatique au-delà (AI-11). Suivi du coût par requête et par utilisateur actif. Usage étendu réservé à Premium (PRM-02). Modélisation du coût avant la bêta publique. |
| **Exploitation du backend par une seule personne** (indisponibilité non détectée, incident de sécurité, dépendance à l'exploitant) | Moyen | Décidé (Q32) : Cloud Run sans état (redémarrage et mise à l'échelle gérés), Secret Manager, alertes de base (erreurs, latence, budget), coupure automatique. Repli local systématique dans l'app : une panne du backend ne bloque jamais les fonctions locales. |
| **Dépendance à Google** (évolution des prix et des conditions, dépréciation de modèles, suspension de compte) | Moyen à élevé | Proxy AZYVENIA avec contrat d'API stable : changement de modèle ou de fournisseur sans mise à jour de l'app. Fonctions locales toujours disponibles. Veille sur le calendrier de dépréciation des modèles. |
| **Disponibilité régionale** (API Gemini non disponible dans certains pays, régions Vertex AI limitées) | Moyen | Vérification du pays côté backend, message clair et mode local en repli. Liste des pays de lancement alignée sur la disponibilité. |
| **Latence** (réseau mobile, temps de génération de plusieurs secondes) | Moyen | Réponses en flux (streaming), délai maximal puis repli local, indicateurs de progression accessibles, réponses courtes par défaut. Le briefing n'appelle jamais le cloud. Seule l'indexation sémantique (SRC-02) appelle le cloud en arrière-plan, et uniquement après activation et consentement dédiés (Q40). |
| **Fuite de la clé API ou abus du backend** | Élevé | Clé uniquement côté serveur (AI-11). Jeton Google vérifié et Play Integrity. Rate limiting. Tests d'intrusion. |
| Disponibilité limitée de Gemini Nano (peu d'appareils compatibles, API ML Kit GenAI récente) | Faible | Décidé (Q29) : bonus en Could (AI-09, AI-10), aucun modèle embarqué ni téléchargé par l'app, aucune story ne dépend de ce niveau. |
| Hallucinations (mauvaise date de garantie) | Élevé | Sources obligatoires, « je ne sais pas », validation humaine, jeu de référence. |
| Qualité de l'extraction (formats de factures variés, langues, OCR Tesseract) | Moyen | Indice de confiance, correction facile, prétraitement OpenCV, repli Gemini sur consentement. |
| Politique Google Play sur l'IA générative | Moyen | Signalement de contenu dans l'assistant, conformité à la politique « AI-generated content ». |
| Mineurs (comptes Google d'adolescents) | Moyen | Décidé (Q33) : 16 ans minimum pour la connexion et l'IA en ligne (ACC-05), aucune limite pour les fonctions locales. Décidé (Q36) : âge déclaré, complété par le signal Play Age Signals quand il est disponible (le signal l'emporte s'il indique moins de 16 ans). Risque résiduel : la déclaration seule est contournable dans les pays non couverts par le signal ; validation juridique avant l'ouverture. Conditions d'utilisation adaptées. |
| **Coût des embeddings** (indexation initiale de toute la base autorisée, réindexation à chaque changement de modèle, une requête d'embedding par recherche) | Moyen | Décidé (Q40) : opt-in uniquement ; quota d'indexation et de recherche distinct par utilisateur, paramétrable côté serveur ; fragments limités au texte (pas de binaires) ; indexation incrémentale ; inclus dans l'alerte de budget et la coupure (AI-11) ; mesure du coût d'indexation par utilisateur actif avant la bêta. Éventuel quota élargi en Premium (PRM-02). |
| **Envoi de contenu pour l'indexation** (le texte de tous les éléments autorisés quitte l'appareil, contrairement à l'assistant qui n'envoie que des extraits ponctuels ; les embeddings peuvent être partiellement inversibles) | Élevé (RGPD, confiance) | Consentement dédié et explicite (AI-12), distinct de celui de l'assistant ; types sensibles exclus et double contrôle serveur ; Vertex AI UE avec DPA ; aucun stockage du texte ni des vecteurs côté serveur (ni Firestore ni journaux) ; vecteurs stockés uniquement dans la base locale chiffrée ; désactivation qui efface l'index local ; traitement couvert par l'AIPD et la section Data Safety. |
| Stockage Firestore (fuite ou accès non autorisé aux données de compte) | Faible à moyen | Décidé (Q39) : Firestore UE dans le même projet GCP, aucun contenu utilisateur, accès client fermé par les règles de sécurité, compte de service à droits minimaux, suppression complète avec le compte (ACC-06). |
