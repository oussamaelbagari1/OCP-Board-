# 📊 OCP Dashboard Builder

> Application web de **tableau de bord personnalisable** pour le suivi des indicateurs de maintenance industrielle, réalisée dans le cadre d'un stage d'initiation chez **OCP Maintenance Solutions**.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chartdotjs&logoColor=white)
![GridStack.js](https://img.shields.io/badge/GridStack.js-2C3E50?style=flat)

---

## 📌 Présentation

Les équipes d'OCP Maintenance Solutions avaient du mal à consulter leurs indicateurs (interventions, équipements, disponibilité, coûts) au même endroit et à les organiser selon leurs priorités.

**Dashboard Builder** répond à ce besoin : chaque utilisateur se connecte à son espace, construit ses propres tableaux de bord en **glissant-déposant des widgets** (graphiques et tableaux), les redimensionne, les modifie, puis **sauvegarde sa disposition** pour la retrouver à chaque connexion.

---

## ✨ Fonctionnalités

- 🔐 **Authentification** par e-mail et mot de passe, avec gestion de session et messages d'erreur clairs
- 🗂️ **Gestion de plusieurs dashboards** : création, renommage, suppression et navigation depuis une barre latérale
- 🖱️ **Ajout de widgets par Drag & Drop** depuis une palette :
  - Graphique en barres
  - Graphique en lignes
  - Graphique circulaire
  - Tableau de données
- ↔️ **Déplacement et réorganisation** libres, sans chevauchement (gestion automatique des collisions)
- 📐 **Redimensionnement en temps réel** des widgets depuis leurs bords
- ✏️ **Modification des widgets** : titre, labels, séries de données, colonnes et lignes
- 🗑️ **Suppression** de widgets et bouton **« Vider »** pour réinitialiser le dashboard
- 📈 **Cartes statistiques** : Interventions, Équipements, Disponibilité, Coût de maintenance (icône, valeur, taux d'évolution)
- 🔍 **Recherche** de widgets par titre ou par type
- 💾 **Sauvegarde** de la disposition (position, taille, type, contenu) en base de données au format JSON, avec sauvegarde temporaire locale en cas de rechargement
- 👤 **Page de profil** : consultation des informations (nom, e-mail, rôle, département) et mise à jour du numéro de téléphone
- 🚪 **Déconnexion**

---

## 🛠️ Technologies utilisées

| Technologie | Rôle |
|---|---|
| **PHP** | Logique côté serveur, authentification, sessions |
| **MySQL** (via phpMyAdmin) | Base de données `ocp_dashboard` |
| **Bootstrap** | Interface responsive (ordinateur, tablette, mobile) |
| **GridStack.js** | Grille interactive : drag & drop, redimensionnement, collisions |
| **Chart.js** | Graphiques interactifs (barres, lignes, circulaire) |
| **JavaScript** | Interactions côté client, sauvegarde locale |
| **XAMPP** | Environnement de développement local (Apache + MySQL) |
| **VS Code** | Éditeur de code |

---

## 🗄️ Base de données

Base MySQL **`ocp_dashboard`** (moteur InnoDB, interclassement `utf8mb4`) composée de deux tables :

### Table `users`

| Champ | Description |
|---|---|
| `id` | Identifiant unique |
| `name` | Nom complet |
| `email` | Adresse de connexion |
| `password` | Mot de passe |
| `role` | `admin` ou `user` |
| `phone` | Numéro de téléphone |
| `department` | Département |
| `created_at` | Date de création du compte |

### Table `dashboards`

| Champ | Description |
|---|---|
| `id` | Identifiant unique |
| `user_id` | Référence vers l'utilisateur propriétaire |
| `name` | Nom du dashboard |
| `widgets_json` | Configuration complète des widgets (position, taille, type, contenu) |
| `created_at` | Date de création |
| `updated_at` | Date de dernière modification |

> Les widgets n'ont pas de table dédiée : ils sont sérialisés en JSON dans le champ `widgets_json` de leur dashboard. Un utilisateur possède 0 à N dashboards, et chaque dashboard contient 0 à N widgets.

---

## 🚀 Installation

### Prérequis

- [XAMPP](https://www.apachefriends.org/) (Apache + MySQL + PHP)
- Un navigateur web récent

### Étapes

1. **Cloner le dépôt** dans le dossier `htdocs` de XAMPP :
   ```bash
   cd C:/xampp/htdocs
   git clone https://github.com/<votre-utilisateur>/ocp-dashboard-builder.git
   ```

2. **Démarrer Apache et MySQL** depuis le panneau de contrôle XAMPP.

3. **Créer la base de données** :
   - Ouvrir [http://localhost/phpmyadmin](http://localhost/phpmyadmin)
   - Créer une base nommée `ocp_dashboard`
   - Importer le fichier SQL du projet (ex. `database/ocp_dashboard.sql`)

4. **Configurer la connexion** à la base dans le fichier de configuration PHP (ex. `config.php`) :
   ```php
   $host = "127.0.0.1";
   $dbname = "ocp_dashboard";
   $user = "root";
   $password = "";
   ```

5. **Lancer l'application** :
   [http://localhost/ocp-dashboard-builder](http://localhost/ocp-dashboard-builder)

---

## 🖼️ Aperçu

| Page | Description |
|---|---|
| **Accueil** | Vitrine du projet : présentation, indicateurs clés et 6 cartes de fonctionnalités |
| **Connexion** | Formulaire « Espace dashboard » (e-mail + mot de passe) |
| **Dashboard** | Cartes statistiques, palette de widgets et espace drag & drop |
| **Profil** | Informations de l'utilisateur et mise à jour du téléphone |

<!-- Ajoutez vos captures d'écran ici, par exemple :
![Page d'accueil](screenshots/index.png)
![Connexion](screenshots/login.png)
![Dashboard](screenshots/dashboard.png)
![Profil](screenshots/profil.png)
-->

---

## 🔮 Améliorations possibles

- Connexion à des données réelles de maintenance (API ou base OCP)
- Nouveaux types de widgets (jauges, cartes, KPI personnalisés)
- Thèmes et couleurs personnalisables
- Partage de dashboards entre utilisateurs
- Export des dashboards en PDF ou image

---

## 👨‍💻 Auteur

**Oussama EL BAGARI**
Étudiant en BTS **Développement Web Full Stack** — Centre de BTS Sidi Kacem, Lycée Technique Prince Moulay Abdellah

Stage d'initiation (1 mois) chez **OCP Maintenance Solutions**, encadré par **M. LAMBARAA Abdellah**
Année universitaire 2026/2027

---

## 📄 Licence

Projet réalisé dans un cadre pédagogique. Tous droits réservés à l'auteur et à OCP Maintenance Solutions.
