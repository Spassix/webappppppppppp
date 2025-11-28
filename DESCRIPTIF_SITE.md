# 📋 DESCRIPTIF COMPLET DU SITE - PISTACHIO420

## 🎯 Vue d'ensemble

**PISTACHIO420** est une boutique e-commerce complète développée en PHP avec une architecture moderne utilisant Supabase comme backend. Le site est composé de deux parties principales : une **boutique publique** accessible aux clients et un **panel d'administration** pour la gestion du contenu.

---

## 🏗️ ARCHITECTURE GÉNÉRALE

### Technologies utilisées
- **Backend** : PHP 7.4+
- **Base de données** : Supabase (PostgreSQL)
- **Stockage** : Supabase Storage (photos, vidéos)
- **Frontend** : HTML5, CSS3, JavaScript (vanilla)
- **Sécurité** : Row Level Security (RLS), Sessions PHP sécurisées

### Structure des dossiers

```
oppppp-master/
├── admin/              # Panel d'administration
├── api/                # API REST pour les requêtes
├── shop/               # Boutique publique
├── config.php          # Configuration principale
├── supabase_client.php # Client Supabase
└── router.php          # Routeur simple
```

---

## 🛍️ STRUCTURE DE LA BOUTIQUE (`/shop/`)

### 📁 Organisation

La boutique publique est située dans le dossier `shop/` et comprend :

#### Pages principales
- **`index.php`** : Page d'accueil avec hero section, sections personnalisables
- **`products.php`** : Catalogue de produits avec filtres (catégorie, farm, recherche)
- **`product.php`** : Page détail d'un produit avec variantes, avis, médias
- **`cart.php`** : Panier d'achat avec processus en 4 étapes
- **`reviews.php`** : Page d'affichage des avis clients
- **`contact.php`** : Page de contact avec liens réseaux sociaux

#### Composants (`/shop/components/`)
- **`header.php`** : En-tête avec navigation horizontale (Accueil, Produits, Avis, Réseaux, Panier)
- **`seasonal-head.php`** : Intégration des thèmes saisonniers (CSS)
- **`seasonal-scripts.php`** : Scripts JavaScript pour les effets saisonniers

#### Assets (`/shop/assets/`)
- **`css/style.css`** : Styles principaux de la boutique
- **`css/seasonal-themes.css`** : Thèmes saisonniers (Noël, Pâques, etc.)
- **`js/loading.js`** : Gestion de la page de chargement
- **`js/seasonal-effects.js`** : Effets visuels saisonniers

#### Configuration (`/shop/config.php`)
- Initialise le client Supabase avec la clé **anonyme** (publique)
- Fonctions utilitaires :
  - `getProducts()` : Récupère les produits actifs
  - `getCategories()` : Récupère les catégories activées
  - `getFarms()` : Récupère les farms activées
  - `getProduct($id)` : Récupère un produit par ID
  - `getSettings($key)` : Récupère les paramètres généraux
  - `checkMaintenance()` : Vérifie si la maintenance est activée
  - `getActiveSeasonalEvent()` : Récupère l'événement saisonnier actif

### 🎨 Fonctionnalités de la boutique

#### 1. Page d'accueil (`index.php`)
- **Hero Section** : Titre et sous-titre personnalisables depuis le panel admin
- **Sections personnalisables** : Sections cliquables avec icônes, titres et contenus
- **Image de fond** : Personnalisable depuis les paramètres
- **Événements saisonniers** : Thèmes automatiques selon les dates (Noël, Pâques, etc.)
- **Produits mis en avant** : Affichage des 6 premiers produits actifs

#### 2. Catalogue produits (`products.php`)
- **Affichage par catégories** : Produits groupés par catégorie avec en-têtes
- **Filtres** :
  - Recherche textuelle (nom, description)
  - Filtre par catégorie (si activé dans les paramètres)
  - Filtre par farm (si activé dans les paramètres)
- **Grille responsive** : 2 colonnes (mobile) → 5 colonnes (desktop)
- **Cartes produits** :
  - Image/vidéo du produit
  - Nom et description
  - Badge catégorie et farm
  - Note moyenne et nombre d'avis
  - Prix de base ou nombre d'options
  - Bouton "Voir" vers la page détail

