# AZYVENIA — Vision et roadmap

> **Your Life. One Place.**

## 1. Vision
AZYVENIA est un assistant personnel qui centralise en un seul endroit les informations, documents, dépenses, achats, rendez-vous et rappels de l'utilisateur. Il sait les **retrouver au bon moment**.
L'utilisateur ne doit pas avoir l'impression d'utiliser dix applications, mais un seul assistant qui connaît ce qu'il lui confie.

Exemple fondateur : « J'ai acheté mon téléviseur Samsung en mars 2026 pour 650 €. » Six mois plus tard, l'utilisateur retrouve en quelques secondes :
- la note ;
- la facture ;
- la date de fin de garantie ;
- le rappel associé.

## 2. Principes produit
| Principe | Signification | Conséquence concrète |
|---|---|---|
| **Offline First** | Les fonctions essentielles marchent sans Internet. | La source de vérité est la base locale (Room). Aucune fonction du MVP ne nécessite de réseau. Le cloud est un réplica optionnel. |
| **Smart Assistant** | L'IA aide à organiser, rechercher et exploiter les informations. | Elle arrive en Phase 2, sur des fondations de données propres et liées. Elle cite toujours ses sources et n'enregistre rien sans validation de l'utilisateur. |
| **All-in-One** | Une seule application pour le quotidien. | Un modèle de données centralisé et des liens entre entités (section 7). Recherche, Dashboard et capture sont transverses. |
| **Privé par conception : local par défaut, cloud Google avec consentement** (décidé le 2026-12-18, reformulé avec Q27) | Les données sont chiffrées sur l'appareil et y restent par défaut. Rien ne part sans un consentement explicite. Si l'utilisateur active l'assistant en ligne (Phase 2), des extraits choisis sont envoyés à **Google (Gemini)** via le backend AZYVENIA. | MVP 100 % local : base et fichiers chiffrés, verrouillage de l'app. Phase 2 : IA locale (règles, FTS ; Gemini Nano en bonus sur les appareils compatibles, sans modèle embarqué, Q29) en priorité ; Gemini cloud uniquement après connexion Google (16 ans et plus, Q33) et opt-in par fonction, types sensibles exclus par défaut, journal des envois. En production : Gemini Flash sur **Vertex AI en région UE**, offre payante avec DPA (Q31) ; l'offre gratuite de l'API Gemini ne sert qu'au développement, avec des données fictives. Le discours produit ne promet jamais « rien ne quitte votre téléphone » sans la mention « sauf si vous activez l'assistant en ligne ». |
| **Distribué sur Google Play, cœur indépendant de GMS** (Q28, décidé le 2026-12-18 ; remplace « Universel, sans Google Play Services ») | Les fonctions cœur (capture, documents, scan, OCR, rappels, agenda, sécurité) ne dépendent pas des Google Play Services. Les services Google sont acceptés pour les fonctions connectées. | Scan : CameraX + OpenCV. OCR : Tesseract. PDF : `PdfRenderer`. Services Google autorisés via une liste d'autorisation par module (TEC-15) : Play Asset Delivery (langues OCR), Firebase Crashlytics en opt-in, dans `:app` uniquement (Q13), Credential Manager / Sign in with Google, Play Integrity et ML Kit GenAI pour Gemini Nano (Phase 2, Q29), Play Billing (Phase 4). |

## 3. Personas
**P1 — Camille, 34 ans, « l'organisée débordée »**
- Situation : salariée, parent d'un enfant, gère seule les papiers du foyer.
- Douleurs : factures éparpillées entre e-mails, tiroirs et photos ; garanties oubliées ; renouvellements (passeport, assurance) découverts trop tard.
- Attentes : tout retrouver vite, être prévenue à temps, ne pas passer de temps à classer.

**P2 — Youssef, 27 ans, « le mobile pressé »**
- Situation : indépendant, souvent en déplacement, réseau aléatoire.
- Usage : capture beaucoup (photos, liens, idées) et veut retrouver hors connexion.
- Attentes : capture en deux tapotements, recherche instantanée hors ligne. Sensible à la confidentialité : il refuse d'envoyer ses documents n'importe où.

**P3 — Martine, 62 ans, « la prudente »**
- Situation : retraitée, polices de caractères agrandies, utilise parfois TalkBack.
- Usage : gère ses rendez-vous médicaux et ses contrats.
- Attentes : interface lisible, peu d'écrans, rappels fiables, aucune perte de données.

