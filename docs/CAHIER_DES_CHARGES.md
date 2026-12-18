# Cahier des charges — ParcoursScolaires

**Plateforme de gestion de la scolarité**

| Élément | Valeur |
|---|---|
| Projet | ParcoursScolaires |
| Version du document | 1.0 |
| Date | 27 novembre 2026 |
| Auteur | OKOMBI Fortune |
| Statut | Proposition — à valider |

---

## Sommaire

1. Présentation du projet
2. Contexte et objectifs
3. Périmètre
4. Acteurs et rôles
5. Existant : modules déjà réalisés
6. **Nouveau module : Établissement**
7. **Nouveau module : Paiement**
8. **Nouveau module : Cours (supports PDF)**
9. Exigences non fonctionnelles
10. Architecture technique
11. Modèle de données (évolutions)
12. API mobile
13. Planning prévisionnel
14. Critères de recette
15. Glossaire

---

## 1. Présentation du projet

**ParcoursScolaires** est une application web (et une API pour les applications mobiles) qui sert à gérer la vie scolaire d'un établissement : inscriptions, classes, emplois du temps, évaluations, notes, absences, bulletins et suivi du parcours de chaque élève.

Elle met en relation quatre profils d'utilisateurs : **l'administration**, **les enseignants**, **les élèves** et **les parents**.

Cette version du cahier des charges décrit ce qui existe déjà et ajoute trois modules :

- **Établissement** : plusieurs écoles gérées dans une même plateforme ;
- **Paiement** : frais de scolarité, échéanciers, encaissements et reçus ;
- **Cours** : les enseignants déposent leurs supports de cours en PDF pour leurs classes.

## 2. Contexte et objectifs

### 2.1 Contexte

Dans beaucoup d'établissements, le suivi des élèves se fait encore sur papier ou sur des tableurs séparés. Les informations sont dispersées, les bulletins prennent du temps à produire et les parents ont peu de visibilité sur la scolarité de leurs enfants.

### 2.2 Objectifs généraux

- Centraliser toutes les données scolaires dans un seul outil.
- Réduire le temps de travail administratif (bulletins, listes, attestations générés automatiquement).
- Donner aux parents et aux élèves un accès en temps réel aux notes, absences, bulletins et emplois du temps.
- Garder une trace du **parcours scolaire** complet de chaque élève, année après année.

### 2.3 Objectifs des nouveaux modules

| Module | Objectif |
|---|---|
| Établissement | Permettre à un groupe scolaire ou à un promoteur de gérer plusieurs écoles, chacune avec ses propres données, sans mélange. |
| Paiement | Suivre ce que chaque élève doit et ce qu'il a payé, éditer des reçus et relancer les retards. |
| Cours | Mettre à disposition des élèves les supports de cours, accessibles à tout moment, même en cas d'absence. |

## 3. Périmètre

### 3.1 Inclus

- Application web (back-office administration + espaces enseignant, élève, parent).
- API REST sécurisée (Laravel Sanctum) pour une application mobile.
- Exports PDF et Excel.
- Notifications dans l'application et par e-mail.
- Les trois nouveaux modules décrits aux sections 6, 7 et 8.

### 3.2 Exclus (pour cette version)

- Comptabilité générale de l'établissement (salaires, fournisseurs, bilan).
- Visioconférence et classe virtuelle.
- Dépôt de devoirs par les élèves (prévu pour une version ultérieure).
- Paiement en ligne par carte bancaire (voir 7.6, phase 2).

## 4. Acteurs et rôles

La gestion des droits repose sur le package **spatie/laravel-permission**.