#### 3. Page produit (`product.php`)
- **Médias multiples** : Photos et vidéos (support Cloudflare Stream)
- **Variantes** : Options de prix et quantités configurables
- **Avis clients** : Affichage des avis approuvés avec notes
- **Formulaire d'ajout au panier** : Sélection de variante et quantité
- **Informations détaillées** : Description complète, catégorie, farm

#### 4. Panier (`cart.php`)
Processus en **4 étapes** :

**Étape 1 : Panier**
- Liste des produits ajoutés
- Modification des quantités
- Suppression d'articles
- Application de codes promo (si activé)
- Calcul du sous-total et réduction

**Étape 2 : Service**
- Choix du service de livraison (Livraison, Meetup, Envoi postal)
- Sélection des créneaux horaires (selon le service)
- Affichage des frais de service

**Étape 3 : Informations client**
- Formulaire : Prénom, Nom, Téléphone
- Adresse (si service ≠ Meetup)
- Complément d'adresse
- Choix du moyen de paiement

**Étape 4 : Récapitulatif**
- Affichage complet de la commande
- Boutons d'envoi via réseaux sociaux (WhatsApp, Telegram, etc.)
- Copie de la commande dans le presse-papiers

#### 5. Avis clients (`reviews.php`)
- Affichage de tous les avis approuvés
- Formulaire de soumission d'avis
- Filtrage par produit (optionnel)

#### 6. Contact (`contact.php`)
- Affichage des liens réseaux sociaux configurés
- Liens personnalisables depuis le panel admin

### 🎨 Thèmes saisonniers

Le site supporte des **événements saisonniers** automatiques :
- **Noël** : Thème avec effets visuels
- **Pâques** : Thème personnalisé
- **St-Valentin** : Thème romantique
- **Halloween** : Thème sombre
- **Nouvel An** : Thème festif

Les événements sont activés automatiquement selon les dates configurées dans le panel admin.

### 🔒 Sécurité boutique

- **Telegram Guard** : Protection optionnelle pour Telegram WebApp
- **Maintenance mode** : Redirection automatique vers page de maintenance
- **RLS Supabase** : Politiques de sécurité au niveau base de données
- **Clé anonyme** : Utilisation de la clé publique Supabase (lecture seule)

---

## ⚙️ STRUCTURE DU PANEL D'ADMINISTRATION (`/admin/`)

### 📁 Organisation

Le panel d'administration est situé dans le dossier `admin/` et comprend :

#### Pages principales
- **`dashboard.php`** : Tableau de bord avec statistiques et navigation rapide
- **`login.php`** : Page de connexion admin
- **`logout.php`** : Déconnexion et nettoyage de session
- **`products.php`** : Liste et gestion des produits
- **`product_form.php`** : Formulaire d'ajout/édition de produit
- **`categories.php`** : Gestion des catégories
- **`category_form.php`** : Formulaire catégorie
- **`farms.php`** : Gestion des farms
- **`farm_form.php`** : Formulaire farm
- **`orders.php`** : Gestion des commandes
- **`settings.php`** : Paramètres généraux
- **`colors.php`** : Personnalisation des couleurs
- **`cart_settings.php`** : Configuration du panier
- **`promos.php`** : Gestion des codes promo
- **`admin_reviews.php`** : Modération des avis
- **`events.php`** : Gestion des événements saisonniers
- **`socials.php`** : Gestion des réseaux sociaux
- **`maintenance.php`** : Activation/désactivation de la maintenance
- **`upload.php`** : Upload de fichiers vers Supabase Storage

#### Composants (`/admin/components/`)
- **`header.php`** : En-tête du panel
- **`sidebar.php`** : Menu latéral avec navigation
- **`footer.php`** : Pied de page
- **`layout.php`** : Layout principal

#### Configuration (`/admin/config.php`)
- **Sécurité des sessions** :
  - Cookies HttpOnly, Secure, SameSite
  - Régénération périodique de l'ID de session
  - Vérification d'authentification (`checkAuth()`)
- **Clé Supabase** : Utilisation de la clé **SERVICE** (accès complet)
- **Fonction de déconnexion** : Nettoyage complet de la session

