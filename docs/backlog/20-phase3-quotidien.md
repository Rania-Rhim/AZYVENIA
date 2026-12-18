# Phase 3 — Gestion avancée du quotidien

**Objectif** : compléter la boucle « facture → dépense → achat → garantie → rappel », et ajouter les tâches.
**Family** : déplacée en Phase 4, après Cloud Sync (Q9 décidée le 2026-12-18). Voir le document 30, Epic FAM.
**Navigation** : l'onglet Finance apparaît. Planning intègre les Tâches. Shopping est accessible depuis Memory ou Finance, ou par un menu secondaire (à décider).

## Epic FIN — Finance (manuelle, sans connexion bancaire)
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-FIN-01 | Saisir une dépense (montant, devise, date, catégorie, commerçant, moyen de paiement, note). | Must | M |
| US-FIN-02 | Saisir un revenu. | Must | S |
| US-FIN-03 | Créer une dépense depuis une facture (document), avec un lien automatique. Les documents existants avec montant (MVP) peuvent être convertis. | Must | S |
| US-FIN-04 | Catégories de dépenses (par défaut et personnalisables). | Must | S |
| US-FIN-05 | Budgets mensuels par catégorie, avec alerte de dépassement (80 % et 100 %). | Should | M |
| US-FIN-06 | Dépenses récurrentes et abonnements, avec un rappel de renouvellement. | Should | M |
| US-FIN-07 | Statistiques et graphiques (par catégorie, par mois). | Should | M |
| US-FIN-08 | Rapport mensuel (écran et export PDF ou CSV). | Could | M |
| US-FIN-09 | Suivi des factures à payer (statut payé ou non, échéance, rappel). | Should | S |
| US-FIN-10 | La carte Home « Résumé des dépenses » remplace la carte « Montants du mois » (DSH-06). | Must | S |

Critères clés : montants en unités mineures, sans flottant ; multi-devise sans conversion automatique au départ ; graphiques accessibles (alternative textuelle et tableau).

## Epic SHP — Shopping
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-SHP-01 | Listes de courses (éléments cochables, quantités). | Must | M |
| US-SHP-02 | Liste d'envies et achats futurs (avec un prix cible). | Should | S |
| US-SHP-03 | Fiche Achat ou Produit (marque, modèle, prix, lieu, date), liée à la facture, à la dépense et à la garantie. La garantie migre de l'attribut Document vers l'entité Achat. | Must | M |
| US-SHP-04 | Historique des achats et des prix payés par produit. | Should | S |
| US-SHP-05 | Suivi des retours (date limite de rétractation ou de retour, rappel). | Should | S |
| US-SHP-06 | Comparaison des prix (saisie manuelle de plusieurs prix et magasins). | Could | M |
| US-SHP-07 | Alertes de prix. **Risque** : nécessite des sources de prix externes (API marchandes, scraping interdit). | Won't (à réévaluer) | XL |

## Epic TSK — Tasks
| ID | Story | Priorité | Est. |
|---|---|---|---|
| US-TSK-01 | Créer une tâche (titre, échéance, priorité), avec des listes personnalisées. | Must | M |
| US-TSK-02 | Sous-tâches et progression (x/y). | Should | S |
| US-TSK-03 | Tâches récurrentes (réutilise le moteur de récurrence REM et CAL). | Should | S |
| US-TSK-04 | Notifications d'échéance : un ou plusieurs **Rappels** rattachés à la tâche via le lien générique type + id (type TASK), sans changement de structure du schéma (TEC-05, REM-06). | Must | S |
| US-TSK-05 | Lien vers un événement ou un document. | Must | XS |
| US-TSK-06 | Les tâches en retard rejoignent la carte Home « À traiter » (DSH-04). | Must | XS |

**Décision (Q12, 2026-12-18)** : Tâche et Rappel restent **deux notions distinctes**. Un **Rappel** est une notification datée, rattachée à n'importe quel élément (document, événement, note, puis tâche) ; une **Tâche** est un élément à accomplir, optionnellement daté, qui peut porter un ou plusieurs rappels. Le lien générique Rappel → élément (type + id) existe dans le schéma Room depuis le MVP (TEC-05) : l'ajout du type TASK ne demande aucune migration de structure. Critère UX : dans Planning et dans la carte « À traiter », chaque élément affiche son type (« Tâche », « Rappel ») en texte et par une icône ; marquer une tâche « Faite » annule ses rappels futurs.

## Epic FAM — Family : déplacée en Phase 4
Les stories FAM-01 à FAM-05 sont déplacées dans le document 30 (Q9 décidée) : Family nécessite compte, backend et synchronisation, livrés en Phase 4. La Phase 3 ne contient plus aucune story FAM.

## Évolutions transverses de Phase 3 (Could)
- **Import en lecture seule du calendrier du téléphone** (Q7 décidée) : affichage dans Planning des événements du calendrier système (CalendarProvider), distingués des événements AZYVENIA, sans modification ni écriture vers le calendrier système. Permission READ_CALENDAR demandée au moment de l'activation, avec explication ; refus sans blocage. Calendriers à importer choisis par l'utilisateur. Pas de synchronisation bidirectionnelle.
- Rappels géolocalisés.
- Widgets d'écran d'accueil (Jetpack Glance) : prochains RDV, capture rapide.
- Personnalisation de Home (ordre et masquage des cartes).

## Dépendances
- FIN-03 et SHP-03 s'appuient sur TEC-06 (liens) : aucun changement de schéma de liens.
- SHP-03 implique une migration des garanties Document vers Achat (migration Room testée).
- TSK-04 réutilise le lien générique Rappel → élément de TEC-05 (Q12) : nouvelle valeur de type, sans migration de structure.

## Risques
| Risque | Mitigation |
|---|---|
| Effet « usine à gaz » (trop de modules) | Navigation à 5 onglets maximum, capture unique, liens auto. Tests utilisateurs. |
| Données financières sensibles | Même politique de confidentialité, exclusion de l'IA par défaut. |
| Concurrence d'apps spécialisées (budget, tâches) | Miser sur l'interconnexion, pas sur la profondeur fonctionnelle. |
| Alertes de prix irréalisables légalement ou techniquement | Hors périmètre tant qu'il n'y a pas de source de données licite. |