| Rôle | Statut | Description |
|---|---|---|
| `super_admin` | **Nouveau** | Gère la plateforme et tous les établissements. Crée les établissements et leurs administrateurs. |
| `administrateur` | Existant (modifié) | Gère **un** établissement : élèves, classes, enseignants, inscriptions, bulletins… Ne voit que les données de son établissement. |
| `comptable` | **Nouveau** | Gère les frais, les encaissements, les reçus et les relances de son établissement. N'accède pas aux notes. |
| `enseignant` | Existant (étendu) | Gère ses évaluations, notes et absences. **Nouveau :** dépose ses cours PDF. |
| `eleve` | Existant (étendu) | Consulte ses notes, absences, bulletins, emploi du temps et parcours. **Nouveau :** consulte et télécharge ses cours. |
| `parent` | Existant (étendu) | Suit ses enfants. **Nouveau :** voit la situation financière et les reçus, et peut consulter les cours de ses enfants. |

## 5. Existant : modules déjà réalisés

| # | Module | Fonctionnalités principales |
|---|---|---|
| 5.1 | Authentification | Connexion (web et API), connexion admin dédiée, vérification d'e-mail, mot de passe oublié, activation/désactivation des comptes, dernière connexion. |
| 5.2 | Utilisateurs | Création, modification, suppression, photo de profil, export, renvoi de vérification. |
| 5.3 | Années scolaires | Création, activation/désactivation (une seule année active). |
| 5.4 | Classes | Gestion des classes (niveau, série, capacité), liste des élèves, emplois du temps, duplication, exports PDF/Excel. |
| 5.5 | Matières | Gestion des matières (code, coefficient), duplication, export. |
| 5.6 | Classe ↔ Matières | Affectation des matières aux classes avec coefficient propre. |
| 5.7 | Enseignants | Fiche enseignant, affectation enseignant ↔ matière ↔ classe, exports CSV/PDF. |
| 5.8 | Élèves | Fiche élève (matricule, photo…), compte utilisateur, réinitialisation du mot de passe, relevé de notes, certificat de scolarité, calendrier des absences, parcours, exports. |
| 5.9 | Parents | Fiche parent, liaison parent ↔ élèves, exports. |
| 5.10 | Inscriptions / Réinscriptions | Inscription dans une classe pour une année, contrôle d'éligibilité, gestion des redoublants. |
| 5.11 | Évaluations | Devoirs, examens… par classe, matière et période, avec barème et coefficient ; évaluations à venir ou passées ; statistiques. |
| 5.12 | Notes | Saisie unitaire et saisie rapide par évaluation, import/export Excel, consultation par classe ou par élève. |
| 5.13 | Absences | Saisie, justification, durée, présence rapide par classe, statistiques, calendrier, impression. |
| 5.14 | Emploi du temps | Par classe et par enseignant, export PDF, impression. |
| 5.15 | Bulletins | Génération par période, moyenne, rang, moyenne de classe, appréciation, statut, impression. |
| 5.16 | Tableau d'honneur | Classement des meilleurs élèves, impression. |
| 5.17 | Messages / Notifications | Messagerie interne et notifications (web et API). |
| 5.18 | Tableaux de bord | Un tableau de bord par rôle, avec statistiques. |
| 5.19 | Recherche | Recherche globale. |

---

## 6. Nouveau module : ÉTABLISSEMENT

### 6.1 Objectif

Rendre la plateforme **multi-établissements** : une seule installation sert plusieurs écoles, et chaque école ne voit que ses propres données.

### 6.2 Fonctionnalités

| Réf. | Fonctionnalité | Acteur | Priorité |
|---|---|---|---|
| ETB-01 | Créer, modifier, désactiver un établissement | super_admin | Haute |
| ETB-02 | Renseigner l'identité de l'établissement : nom, sigle, type (primaire, collège, lycée, complexe), adresse, ville, téléphone, e-mail, site web, devise, numéro d'autorisation | super_admin, administrateur | Haute |
| ETB-03 | Télécharger le logo et le cachet/signature du chef d'établissement | administrateur | Haute |
| ETB-04 | Utiliser automatiquement le logo, le nom et le cachet dans tous les documents PDF (bulletins, certificats, reçus, listes) | Système | Haute |
| ETB-05 | Créer les comptes administrateurs et comptables d'un établissement | super_admin | Haute |
| ETB-06 | Cloisonner les données : un utilisateur ne voit que les élèves, classes, enseignants, notes, paiements et cours de son établissement | Système | **Critique** |
| ETB-07 | Paramétrer l'établissement : système de périodes (trimestres ou semestres), note maximale, seuil de passage, préfixe des matricules | administrateur | Moyenne |
| ETB-08 | Voir un tableau de bord consolidé de tous les établissements (effectifs, taux de réussite, encaissements) | super_admin | Moyenne |
| ETB-09 | Permettre à un enseignant de travailler dans plusieurs établissements | super_admin | Basse |

