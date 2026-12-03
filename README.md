<div align="center">

# 📊 OCP Dashboard Builder

### Dashboard intelligent et personnalisable pour la maintenance industrielle

*Glissez, déposez, redimensionnez : construisez votre propre tableau de bord en quelques secondes.*

<br>

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)
![GridStack](https://img.shields.io/badge/GridStack.js-1F2937?style=for-the-badge&logo=databricks&logoColor=white)
![XAMPP](https://img.shields.io/badge/XAMPP-FB7A24?style=for-the-badge&logo=xampp&logoColor=white)

<br>

![Status](https://img.shields.io/badge/statut-terminé-00A86B?style=flat-square)
![Stage](https://img.shields.io/badge/stage-OCP%20Maintenance%20Solutions-0B6E4F?style=flat-square)
![Année](https://img.shields.io/badge/année-2026%2F2027-blue?style=flat-square)

<br>

[✨ Fonctionnalités](#-fonctionnalités) •
[🛠️ Technologies](#️-stack-technique) •
[🗄️ Base de données](#️-base-de-données) •
[🚀 Installation](#-installation) •
[🖼️ Aperçu](#️-aperçu) •
[👨‍💻 Auteur](#-auteur)

</div>

<br>

<!-- Remplacez par une vraie capture de votre dashboard -->
<!-- <p align="center"><img src="screenshots/dashboard.png" width="90%" alt="Aperçu du dashboard"></p> -->

## 🎯 À propos du projet

> [!NOTE]
> Projet réalisé dans le cadre d'un **stage d'initiation d'un mois** au sein d'**OCP Maintenance Solutions**, filiale du Groupe OCP.

Les équipes de maintenance avaient du mal à **centraliser leurs indicateurs** (interventions, équipements, disponibilité, coûts) et à les **organiser selon leurs priorités**.

**OCP Dashboard Builder** règle ce problème : chaque utilisateur dispose de son propre espace où il **construit ses tableaux de bord** à l'aide de widgets qu'il glisse, déplace, redimensionne et modifie librement. Sa disposition est **sauvegardée** et l'attend à chaque connexion.

<br>

## ✨ Fonctionnalités

<table>
<tr>
<td width="50%" valign="top">

### 🖱️ Personnalisation
- **Drag & Drop** de widgets depuis une palette
- **Déplacement libre** sans chevauchement
- **Redimensionnement** en temps réel
- **Édition** du titre et des données
- **Suppression** et bouton « Vider »

</td>
<td width="50%" valign="top">

### 📈 Visualisation
- 📊 Graphique en **barres**
- 📉 Graphique en **lignes**
- 🥧 Graphique **circulaire**
- 📋 **Tableau** de données
- 🔢 **Cartes statistiques** avec taux d'évolution

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🗂️ Gestion
- **Plusieurs dashboards** par utilisateur
- Création, renommage, suppression
- Navigation depuis la **barre latérale**
- 🔍 **Recherche** de widgets par titre ou type

</td>
<td width="50%" valign="top">

### 🔐 Compte & données
- **Connexion** sécurisée par session
- **Sauvegarde** de la disposition en JSON
- Sauvegarde **locale** en cas de rechargement
- **Profil** : infos et mise à jour du téléphone

</td>
</tr>
</table>

### 📌 Indicateurs suivis

| 🔧 Interventions | ⚙️ Équipements | ✅ Disponibilité | 💰 Coût maintenance |
|:---:|:---:|:---:|:---:|
| **1 250** | **450** | **98 %** | **250 000 DH** |
| `+12 %` ce mois | `+8 %` ce mois | `+2 %` ce mois | `-5 %` ce mois |

<br>

## 🛠️ Stack technique

| | Technologie | Utilisation |
|:---:|---|---|
| 🐘 | **PHP** | Logique serveur, authentification, sessions |
| 🐬 | **MySQL** | Base de données `ocp_dashboard` |
| 🎨 | **Bootstrap** | Interface responsive (PC, tablette, mobile) |
| 🧩 | **GridStack.js** | Grille interactive : drag & drop, redimensionnement, collisions |
| 📊 | **Chart.js** | Graphiques interactifs sur `<canvas>` |
| ⚡ | **JavaScript** | Interactions client et sauvegarde locale |
| 🖥️ | **XAMPP** | Serveur local Apache + MySQL + phpMyAdmin |

<br>

## 🗄️ Base de données

Base MySQL **`ocp_dashboard`** · moteur `InnoDB` · interclassement `utf8mb4`

```mermaid
erDiagram
    USERS ||--o{ DASHBOARDS : possede
    USERS {
        int id PK
        string name
        string email
        string password
        enum role "admin / user"
        string phone
        string department
        datetime created_at
    }
    DASHBOARDS {
        int id PK
        int user_id FK
        string name
        json widgets_json
        datetime created_at
        datetime updated_at
    }
```

> [!TIP]
> Les widgets n'ont **pas de table dédiée** : leur type, titre, position `(x, y)`, taille et contenu sont **sérialisés en JSON** dans le champ `widgets_json` de leur dashboard.

<details>
<summary><b>📄 Exemple de contenu <code>widgets_json</code></b></summary>
<br>

```json
[
  {
    "type": "bar",
    "title": "Interventions par mois",
    "x": 0, "y": 0, "w": 6, "h": 4,
    "labels": ["Jan", "Fév", "Mar"],
    "data": [120, 95, 140]
  },
  {
    "type": "table",
    "title": "Équipements critiques",
    "x": 6, "y": 0, "w": 6, "h": 4,
    "columns": ["Équipement", "Statut"],
    "rows": [["Pompe P-12", "OK"], ["Convoyeur C-3", "En panne"]]
  }
]
```

*Exemple illustratif : adaptez-le au format réel utilisé dans le code.*

</details>

<br>

## 🚀 Installation

**Prérequis :** [XAMPP](https://www.apachefriends.org/) et un navigateur récent.

**1. Cloner le projet** dans le dossier `htdocs` de XAMPP

```bash
cd C:/xampp/htdocs
git clone https://github.com/<votre-utilisateur>/<nom-du-repo>.git
```

**2. Démarrer** Apache et MySQL depuis le panneau XAMPP

**3. Créer la base**
- Ouvrir [`http://localhost/phpmyadmin`](http://localhost/phpmyadmin)
- Créer la base `ocp_dashboard`
- Importer le fichier `.sql` du projet

**4. Configurer la connexion** dans le fichier de configuration PHP

```php
$host     = "127.0.0.1";
$dbname   = "ocp_dashboard";
$user     = "root";
$password = "";
```

**5. Lancer l'application** 🎉

```
http://localhost/<nom-du-repo>
```

<br>

## 🖼️ Aperçu

<!-- Ajoutez vos captures dans un dossier "screenshots/" puis retirez les commentaires -->

| 🏠 Accueil | 🔐 Connexion |
|:---:|:---:|
| <!-- <img src="screenshots/index.png" width="100%"> --> *Vitrine du projet et fonctionnalités* | <!-- <img src="screenshots/login.png" width="100%"> --> *Formulaire « Espace dashboard »* |
| **📊 Dashboard** | **👤 Profil** |
| <!-- <img src="screenshots/dashboard.png" width="100%"> --> *Statistiques et espace drag & drop* | <!-- <img src="screenshots/profil.png" width="100%"> --> *Informations et téléphone* |

<br>

## 🔮 Évolutions possibles

- [ ] Connexion à des données réelles de maintenance (API)
- [ ] Nouveaux widgets : jauges, KPI personnalisés
- [ ] Thèmes et couleurs personnalisables
- [ ] Partage de dashboards entre utilisateurs
- [ ] Export en PDF ou image

<br>

## 👨‍💻 Auteur

<div align="center">

**Oussama EL BAGARI**

🎓 BTS **Développement Web Full Stack**
Centre de BTS Sidi Kacem · Lycée Technique Prince Moulay Abdellah

🏢 Stage chez **OCP Maintenance Solutions**
👨‍🏫 Encadré par **M. LAMBARAA Abdellah**

<br>

⭐ *Si ce projet vous plaît, n'hésitez pas à lui donner une étoile !*

</div>

---

<div align="center">
<sub>Projet pédagogique réalisé en 2026/2027 · Tous droits réservés</sub>
</div>