## 4. Roadmap par phase
| Phase | Objectif | Contenu | Critère de sortie |
|---|---|---|---|
| **Phase 1 — MVP** | Une première version réellement utilisable, 100 % locale, sans compte ni cloud (Q1 validée), sécurisée, et des fondations solides. | Socle multi-modules (section 10), sécurité (base et fichiers chiffrés, verrouillage biométrique ou PIN), Dashboard, Memory, Documents (import, métadonnées, garanties), Reminders, Calendar, Settings (mode local, thème, langue FR et EN, export chiffré et export lisible). | Un utilisateur peut capturer, retrouver et être rappelé sans réseau ni compte. Crash-free ≥ 99,5 %. |
| **Phase 2 — Intelligence** | Rendre l'app proactive. | Smart Capture (OCR structuré), Smart Search, Daily Briefing, AI Assistant. Connexion Google optionnelle, 16 ans et plus (ACC-05, ACC-06, Q33). IA hybride : sur l'appareil en priorité (règles, FTS ; Gemini Nano en bonus, sans modèle embarqué, Q29) ; Gemini Flash sur Vertex AI UE via le backend AZYVENIA (Cloud Run UE), sur consentement (Q27, Q31, Q32). Transcription vocale sur l'appareil (CAP-06, Q16). | Les extractions sont validées par l'utilisateur. Les réponses de l'IA sont sourcées. Le consentement est explicite et nomme Google. L'app reste entièrement utilisable en mode invité. Vertex AI payant avec DPA, quotas, alerte de budget et coupure, AIPD, politique de confidentialité et Data Safety à jour avant l'ouverture publique. |
| **Phase 3 — Quotidien** | Couvrir l'argent, les achats et les tâches. | Finance (manuelle), Shopping, Tasks. Import en lecture seule du calendrier du téléphone (Could, Q7). Family déplacée en Phase 4 (Q9). | Une facture est liée à une dépense, un achat, une garantie et un rappel de bout en bout. |
| **Phase 4 — Écosystème et Premium** | Multi-appareils, partage et monétisation. | Compte complet (extension de la connexion Google de la Phase 2), Cloud Sync chiffrée de bout en bout (Q30), Family (après Cloud Sync, Q9), i18n étendue (arabe et RTL, Q8), Sécurité avancée, Premium freemium sans publicité (Q14). | La synchronisation sans perte est prouvée. Conforme RGPD. Abonnement opérationnel. |