### 6.3 Règles de gestion

- **RG-ETB-1** : chaque année scolaire, classe, matière, élève, enseignant, parent, frais, paiement et cours appartient à **un seul** établissement.
- **RG-ETB-2** : le matricule d'un élève est unique **au sein de son établissement**.
- **RG-ETB-3** : un établissement désactivé bloque la connexion de ses utilisateurs mais **conserve toutes ses données**.
- **RG-ETB-4** : on ne peut pas supprimer un établissement qui contient des élèves ; on peut seulement le désactiver.
- **RG-ETB-5** : chaque établissement a sa propre année scolaire active.

### 6.4 Mise en œuvre technique

- Nouvelle table `etablissements`.
- Ajout d'une colonne `etablissement_id` sur les tables principales : `users`, `annee_scolaires`, `classes`, `matieres`, `eleves`, `enseignants`, `parent_eleves`.
- Un *trait* Eloquent `AppartientAEtablissement` qui ajoute un **Global Scope** filtrant automatiquement par l'établissement de l'utilisateur connecté (sauf pour le super_admin).
- Un middleware qui vérifie que l'établissement de l'utilisateur est actif.
- **Reprise de l'existant** : une migration crée un établissement par défaut et y rattache toutes les données actuelles, pour ne rien casser.

---

## 7. Nouveau module : PAIEMENT

### 7.1 Objectif

Gérer tout le cycle financier d'un élève : ce qu'il doit, ce qu'il a payé, ce qu'il reste à payer, avec reçu pour chaque versement.

### 7.2 Fonctionnalités

| Réf. | Fonctionnalité | Acteur | Priorité |
|---|---|---|---|
| PAY-01 | Créer des **types de frais** : inscription, scolarité, examen, tenue, cantine, transport, assurance, autre | administrateur, comptable | Haute |
| PAY-02 | Définir une **grille tarifaire** : montant de chaque frais par niveau ou par classe, pour une année scolaire | administrateur, comptable | Haute |
| PAY-03 | Définir un **échéancier** : découper un frais en tranches avec date limite (ex. 3 tranches : octobre, janvier, avril) | comptable | Haute |
| PAY-04 | Générer automatiquement les frais dus d'un élève lors de son inscription ou réinscription | Système | Haute |
| PAY-05 | Appliquer une **réduction ou exonération** (fratrie, enfant du personnel, bourse) avec motif | administrateur | Moyenne |
| PAY-06 | **Enregistrer un paiement** : élève, frais concerné, montant, date, mode (espèces, Mobile Money, virement, chèque), référence de transaction | comptable | Haute |
| PAY-07 | Accepter les paiements partiels ; un versement peut couvrir plusieurs tranches | Système | Haute |
| PAY-08 | Générer un **reçu PDF numéroté** (logo, cachet, montant en chiffres et en lettres, reste à payer) | Système | Haute |
| PAY-09 | **Annuler** un paiement erroné, avec motif obligatoire ; le paiement reste visible avec la mention « annulé » | administrateur | Haute |
| PAY-10 | Voir la **situation financière** d'un élève : total dû, total payé, reste, historique | comptable, parent, élève | Haute |
| PAY-11 | Lister les **élèves en retard** de paiement, par classe, avec montant et nombre de jours de retard | comptable | Haute |
| PAY-12 | Envoyer des **relances** (notification + e-mail) aux parents, manuellement ou automatiquement X jours après l'échéance | comptable, Système | Moyenne |
| PAY-13 | **Journal de caisse** : encaissements par jour, par période, par mode de paiement, par caissier | comptable | Haute |
| PAY-14 | Tableau de bord financier : montant attendu, encaissé, restant, taux de recouvrement par classe | administrateur, comptable | Moyenne |
| PAY-15 | Exporter les paiements en Excel et PDF | comptable | Moyenne |
| PAY-16 | Option : bloquer l'accès au bulletin ou à la réinscription si le solde n'est pas réglé (paramétrable par établissement) | administrateur | Basse |

