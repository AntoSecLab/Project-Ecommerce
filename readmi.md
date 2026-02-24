# ⚡ ElectroPro — Site E‑commerce d’Outillage Électrique

ElectroPro est un site e‑commerce professionnel dédié à l’outillage électrique pour le bâtiment. Le projet utilise **HTML5**, **Bootstrap 5** et un **CSS personnalisé** pour offrir un design moderne, responsive et adapté aux besoins des professionnels du BTP.

---

## 🔧 Fonctionnalités principales

### 🏠 Pages du site
- Page d’accueil ElectroPro
- 4 pages catégories : Perceuses, Scies, Ponceuses, Meuleuses
- 8 pages produits avec fiches techniques détaillées
- Page Support technique avec formulaire professionnel

### 📱 Responsive Design
- Bootstrap Grid optimisé desktop / tablette / mobile
- Navigation mobile adaptée aux environnements chantier
- Icônes et badges techniques (puissance, voltage, grade PRO)

### ♿ Accessibilité
- Navigation clavier
- Contrastes élevés
- Textes alternatifs techniques
- Formulaires HTML5 accessibles

---

## 🛠️ Technologies utilisées
- **HTML5 sémantique**
- **Bootstrap 5.3.2**
- **Bootstrap Icons**
- **CSS personnalisé** (thème orange/jaune professionnel)
- Aucun JavaScript personnalisé (uniquement Bootstrap JS)

---

## 📁 Structure du projet

e-commerce-project/
├── index.html
├── support.html
├── categories/
│   ├── perceuses.html
│   ├── scies.html
│   ├── ponceuses.html
│   └── meuleuses.html
├── produits/
│   ├── perceuse-pro.html
│   ├── scie-circulaire.html
│   ├── ponceuse-excentrique.html
│   ├── meuleuse-125.html
│   ├── visseuse-12v.html
│   ├── perforateur-800w.html
│   └── autres...
├── css/
│   └── custom-styles.css
└── README.md


---

## 🚀 Lancement du site

### Méthode simple
Ouvrir `index.html` dans un navigateur.

### Méthode recommandée (serveur local)
```bash
python -m http.server 8000
php -S localhost:8000
npx http-server
