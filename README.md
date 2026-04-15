# Application de Profilage Parcoursup (MVC PHP)

Développement d'une application web de profilage Parcoursup en PHP 8 (architecture MVC et moteur Twig), permettant le traitement et la visualisation de données de candidature.

---

## Lancement rapide

### 1. Démarrer le serveur local
À la racine du projet, exécutez la commande suivante :
```bash
php -S localhost:8000 -t public
```

### 2. Configuration de la base de données PostgreSQL
Créez ou modifiez votre fichier `.env` à la racine (ou via `config/config.php` selon votre structure) avec les identifiants suivants :
```env
DB_HOST=127.0.0.1
DB_NAME=votre_nom_de_base
DB_USER=votre_utilisateur
DB_PASS=votre_mot_de_passe
DB_PORT=5432
```

### 3. Prérequis (Extensions PHP)
Assurez-vous que les extensions suivantes sont activées dans votre `php.ini` :
```ini
extension=curl
extension=exif
extension=pgsql
extension=pdo_pgsql
extension=openssl
extension=fileinfo
extension=gd
extension=zip
extension_dir = "./" # ou "ext" selon votre OS
```

---

## 🏗 Architecture du projet

L'application respecte rigoureusement le pattern **MVC (Modèle-Vue-Contrôleur)** pour séparer la logique métier, l'accès aux données et l'affichage.

```text
projet/
├── app/
│   ├── controllers/          # Logique applicative (ex: DossiersController.php)
│   ├── core/                 # Classes abstraites et Singleton (Controller.php, Repository.php)
│   ├── entities/             # Modèles de données purs (ex: Candidat.php, DossierCandidat.php)
│   ├── repositories/         # Requêtes SQL via PDO (ex: CandidatRepository.php)
│   ├── services/             # Logique métier découplée (ex: DossierFiltreService.php)
│   ├── trait/                # Traits PHP (ex: FormTrait.php)
│   └── views/                # Templates Twig (.html.twig)
│       ├── components/       # Fragments réutilisables (header, footer, formulaires)
│       └── pages/            # Vues complètes (dossiers.html.twig, export.html.twig)
├── bd/                       # Scripts SQL (creer.sql)
├── config/                   # Fichiers de configuration
├── public/                   # Point d'entrée web
│   ├── css/                  # Feuilles de style
│   ├── js/                   # Scripts JavaScript (carte.js, filtres.js)
│   └── *.php                 # Points d'entrée (index.php, login.php, dossiers.php...)
└── vendor/                   # Dépendances Composer
```

---

## ⚙️ Le Pattern MVC dans l'application

1. **Modèle** : Les données sont structurées dans les `Entities`. L'accès à la base de données (PostgreSQL) se fait exclusivement via les `Repositories`. Des `Services` optionnels gèrent les calculs métier complexes (filtres, import/export).
2. **Vue** : L'affichage est géré par le moteur **Twig**, sécurisant les variables et permettant l'héritage de composants (layouts).
3. **Contrôleur** : Les `Controllers` interceptent la requête HTTP, sollicitent les services/repositories, et envoient les données formatées à la Vue ou en JSON.

### Exemple de flux de données
```text
Utilisateur → public/dossiers.php
                    ↓
            DossiersController::index()
                    ↓
         DossierFiltreService (Logique de filtrage)
                    ↓
      DossierCandidatRepository (Requête SQL via PDO)
                    ↓
          Tableau d'entités DossierCandidat
                    ↓
    Vue Twig (app/views/pages/dossiers.html.twig)
                    ↓
              Rendu HTML au navigateur
```

---

## 🛠 Détail des composants techniques

### 1. Les Contrôleurs et la classe Core
Tous les contrôleurs héritent de `app/core/Controller.php`. Cette classe mère gère l'instanciation de l'environnement Twig et les redirections.

```php
// Exemple d'utilisation dans DossiersController.php
$this->view('pages/dossiers', 'Analyse des dossiers', [
    'candidats' => $listeCandidats,
    'filtres' => $filtresActifs
]);
```

### 2. Repositories et Entités
La classe `app/core/Repository.php` est un Singleton qui garantit une connexion PDO unique. Les requêtes ne renvoient pas de simples tableaux, mais "hydratent" de véritables objets métier (Entités).

```php
// Extrait conceptuel
$stmt = $this->pdo->query('SELECT * FROM candidat');
while ($row = $stmt->fetch(PDO::FETCH_ASSOC)) {
    $candidats[] = new Candidat($row['id'], $row['nom'], $row['prenom']);
}
```

### 3. Vues Twig
Les vues sont dépourvues de code PHP. Twig gère l'affichage des variables, les boucles et les conditions avec une syntaxe claire et sécurisée (protection XSS native).

```twig
{# Exemple de boucle Twig dans une vue #}
{% for candidat in candidats %}
    <tr>
        <td>{{ candidat.nom }}</td>
        <td>{{ candidat.prenom }}</td>
    </tr>
{% else %}
    <p>Aucun candidat trouvé pour ces critères.</p>
{% endfor %}
```

---

## 💻 Stack technique

* **Backend** : PHP 8.x
* **Architecture** : MVC Orienté Objet
* **Base de données** : PostgreSQL (via PDO)
* **Templating** : Twig ^3.0
* **Frontend** : HTML5, CSS3 (Responsive), JavaScript natif (Filtres, Map, Tableaux dynamiques)
* **Gestionnaire de dépendances** : Composer

---

## 📖 Documentation annexe

* **[INSTALL.md](INSTALL.md)** : Procédure détaillée d'installation et de déploiement.