### 7.3 Règles de gestion

- **RG-PAY-1** : un montant payé doit être strictement positif et ne peut pas dépasser le reste dû, sauf si l'avance est explicitement autorisée.
- **RG-PAY-2** : le numéro de reçu est **unique, continu et non modifiable** par établissement et par année (ex. `REC-2026-000154`).
- **RG-PAY-3** : un paiement **n'est jamais supprimé**, seulement annulé (traçabilité comptable).
- **RG-PAY-4** : chaque création ou annulation de paiement enregistre l'utilisateur qui l'a fait, la date et l'heure.
- **RG-PAY-5** : les montants sont stockés en **entiers** (en FCFA, pas de centimes) pour éviter les erreurs d'arrondi. La devise est un paramètre de l'établissement.
- **RG-PAY-6** : un versement est affecté en priorité à la tranche la plus ancienne non soldée.
- **RG-PAY-7** : une tranche est « en retard » si sa date limite est dépassée et qu'elle n'est pas entièrement payée.

### 7.4 Statuts

- **Tranche / frais dû** : `à payer` → `partiellement payé` → `payé` (ou `exonéré`).
- **Paiement** : `validé` ou `annulé`.

### 7.5 Tables à créer

| Table | Rôle |
|---|---|
| `types_frais` | Catalogue des frais (inscription, scolarité…) |
| `grilles_tarifaires` | Montant d'un type de frais pour un niveau/classe et une année |
| `echeances` | Tranches d'une grille (libellé, montant, date limite) |
| `frais_eleves` | Ce que doit un élève précis (montant, réduction, montant net, statut) |
| `paiements` | Chaque versement (montant, mode, référence, n° de reçu, caissier, statut) |
| `paiement_affectations` | Répartition d'un versement sur les tranches |

### 7.6 Évolution prévue (phase 2)

Paiement en ligne par le parent via **Mobile Money** ou carte, grâce à un agrégateur de paiement. Le paiement est confirmé automatiquement par *webhook* et le reçu est envoyé au parent. Cette phase demande de choisir un prestataire et de signer un contrat avec lui ; elle est donc séparée.

---

## 8. Nouveau module : COURS (supports PDF)

### 8.1 Objectif

Permettre à chaque enseignant de déposer ses supports de cours en PDF, classés par matière et par chapitre, pour les classes où il enseigne. Les élèves et leurs parents les consultent et les téléchargent.

### 8.2 Fonctionnalités