### 🎛️ Fonctionnalités du panel admin

#### 1. Dashboard (`dashboard.php`)
- **Statistiques** :
  - Nombre de produits actifs
  - Nombre de catégories
  - Nombre de farms
  - Nombre de commandes
  - Commandes en attente
- **Navigation rapide** : Cartes cliquables vers les sections principales

#### 2. Gestion des produits (`products.php`, `product_form.php`)
- **Liste des produits** :
  - Vue tableau (desktop) et cartes (mobile)
  - Filtres : recherche, catégorie, farm
  - Tri par catégorie et farm
  - Actions : Modifier, Supprimer
- **Formulaire produit** :
  - Informations de base : nom, description
  - Catégorie et farm (sélection)
  - Médias : photos, vidéos (upload Supabase Storage)
  - Variantes : prix et quantités (JSON)
  - Statut actif/inactif
  - Support Cloudflare Stream pour vidéos

#### 3. Gestion des catégories (`categories.php`, `category_form.php`)
- **Liste des catégories** : Nom, icône, statut activé/désactivé
- **Formulaire** :
  - Nom de la catégorie
  - Icône (emoji ou URL d'image)
  - Ordre de tri (`sort_order`)
  - Statut activé/désactivé

#### 4. Gestion des farms (`farms.php`, `farm_form.php`)
- **Liste des farms** : Nom, description, statut
- **Formulaire** :
  - Nom de la farm
  - Description
  - Ordre de tri (`sort_order`)
  - Statut activé/désactivé

#### 5. Gestion des commandes (`orders.php`)
- **Liste des commandes** : Date, client, produits, total, statut
- **Actions** : Changer le statut (pending, processing, completed, cancelled)
- **Filtres** : Par statut

#### 6. Paramètres généraux (`settings.php`)
- **Hero Section** : Titre et sous-titre de la page d'accueil
- **Sections personnalisables** : Création de sections avec icônes et contenus
- **Image de fond** : URL de l'image de fond
- **Menus** : Activation/désactivation des menus catégorie et farm

#### 7. Personnalisation des couleurs (`colors.php`)
- Configuration des couleurs du thème
- Personnalisation par section (header, footer, boutons, etc.)

#### 8. Configuration du panier (`cart_settings.php`)
- **Services de livraison** :
  - Nom, label, description
  - Frais de service
  - Créneaux horaires personnalisables
  - Statut activé/désactivé
- **Moyens de paiement** : Liste des options de paiement
- **Codes promo** : Activation/désactivation
- **Message d'alerte** : Message personnalisable affiché dans le panier
- **Liens de contact** : Configuration des liens pour l'envoi de commandes

#### 9. Codes promo (`promos.php`)
- **Création de codes promo** :
  - Code (ex: "PROMO10")
  - Type : Pourcentage ou montant fixe
  - Valeur de réduction
  - Montant minimum d'achat
  - Date de début et fin
  - Nombre d'utilisations maximum
  - Statut activé/désactivé

#### 10. Modération des avis (`admin_reviews.php`)
- **Liste des avis** : Auteur, produit, note, commentaire, date
- **Actions** :
  - Approuver/Refuser un avis
  - Supprimer un avis
- **Filtres** : Par statut (approuvé/en attente)

#### 11. Événements saisonniers (`events.php`)
- **Création d'événements** :
  - Nom (Noël, Pâques, etc.)
  - Date de début et fin
  - Statut activé/désactivé
- **Activation automatique** selon les dates

#### 12. Réseaux sociaux (`socials.php`)
- **Gestion des liens** :
  - Nom (Facebook, Instagram, etc.)
  - URL
  - Icône
  - Ordre d'affichage
  - Statut activé/désactivé

#### 13. Maintenance (`maintenance.php`)
- **Activation/désactivation** du mode maintenance
- **Message personnalisable** affiché aux visiteurs
- Redirection automatique de toutes les pages vers la maintenance

#### 14. Upload de fichiers (`upload.php`)
- **Upload vers Supabase Storage** :
  - Bucket `photos` (max 10 MB)
  - Bucket `videos` (max 50 MB)
- **Retour de l'URL publique** du fichier

### 🔒 Sécurité panel admin

- **Authentification** : Système de login avec hash de mot de passe
- **Sessions sécurisées** : Cookies HttpOnly, Secure, SameSite
- **Vérification d'accès** : `checkAuth()` sur toutes les pages
- **Clé SERVICE Supabase** : Accès complet à la base de données
- **Protection CSRF** : Validation des formulaires
- **Régénération de session** : Toutes les 30 minutes

### 📊 Menu latéral (`sidebar.php`)

Le menu latéral comprend :
- **Dashboard** : Vue d'ensemble
- **Produits** : Gestion des produits
- **Catégories** : Gestion des catégories
- **Farms** : Gestion des farms
- **Réseaux Sociaux** : Gestion des liens sociaux
- **Maintenance** : Mode maintenance
- **Configuration** (sous-menu) :
  - Couleurs
  - Panier
  - Codes Promo
  - Avis
  - Événements
- **Boutique** : Lien vers la boutique publique
- **Déconnexion** : Logout

---

## 🔌 API REST (`/api/`)

Le dossier `api/` contient les endpoints REST pour les requêtes AJAX :

- **`products.php`** : Récupération des produits
- **`categories.php`** : Récupération des catégories
- **`farms.php`** : Récupération des farms
- **`orders.php`** : Gestion des commandes
- **`promos.php`** : Vérification des codes promo
- **`reviews.php`** : Gestion des avis
- **`settings.php`** : Récupération des paramètres
- **`socials.php`** : Récupération des réseaux sociaux
- **`cart.php`** : Gestion du panier
- **`security.php`** : Endpoints de sécurité
- **`loading_page.php`** : Configuration de la page de chargement

---

## 🗄️ BASE DE DONNÉES (Supabase)

### Tables principales

1. **`products`** : Produits de la boutique
   - `id`, `name`, `description`, `price`, `variants` (JSONB)
   - `category_id`, `farm_id`
   - `photo_url`, `video_url`, `medias` (JSONB)
   - `active` (boolean)

2. **`categories`** : Catégories de produits
   - `id`, `name`, `icon`, `sort_order`
   - `enabled` (boolean)

3. **`farms`** : Farms/producteurs
   - `id`, `name`, `description`, `sort_order`
   - `enabled` (boolean)

4. **`orders`** : Commandes
   - `id`, `client_info` (JSONB), `items` (JSONB)
   - `total`, `status`, `created_at`

5. **`reviews`** : Avis clients
   - `id`, `product_id`, `author`, `rating`, `comment`
   - `approved` (boolean), `created_at`

6. **`settings`** : Paramètres généraux
   - `key`, `value` (JSONB)

7. **`promos`** : Codes promo
   - `code`, `type`, `value`, `min_amount`
   - `start_date`, `end_date`, `max_uses`
   - `enabled` (boolean)

8. **`season_events`** : Événements saisonniers
   - `name`, `start_date`, `end_date`
   - `enabled` (boolean)

9. **`socials`** : Réseaux sociaux
   - `name`, `url`, `icon`, `sort_order`
   - `enabled` (boolean)

10. **`maintenance`** : Mode maintenance
    - `enabled` (boolean), `message`

11. **`admins`** : Comptes administrateurs
    - `username`, `password_hash`, `active`

### Row Level Security (RLS)

- **Politiques publiques** : Lecture des produits actifs, catégories activées, etc.
- **Politiques admin** : Accès complet avec la clé SERVICE
- **Politiques d'écriture** : Création d'avis (publique), commandes (publique)

---

## 🎨 SYSTÈME DE THÈMES SAISONNIERS

### Fonctionnement

1. **Détection automatique** : Le système vérifie les événements saisonniers actifs selon les dates
2. **Application du thème** : Classes CSS et scripts JavaScript sont ajoutés dynamiquement
3. **Effets visuels** : Animations, couleurs, particules selon l'événement

### Fichiers concernés

- `shop/assets/css/seasonal-themes.css` : Styles saisonniers
- `shop/assets/js/seasonal-effects.js` : Effets JavaScript
- `shop/components/seasonal-head.php` : Injection des styles
- `shop/components/seasonal-scripts.php` : Injection des scripts

---

## 🔐 SÉCURITÉ

### Mesures de sécurité

1. **Sessions PHP** :
   - Cookies HttpOnly, Secure, SameSite
   - Régénération périodique de l'ID
   - Timeout automatique

2. **Supabase RLS** :
   - Politiques de lecture publique pour la boutique
   - Politiques d'écriture restreintes
   - Accès admin complet avec clé SERVICE

3. **Telegram Guard** :
   - Protection optionnelle pour Telegram WebApp
   - Bypass en développement (`TELEGRAM_BYPASS`)

4. **Validation des données** :
   - Échappement HTML (`htmlspecialchars()`)
   - Validation des types de fichiers uploadés
   - Vérification des permissions

---

## 📱 RESPONSIVE DESIGN

### Breakpoints

- **Mobile** : < 640px
- **Tablette** : 640px - 1024px
- **Desktop** : > 1024px

### Adaptations

- **Navigation** : Menu hamburger sur mobile (panel admin)
- **Grilles produits** : 2 colonnes (mobile) → 5 colonnes (desktop)
- **Formulaires** : Layout adaptatif
- **Cartes** : Affichage optimisé selon la taille d'écran

---

## 🚀 FONCTIONNALITÉS AVANCÉES

### 1. Système de variantes produits
- Support de multiples variantes avec prix différents
- Quantités configurables par variante
- Affichage dynamique dans le panier

### 2. Codes promo
- Réduction en pourcentage ou montant fixe
- Montant minimum d'achat
- Limite d'utilisations
- Dates de validité

### 3. Avis clients
- Système de notation (1-5 étoiles)
- Modération admin
- Affichage de la moyenne sur les produits

### 4. Événements saisonniers
- Activation automatique selon dates
- Thèmes visuels personnalisés
- Effets JavaScript dynamiques

### 5. Maintenance mode
- Activation/désactivation en un clic
- Message personnalisable
- Redirection automatique

---

## 📝 CONFIGURATION

### Fichiers de configuration

1. **`config.php`** (racine) :
   - Clés Supabase (URL, ANON_KEY, SERVICE_KEY)
   - Configuration générale
   - Telegram Guard

2. **`shop/config.php`** :
   - Fonctions utilitaires boutique
   - Client Supabase (clé anonyme)

3. **`admin/config.php`** :
   - Sécurité sessions
   - Authentification admin
   - Client Supabase (clé service)

### Variables d'environnement (`.env`)

```env
SUPABASE_URL=https://votre-projet.supabase.co
SUPABASE_ANON_KEY=votre_cle_anon
SUPABASE_SERVICE_KEY=votre_cle_service
```

---

## 🎯 FLUX DE DONNÉES

### Boutique → Supabase
1. Requêtes avec clé **ANON** (lecture seule)
2. RLS vérifie les permissions
3. Retour des données publiques uniquement

### Panel Admin → Supabase
1. Authentification admin requise
2. Requêtes avec clé **SERVICE** (accès complet)
3. CRUD complet sur toutes les tables

### Upload de fichiers
1. Upload vers Supabase Storage
2. Retour de l'URL publique
3. Stockage dans les champs `photo_url`, `video_url`

---

## 📊 STATISTIQUES ET MÉTRIQUES

Le dashboard admin affiche :
- Nombre de produits actifs
- Nombre de catégories
- Nombre de farms
- Nombre total de commandes
- Commandes en attente

---

## 🔧 MAINTENANCE ET DÉPANNAGE

### Problèmes courants

1. **RLS bloque l'accès** → Exécuter `fix_rls_boutique.sql`
2. **Colonne `sort_order` manquante** → Exécuter `add_sort_order_to_farms.sql`
3. **Maintenance ne s'affiche pas** → Vérifier RLS et `enabled = true`
4. **Produits n'apparaissent pas** → Vérifier `active = true` et RLS

---

## 📚 DOCUMENTATION COMPLÉMENTAIRE

- **`README.md`** : Guide d'installation rapide
- **`README_SUPABASE.md`** : Guide complet Supabase
- **`README_CONFIGURATION.md`** : Configuration détaillée

---

**Dernière mise à jour** : 2024

