# GO'UP - Plateforme Digitale

Site web complet pour l'agence GO'UP - Développement, Innovation Sociale & Valorisation des Compétences des Jeunes.

## 🚀 Technologies Utilisées

- **Bootstrap 5** - Framework CSS responsive
- **HTML5** - Structure des pages
- **CSS3** - Styles personnalisés avec charte graphique GO'UP
- **JavaScript** - Interactivité
- **jQuery** - Manipulation DOM et animations
- **Font Awesome** - Icônes

## 📁 Structure du Projet

```
go-up-web/
├── index.html              # Page d'accueil
├── about.html              # À propos / Présentation institutionnelle
├── services.html           # Catalogue des services
├── formations.html         # Catalogue de formations
├── booster-impact.html     # Programme Booster Impact
├── cafe-motivation.html    # Programme Café Motivation
├── blog.html              # Blog & Actualités
├── gallery.html           # Galerie photos et vidéos
├── contact.html           # Formulaire de contact
├── client.html            # Espace client
├── css/
│   ├── style.css          # Styles principaux
│   └── lightbox.css       # Styles pour lightbox
├── js/
│   └── main.js            # Scripts JavaScript/jQuery
└── README.md              # Documentation
```

## 🎨 Charte Graphique

- **Orange GO'UP** : `#e06a16` - Boutons, éléments clés, appels à l'action
- **Bleu Nuit GO'UP** : `#1a1a26` - En-têtes, pied de page, textes forts
- **Blanc** : Arrière-plans principaux
- **Gris clair** : Zones secondaires et séparateurs

## 📄 Pages Disponibles

### Pages Principales
1. **Accueil** (`index.html`) - Page d'accueil avec présentation, services, programmes
2. **À Propos** (`about.html`) - Mission, vision, valeurs, cibles
3. **Services** (`services.html`) - Catalogue complet des services
4. **Formations** (`formations.html`) - Catalogue de formations avec inscription
5. **Blog** (`blog.html`) - Articles et actualités avec filtres
6. **Galerie** (`gallery.html`) - Photos et vidéos avec lightbox
7. **Contact** (`contact.html`) - Formulaire de contact et informations

### Programmes
- **Booster Impact** (`booster-impact.html`) - Programme intensif avec candidature
- **Café Motivation** (`cafe-motivation.html`) - Programme d'échanges et d'inspiration

### Espace Client
- **Espace Client** (`client.html`) - Demande de service, suivi des prestations, historique

## ✨ Fonctionnalités

### Navigation
- Menu responsive avec Bootstrap 5
- Navigation fixe en haut de page
- Liens actifs selon la page courante
- Menu déroulant pour les programmes

### Formulaires
- Validation côté client
- Messages de confirmation
- Gestion des erreurs
- Design cohérent avec la charte graphique

### Interactivité
- Animations au scroll
- Compteurs animés pour les statistiques
- Lightbox pour la galerie
- Filtres pour blog et galerie
- Bouton retour en haut de page
- Smooth scrolling

### Responsive Design
- Design adaptatif pour mobile, tablette et desktop
- Navigation mobile optimisée
- Grilles Bootstrap responsive

## 🛠️ Installation et Utilisation

1. **Télécharger les fichiers** dans un dossier local
2. **Ouvrir `index.html`** dans un navigateur web
3. Aucune installation supplémentaire requise (CDN pour Bootstrap, jQuery, Font Awesome)

### Pour un serveur local (optionnel)
```bash
# Avec Python
python -m http.server 8000

# Avec Node.js (http-server)
npx http-server

# Avec PHP
php -S localhost:8000
```

Puis accéder à `http://localhost:8000`

## 📝 Notes Importantes

- Les formulaires utilisent une simulation de soumission (à connecter à un backend)
- Les images de la galerie sont des placeholders (à remplacer par de vraies images)
- La carte sur la page contact est un placeholder (à intégrer Google Maps ou OpenStreetMap)
- Les liens sociaux sont des placeholders (à remplacer par les vrais liens)
- Le paiement en ligne est marqué "Bientôt disponible" (à implémenter)

## 🔧 Personnalisation

### Modifier les couleurs
Éditer `css/style.css` et modifier les variables CSS dans `:root` :
```css
:root {
    --orange-goup: #e06a16;
    --bleu-nuit-goup: #1a1a26;
    --blanc: #ffffff;
    --gris-clair: #f5f5f5;
}
```

### Ajouter du contenu
- **Blog** : Ajouter des articles dans `blog.html`
- **Galerie** : Remplacer les placeholders par de vraies images
- **Services** : Modifier le contenu dans `services.html`

## 📞 Contact GO'UP

- **Adresse** : Pikine 15m, Saint-Louis, Sénégal
- **Téléphone** : +221 78 751 63 74 / +221 76 879 50 56
- **Email** : go.up.sn221@gmail.com / go.up221@gmail.com

## 📄 Licence

© 2024 GO'UP. Tous droits réservés.

## 🚀 Évolutions Futures

- Application mobile GO'UP
- Plateforme e-learning avancée
- Monétisation des services et formations
- Partenariats institutionnels et internationaux
- Intégration de paiement en ligne
- Système de gestion de contenu (CMS)
- Authentification utilisateur
- Tableau de bord administrateur