| Réf. | Fonctionnalité | Acteur | Priorité |
|---|---|---|---|
| CRS-01 | **Déposer un cours** : titre, description, matière, classe(s), chapitre ou séquence, période, fichier PDF | enseignant | Haute |
| CRS-02 | Ne proposer à l'enseignant **que les classes et matières qui lui sont affectées** (table `enseignant_matiere_classe`) | Système | **Critique** |
| CRS-03 | Enregistrer un cours en **brouillon** ou le **publier** tout de suite, ou programmer une date de publication | enseignant | Moyenne |
| CRS-04 | Modifier, remplacer le fichier, dépublier ou supprimer ses propres cours | enseignant | Haute |
| CRS-05 | Organiser les cours par **chapitre** et définir leur ordre | enseignant | Moyenne |
| CRS-06 | **Notifier** les élèves de la classe (et leurs parents si l'option est active) quand un cours est publié | Système | Moyenne |
| CRS-07 | L'élève voit la liste des cours de **sa classe**, filtrable par matière, chapitre et période | eleve | Haute |
| CRS-08 | **Lire le PDF dans le navigateur** (visionneuse intégrée) et le télécharger | eleve, parent | Haute |
| CRS-09 | Le parent voit les cours de chacun de ses enfants | parent | Basse |
| CRS-10 | Compter les **consultations et téléchargements** ; l'enseignant voit qui a ouvert le cours | enseignant | Basse |
| CRS-11 | L'administrateur voit tous les cours de l'établissement et peut en masquer un (contenu inapproprié, erreur) | administrateur | Moyenne |
| CRS-12 | Rechercher un cours par mot-clé (titre, description) | tous | Basse |
| CRS-13 | Accès aux cours depuis l'application mobile (API) | eleve, parent | Moyenne |

### 8.3 Règles de gestion

- **RG-CRS-1** : seuls les fichiers **PDF** sont acceptés. Le contrôle porte sur le vrai type du fichier (type MIME), pas seulement sur l'extension.
- **RG-CRS-2** : taille maximale **20 Mo** par fichier (paramétrable).
- **RG-CRS-3** : les fichiers sont stockés dans un **espace privé** (`storage/app/private/cours/{etablissement}/{annee}/...`), jamais dans `public/`. Ils ne sont servis que par un contrôleur qui vérifie les droits.
- **RG-CRS-4** : un élève n'a accès qu'aux cours **publiés** de la classe où il est inscrit pour l'année en cours.
- **RG-CRS-5** : un enseignant ne peut modifier ou supprimer que **ses propres** cours.
- **RG-CRS-6** : un cours est rattaché à une année scolaire ; les cours des années passées restent consultables en lecture seule par l'enseignant et l'administration.
- **RG-CRS-7** : le nom du fichier est renommé côté serveur (identifiant unique) pour éviter les conflits et les noms dangereux ; le nom d'origine est conservé pour le téléchargement.
- **RG-CRS-8** : un enseignant peut **dupliquer** un cours vers une autre de ses classes ou vers l'année suivante.

### 8.4 Tables à créer

| Table | Champs principaux |
|---|---|
| `chapitres` | id, matiere_id, classe_id, enseignant_id, titre, ordre |
| `cours` | id, etablissement_id, enseignant_id, matiere_id, annee_scolaire_id, chapitre_id (nullable), titre, description, periode, fichier_chemin, fichier_nom_original, fichier_taille, statut (`brouillon` / `publié` / `masqué`), publie_le, nb_telechargements |
| `cours_classe` | cours_id, classe_id (un cours peut servir à plusieurs classes du même niveau) |
| `cours_consultations` | cours_id, user_id, type (`vue` / `telechargement`), date |

### 8.5 Parcours utilisateur (enseignant)

1. L'enseignant ouvre **Mes cours → Nouveau cours**.
2. Il choisit la matière, puis la ou les classes (la liste est filtrée selon ses affectations).
3. Il saisit le titre, choisit ou crée un chapitre et joint le PDF.
4. Il clique sur **Publier** ou **Enregistrer en brouillon**.
5. Les élèves de la classe reçoivent une notification « Nouveau cours en Mathématiques : Les fonctions affines ».

---

## 9. Exigences non fonctionnelles

### 9.1 Sécurité

- Mots de passe hachés (bcrypt), jetons API Sanctum.
- Contrôle d'accès par rôles et permissions (Spatie) **plus** cloisonnement par établissement (Global Scope).
- Protection CSRF, XSS et injection SQL (mécanismes natifs de Laravel : Eloquent, Blade).
- Validation stricte de tous les fichiers téléversés (type, taille).
- Limitation du nombre de tentatives de connexion.
- Journal des actions sensibles : paiements, annulations, suppressions, changements de rôle.
- HTTPS obligatoire en production.

### 9.2 Performance

- Pages principales affichées en moins de 2 secondes avec 2 000 élèves par établissement.
- Pagination de toutes les listes.
- Génération d'un bulletin ou d'un reçu PDF en moins de 3 secondes ; traitements de masse (bulletins d'une classe, relances) exécutés dans des files d'attente (*queues*).

### 9.3 Ergonomie

- Interface entièrement en français.
- Interface adaptée au mobile (Tailwind CSS).
- Montants affichés avec séparateur de milliers (ex. `150 000 FCFA`).

### 9.4 Disponibilité et sauvegarde

- Sauvegarde quotidienne automatique de la base de données et du dossier des fichiers (cours, logos, photos).
- Conservation des sauvegardes pendant 30 jours.

### 9.5 Données personnelles

- Les données des élèves (mineurs) ne sont accessibles qu'aux personnes autorisées.
- Un parent ne voit que ses propres enfants.
- Les données financières ne sont visibles que par l'administration, le comptable et la famille concernée.

## 10. Architecture technique

| Couche | Technologie |
|---|---|
| Langage | PHP 8.1+ |
| Framework | Laravel 10 |
| Base de données | MySQL |
| Front-end | Blade, Tailwind CSS, Vite |
| Back-office complémentaire | Filament 3 |
| Authentification | Laravel UI / Breeze (web), Sanctum (API) |
| Rôles et permissions | spatie/laravel-permission |
| PDF | barryvdh/laravel-dompdf |
| Excel | maatwebsite/excel |
| Stockage des fichiers | Laravel Storage (disque `local` privé ; compatible S3 si besoin) |
| E-mails | SMTP |

**Organisation du code des nouveaux modules** (dans la continuité de l'existant) :

```
app/Models/            Etablissement, TypeFrais, GrilleTarifaire, Echeance,
                       FraisEleve, Paiement, Chapitre, Cours
app/Models/Concerns/   AppartientAEtablissement (trait + Global Scope)
app/Http/Controllers/
  SuperAdmin/          EtablissementController
  Admin/               EtablissementParametreController, CoursAdminController
  Comptable/           TypeFraisController, GrilleTarifaireController,
                       PaiementController, RelanceController, CaisseController
  Enseignant/          CoursController, ChapitreController
  Eleve/               CoursController
  Parent/              PaiementController, CoursController
  Api/...              équivalents pour le mobile
app/Services/          PaiementService (affectation, numérotation des reçus),
                       CoursStorageService
app/Policies/          CoursPolicy, PaiementPolicy, EtablissementPolicy
resources/views/       superadmin/, comptable/, enseignant/cours/, eleve/cours/, ...
```

## 11. Modèle de données (évolutions)

```
etablissements 1──n users
etablissements 1──n annee_scolaires 1──n classes
etablissements 1──n eleves / enseignants / parent_eleves / matieres

types_frais 1──n grilles_tarifaires 1──n echeances
eleves 1──n frais_eleves n──1 echeances
eleves 1──n paiements 1──n paiement_affectations n──1 frais_eleves
users (comptable) 1──n paiements

enseignants 1──n cours n──n classes   (via cours_classe)
matieres 1──n chapitres 1──n cours
cours 1──n cours_consultations n──1 users
```

## 12. API mobile (nouveaux points d'accès)

Tous protégés par `auth:sanctum` et par le rôle concerné.

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| GET | `/api/etablissement` | tous | Informations de l'établissement de l'utilisateur (nom, logo…) |
| GET | `/api/eleve/cours` | eleve | Liste des cours de sa classe (filtres : matière, chapitre) |
| GET | `/api/eleve/cours/{id}/fichier` | eleve | Téléchargement sécurisé du PDF |
| GET | `/api/eleve/paiements` | eleve | Situation financière |
| GET | `/api/parent/enfants/{eleve}/paiements` | parent | Situation financière et reçus d'un enfant |
| GET | `/api/parent/paiements/{id}/recu` | parent | Reçu PDF |
| GET | `/api/parent/enfants/{eleve}/cours` | parent | Cours de l'enfant |
| GET | `/api/enseignant/cours` | enseignant | Ses cours |
| POST | `/api/enseignant/cours` | enseignant | Déposer un cours (multipart) |

## 13. Planning prévisionnel

| Phase | Contenu | Durée estimée |
|---|---|---|
| 1 | Module **Établissement** : table, trait de cloisonnement, migration des données existantes, rôle super_admin, logo et cachet dans les PDF | 2 semaines |
| 2 | Module **Cours** : dépôt, publication, consultation élève/parent, stockage sécurisé, notifications | 2 semaines |
| 3 | Module **Paiement** : frais, grilles, échéanciers, encaissement, reçus, situation élève | 3 semaines |
| 4 | Paiement (suite) : relances, journal de caisse, tableau de bord financier, exports | 1 semaine |
| 5 | API mobile des nouveaux modules | 1 semaine |
| 6 | Tests, corrections, recette, mise en production | 1 semaine |
| | **Total** | **≈ 10 semaines** |

L'établissement passe en premier parce que tous les autres modules (cours et paiements) en dépendent par la colonne `etablissement_id`.

## 14. Critères de recette

Le projet est validé quand les scénarios suivants passent :

**Établissement**
- [ ] Un administrateur de l'établissement A ne voit **aucune** donnée de l'établissement B, même en modifiant l'URL à la main (ex. `/admin/eleves/{id}` d'un élève de B → erreur 404 ou 403).
- [ ] Après la migration, toutes les données existantes sont rattachées à l'établissement par défaut et l'application fonctionne comme avant.
- [ ] Le logo et le nom de l'établissement apparaissent sur les bulletins, certificats et reçus.

**Paiement**
- [ ] Inscrire un élève génère automatiquement ses frais selon la grille de sa classe.
- [ ] Un paiement partiel met à jour correctement le reste à payer et le statut des tranches.
- [ ] Le reçu PDF affiche le bon numéro, le montant en chiffres et en lettres et le reste dû.
- [ ] Un paiement annulé n'est plus compté dans le total payé, mais reste visible dans l'historique.
- [ ] La liste des retards correspond aux tranches échues et non soldées.
- [ ] Un parent ne voit que les paiements de ses propres enfants.

**Cours**
- [ ] Un enseignant ne peut déposer un cours que pour ses classes et matières affectées.
- [ ] Un fichier non PDF, ou un PDF de plus de 20 Mo, est refusé avec un message clair.
- [ ] Un élève voit uniquement les cours publiés de sa classe ; un brouillon lui est invisible.
- [ ] L'URL de téléchargement d'un cours ne fonctionne pas pour un utilisateur non connecté, ni pour un élève d'une autre classe.
- [ ] La publication d'un cours envoie une notification aux élèves de la classe.

## 15. Glossaire

| Terme | Définition |
|---|---|
| Établissement | École (primaire, collège, lycée…) gérée dans la plateforme. |
| Année scolaire active | Année en cours, utilisée par défaut dans tous les écrans. |
| Période | Trimestre ou semestre. |
| Frais | Somme due par un élève (inscription, scolarité, cantine…). |
| Grille tarifaire | Montant d'un frais pour un niveau ou une classe et une année. |
| Échéance / Tranche | Partie d'un frais à payer avant une date limite. |
| Reçu | Justificatif PDF numéroté remis après chaque paiement. |
| Cours | Support pédagogique PDF déposé par un enseignant. |
| Chapitre | Regroupement de cours dans une matière. |
| Global Scope | Filtre Eloquent appliqué automatiquement à toutes les requêtes d'un modèle. |
| Sanctum | Système d'authentification par jeton de Laravel, utilisé par l'application mobile. |