## 5. Ordre de développement recommandé
1. Socle technique (US-TEC) : découpage multi-modules et convention plugins (TEC-13 à TEC-15), architecture, Compose, navigation, thème, DataStore, WorkManager.
2. Sécurité et données : gestion des clés (TEC-16), base Room chiffrée, stockage de fichiers chiffré, modèle de liens (TEC-05, 06, 07) : prérequis de tout le reste.
2 bis. Verrouillage de l'app (SET-11, SET-12) : peut être développé en parallèle de Memory.
3. Memory : la valeur la plus immédiate, et la recherche y est établie.
4. Documents : import, métadonnées, garanties. Scan (CameraX + OpenCV) et OCR (Tesseract, FR et EN embarqués, autres langues via Play Asset Delivery) sur l'appareil si la capacité le permet.
5. Reminders : notifications fiables, liées aux documents.
6. Calendar.
7. Dashboard (shell dès l'étape 1, contenu réel une fois les modules disponibles).
8. Settings : en continu, car thème et langue sont nécessaires tôt. Export et suppression avant la release.
9. Phase 2 : Smart Capture (règles locales), puis connexion Google et backend proxy Gemini sur Cloud Run UE et Vertex AI UE (ACC-05, ACC-06, AI-11, AI-12), puis AI Assistant.
10. Phase 3 : Finance et Shopping, puis Tasks.
11. Phase 4 : compte complet, Cloud Sync, puis Family, Premium.

Écart assumé par rapport à l'ordre fourni : le Dashboard agrège les autres modules. Son **contenu** est donc développé après eux, mais son **squelette** l'est dès le socle.

## 6. Navigation
**Cible (Phase 3 et suivantes)** : barre inférieure à 5 entrées.
- Home (Dashboard) ;
- Memory (notes et documents) ;
- Planning (calendrier, rappels, tâches) ;
- Finance (dépenses, budgets) ;
- Assistant (IA).

Un bouton central « + » ouvre la capture depuis n'importe quel écran principal. Les autres fonctions passent par des menus secondaires : Settings via l'avatar ou le profil en haut du Dashboard, recherche globale via l'icône en haut.

**Décision MVP (Q5 validée le 2026-12-18)** :
- **3 entrées** : Home, Memory, Planning, plus le bouton « + ».
- Finance et Assistant ne sont pas affichés tant qu'ils n'existent pas. Pas d'onglet vide « Bientôt » : cela crée de la frustration et nuit à la perception de qualité.
- Le « + » du MVP ouvre une **feuille de capture manuelle** : note, photo, document, rappel, événement. Il deviendra Smart Capture en Phase 2.
- Les 5 entrées s'affichent ensuite progressivement : Assistant en Phase 2, Finance en Phase 3.

Placement du « + » : FAB central intégré à la barre, retenu sous réserve de tests d'accessibilité concluants (libellé TalkBack « Ajouter », cible de 56 dp). À défaut, FAB flottant en bas à droite (Material 3 standard).

## 7. Modèle de données centralisé et interconnexion
### 7.1 Entités métier (vue fonctionnelle)
| Entité | Phase | Description | Données sensibles |
|---|---|---|---|
| **Note** (Memory) | 1 | Texte, titre, photos, liens, audio, tags, catégorie, favori. | Oui : contenu libre. |
| **Document** | 1 | Fichier (PDF ou image), type, catégorie, émetteur, date d'émission et d'expiration, montant optionnel, texte OCR. | Oui, fortement : bulletins de salaire, papiers d'identité, santé. |
| **Garantie** | 1 (attribut du Document) | Date d'achat, durée, date de fin, produit. Devient une entité liée à l'Achat en Phase 3. | Faible. |
| **Rappel** | 1 | Notification datée : date et heure, récurrence, priorité, état (à venir, fait, ignoré, en retard), élément cible optionnel désigné par un lien générique **type + id** (note, document, événement au MVP ; tâche en Phase 3). Décision Q12. | Selon le contenu. |
| **Événement** | 1 | Titre, début et fin, journée entière, lieu, récurrence, notifications, éléments liés. | Oui : rendez-vous médicaux, par exemple. |
| **Tag / Catégorie** | 1 | Transverses. Un élément a **une catégorie** et **plusieurs tags** ; la liste de catégories est **commune à Memory et Documents** (Q15). | Non. |
| **Dépense / Revenu** | 3 | Montant, devise, date, catégorie, commerçant, moyen de paiement, récurrence. | Oui : finances. |
| **Achat / Produit** | 3 | Produit, marque, prix, lieu, date, garantie, retour. | Faible. |
| **Tâche** | 3 | Élément à accomplir : titre, échéance optionnelle, priorité, sous-tâches, liste. Notion distincte du Rappel ; peut porter un ou plusieurs rappels (Q12). | Selon le contenu. |
| **Membre / Espace familial** | 4 | Partage (après Cloud Sync, Q9). | Oui : données de tiers. |

### 7.2 Le lien comme citoyen de première classe
Toute entité peut être liée à toute autre par un **lien typé et bidirectionnel**. Exemples :
- Document « Facture TV » ↔ Dépense 650 € ↔ Achat « TV Samsung » ↔ Rappel « Fin de garantie 03/2028 » ↔ Note « Achat TV ».
- Événement « RDV notaire » ↔ Document « Compromis » ↔ Rappel « J-1 apporter le compromis ».

Règles fonctionnelles :
- Un lien est visible des deux côtés, dans une section « Éléments liés » de chaque fiche.
- Supprimer un élément ne supprime jamais les éléments liés. Les liens disparaissent et l'utilisateur est averti du nombre de liens rompus.
- Exception : un rappel **généré automatiquement** par une date (expiration, garantie) est proposé à la suppression avec son élément source (case cochée par défaut).
- Chaque entité porte des métadonnées communes : identifiant global unique (UUID), dates de création et de modification, suppression logique (corbeille, préparation de la synchronisation), source (manuel ou import ; IA en Phase 2).
- Une **recherche transverse** (Phase 1 : plein texte local) interroge toutes les entités.

### 7.3 Préparation de la synchronisation (sans la livrer)
- Identifiants UUID, pas d'auto-incrément exposé.
- Horodatages UTC, suppression logique et `updatedAt` sur chaque entité.
- Fichiers référencés par un identifiant, jamais par un chemin absolu.
- La couche Repository isole les sources de données : un `RemoteDataSource` pourra être ajouté sans toucher à l'UI.

## 8. Exigences non fonctionnelles (ENF)
### ENF-1 — Offline
- 100 % des fonctions du MVP marchent en mode avion, y compris la recherche et les notifications.
- Aucun écran ne doit bloquer en attendant le réseau.

### ENF-2 — Confidentialité des données personnelles
- Données stockées dans l'espace privé de l'application. Aucun fichier dans le stockage partagé sans action explicite (export, partage).
- **Sauvegarde Android (Auto Backup et transfert d'appareil)** : base, documents et clés **exclus**, à configurer dans `backup_rules.xml` et `data_extraction_rules.xml`. Une base chiffrée par une clé du Keystore serait de toute façon illisible sur un autre appareil. La sauvegarde passe par l'export chiffré (SET-08). Décidé : Q3.
- **Chiffrement au repos dès le MVP** (Q3 décidée) : base chiffrée (SQLCipher ou équivalent) et fichiers chiffrés, avec des clés protégées par l'Android Keystore (TEC-05, TEC-07, TEC-16). Verrouillage de l'app par biométrie, code de l'appareil ou code PIN AZYVENIA (SET-11, SET-12).
- Aucun SDK de publicité, jamais (Q14). Aucun analytics tiers au MVP. Rapports de plantage via **Firebase Crashlytics, en opt-in** (désactivé par défaut), sans aucune donnée utilisateur dans les logs (Q13).
- Permissions demandées au moment de l'usage (caméra, micro, notifications, alarmes exactes), avec une explication et un fonctionnement dégradé en cas de refus.
- Données sensibles possibles (santé, identité, finances, salaires) : un traitement « catégories particulières » RGPD est à envisager dès qu'un cloud ou une IA distante intervient.
- **Envois de données utilisateur** (décisions Q1, Q27 et Q31 du 2026-12-18) : **aucun au MVP**, hors rapports de plantage Crashlytics en opt-in (sans donnée utilisateur). Le titre des liens n'est récupéré que sur opt-in (Q17). En Phase 2, seule l'IA cloud peut recevoir des extraits, vers **Google (Gemini Flash sur Vertex AI, région UE) via le backend AZYVENIA (Cloud Run UE)**, après connexion Google (16 ans et plus) et consentement explicite par fonction (AI-12). Types sensibles exclus par défaut, aucune conservation du contenu par AZYVENIA, journal des envois local. **Offre gratuite de l'API Gemini interdite en production** (développement uniquement, données fictives) : Vertex AI payant, DPA et AIPD avant l'ouverture publique. Pas d'OCR ni de scan dans le cloud.
- **Photos importées** : métadonnées EXIF, dont la localisation GPS, supprimées à l'import (Q18).
- **Politique de confidentialité et section Data Safety de Google Play** : rédigées pour le MVP (aucune donnée personnelle collectée ni partagée ; à déclarer : téléchargements Play Asset Delivery et diagnostics de plantage Firebase Crashlytics en opt-in), puis mises à jour avant la Phase 2 (compte Google, données partagées avec Google pour l'IA).
- Droit d'accès, à la portabilité et à l'effacement : export chiffré, **export lisible** (JSON, CSV, fichiers, avec avertissement, Q10) et suppression totale disponibles dès le MVP (US-SET).
- Captures d'écran : option FLAG_SECURE à évaluer (Should, Phase 4 Sécurité).

### ENF-3 — Accessibilité (WCAG 2.1 AA appliqué au mobile)
- Toutes les actions sont utilisables avec TalkBack : `contentDescription` et sémantique Compose, ordre de focus logique.
- Mise en page sans troncature bloquante jusqu'à une échelle de police de 200 % (Android 14 et plus).
- Contraste ≥ 4,5:1 pour le texte et ≥ 3:1 pour les composants, en thème clair et sombre.
- Cibles tactiles ≥ 48 dp.
- L'information n'est jamais portée par la couleur seule (priorités, retards).
- Respect du réglage « supprimer les animations ».

### ENF-4 — Internationalisation prête dès le départ
- Aucune chaîne en dur : tout passe par `strings.xml`, avec des pluriels (`plurals`) et des paramètres positionnels.
- Dates, heures, nombres et devises formatés selon la locale (java.time et API ICU d'Android).
- Mise en page en start/end (jamais left/right) pour préparer le RTL (arabe en Phase 4).
- Langue par application : API de locales par app (Android 13 et plus) et rétrocompatibilité AppCompat (minSdk 28).
- Horodatages stockés en UTC, avec le fuseau de l'événement conservé.
- Langues du MVP : FR et EN (Q8 décidée). L'app suit la langue du téléphone si elle est prise en charge ; sinon, **repli sur l'anglais**. Arabe (RTL) en Phase 4.

### ENF-5 — Performance et fiabilité
- Démarrage à froid < 1,5 s sur un appareil milieu de gamme de référence, avec des Baseline Profiles.
- Recherche locale : résultats en < 300 ms pour 10 000 éléments (FTS).
- Défilement des listes à 60 fps sans saccade notable.
- Aucune opération disque ou réseau sur le thread principal.
- Notifications : un rappel programmé se déclenche à ± 1 min, y compris après redémarrage, en Doze et après mise à jour de l'app.
- Migrations Room testées : aucune perte de données lors d'une mise à jour.
- Taille de l'APK ou AAB à surveiller : bibliothèques natives OpenCV et Tesseract découpées par ABI (AAB). Données de langue OCR (Q24) : FR et EN en variante compacte (« fast ») dans les assets de l'app, soit quelques Mo supplémentaires au téléchargement (à mesurer en CI), et environ le double sur l'appareil, car les fichiers sont copiés des assets vers le stockage interne pour Tesseract. Autres langues en asset packs Play Asset Delivery à la demande (aucun impact sur l'installation). Aucun modèle de langage embarqué en Phase 2 (Q29) : Gemini Nano, s'il est utilisé, est fourni par le système (AICore).
- Chiffrement : le surcoût de SQLCipher et du chiffrement des fichiers ne doit pas faire sortir des budgets ci-dessus (démarrage, recherche).

### ENF-6 — Compatibilité
- minSdk 28, targetSdk 37.
- Edge-to-edge obligatoire (imposé à partir de targetSdk 35), insets gérés.
- Prédictive back.
- Restrictions sur les alarmes exactes et les services de premier plan conformes aux versions récentes.
- **Distribution exclusivement sur Google Play** (Q28). Les fonctions cœur du MVP (capture, documents, scan, OCR des langues embarquées, rappels, agenda, sécurité, export) ne dépendent pas des Google Play Services et fonctionnent si ceux-ci sont absents, désactivés ou obsolètes. Les fonctions connectées (langues OCR à la demande via Play Asset Delivery, connexion Google, IA cloud, Premium) peuvent en dépendre ; elles affichent un message clair si le service Google requis est indisponible. Liste d'autorisation des bibliothèques Google vérifiée par TEC-15.

## 9. Definition of Done commune (s'applique à toute story)
Ces cas limites transverses ne sont pas répétés dans chaque story. Ils sont **toujours** testés :
1. Mode sombre et clair : rendu correct, contraste conforme.
2. Rotation et changement de configuration (y compris multi-fenêtre et pliables) : aucune perte de saisie ni d'état. Saisie en cours conservée après la mort du processus (SavedStateHandle).
3. TalkBack : chaque élément interactif est annoncé avec son rôle et son état.
4. Police à 200 % : contenu lisible et défilable.
5. Mode avion : fonctionnel.
6. État vide, état de chargement et état d'erreur définis.
7. Chaînes externalisées (FR et EN).
8. Tests unitaires du ViewModel et des cas d'usage. Test d'UI sur le parcours principal.
9. Règles de dépendances entre modules respectées (TEC-15) : la vérification automatique passe.
10. Aucune donnée personnelle en clair sur le disque, hors fichiers temporaires purgés (TEC-07).

## 10. Architecture applicative (décidée le 2026-12-18)
**Choix** : MVVM + Clean Architecture + découpage multi-modules Gradle. Stories : TEC-02, TEC-13, TEC-14, TEC-15, TEC-16.

### 10.1 Couches
- **UI** (Compose + ViewModel) : chaque écran expose un état unique (`UiState`) et reçoit des événements (flux unidirectionnel).
- **Domain** (use cases et interfaces de Repository) : Kotlin pur, sans aucune dépendance Android. C'est là que vivent les règles métier (calcul de fin de garantie, délais de rappel, règles de liens).
- **Data** (implémentations des Repository) : orchestre les sources locales (Room, DataStore, fichiers) et, plus tard, une source distante (Phase 4), sans impact sur l'UI ni le domain.

### 10.2 Modules
| Module | Responsabilité | Peut dépendre de |
|---|---|---|
| `:app` | Point d'entrée, activité unique, assemblage de la navigation entre features, injection de dépendances globale. | Tous les modules `:feature:*` et `:core:*` nécessaires. |
| `:core:model` | Modèles métier partagés (Note, Document, Rappel, Événement, Lien...). Kotlin pur. | Aucun. |
| `:core:domain` | Use cases et interfaces de Repository. Kotlin pur. | `:core:model`. |
| `:core:data` | Implémentations des Repository. | `:core:domain`, `:core:model`, `:core:database`, `:core:datastore`, `:core:security`. |
| `:core:database` | Room (entités, DAO, migrations, FTS), base chiffrée. | `:core:model`, `:core:security`. |
| `:core:datastore` | Préférences (DataStore). | `:core:model`. |
| `:core:security` | Gestion des clés (Android Keystore), chiffrement des fichiers, fourniture de la clé de base. | Aucun module métier. |
| `:core:designsystem` | Thème AZYVENIA, jetons, composants de base. | Aucun module métier. |
| `:core:ui` | Composants UI partagés liés au métier (carte d'élément lié, états vide/erreur). | `:core:designsystem`, `:core:model`. |
| `:core:notifications` | Canaux, construction des notifications, planification des alarmes. | `:core:model`, `:core:domain`. |
| `:core:testing` | Faux Repository, données de test, règles de test partagées. | `:core:domain`, `:core:model`. Uniquement en dépendance de test. |
| `:feature:dashboard` | Home. | `:core:*` (hors `:core:database`, `:core:datastore` en direct, voir 10.3). |
| `:feature:memory` | Notes, recherche. | Idem. |
| `:feature:documents` | Documents, scan, OCR, visionneuse. | Idem. |
| `:feature:reminders` | Rappels. | Idem. |
| `:feature:calendar` | Agenda. | Idem. |
| `:feature:settings` | Paramètres, sauvegarde, verrouillage. | Idem. |
| `:feature:capture` | Feuille « + » (capture manuelle au MVP, Smart Capture en Phase 2). | Idem. |
| `build-logic` | Convention plugins Gradle (configuration Android, Compose, feature, bibliothèque Kotlin pure, tests, qualité). | — |

### 10.3 Règles de dépendances (vérifiées automatiquement, TEC-15)
1. Un module `:feature:*` ne dépend **jamais** d'un autre module `:feature:*`. La navigation entre features est assemblée par `:app`.
2. `:core:domain` et `:core:model` sont en Kotlin pur : aucune dépendance Android ni bibliothèque UI.
3. Les features accèdent aux données uniquement via les use cases ou interfaces de `:core:domain`, jamais directement via Room ou DataStore.
4. Aucun module `:core:*` ne dépend d'un module `:feature:*` ni de `:app`.
5. `:core:testing` n'est jamais une dépendance de production.
6. Les nouveaux modules (Phase 2 : `:feature:assistant`, `:core:ai`, `:core:auth` ; Phase 3 : `:feature:finance`...) suivent les mêmes règles.
7. **Bibliothèques Google (GMS, Firebase, Play)** : interdites dans `:core:model`, `:core:domain`, `:core:data`, `:core:database`, `:core:datastore`, `:core:security`, `:core:designsystem`, `:core:ui`, `:core:notifications`. Ailleurs, seules celles de la liste d'autorisation sont permises, dans les modules désignés (par exemple Play Asset Delivery pour les langues OCR, Firebase Crashlytics dans `:app` uniquement, Credential Manager et Play Integrity dans `:core:auth` et `:core:ai`, ML Kit GenAI dans `:core:ai`). Décisions Q13, Q28 et Q29.
