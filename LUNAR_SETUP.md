# Configuration Lunar E-commerce - Laravel 12

## 🎉 Installation Terminée !

Votre projet Laravel 12 est maintenant configuré avec Lunar, un système e-commerce complet avec API et panel d'administration.

## 📋 Ce qui a été installé

### 1. **Lunar Core** (v1.0.1)
- Système e-commerce complet
- Gestion des produits, commandes, clients
- Système de panier et de paiement
- Gestion des taxes et remises

### 2. **Lunar Admin Panel** (v1.0.1)
- Interface d'administration moderne avec Filament
- Gestion complète de la boutique
- Tableaux de bord et rapports

### 3. **Dystore API** (v1.0.13)
- API REST JSON:API complète
- Compatible avec tous les frameworks frontend
- Documentation automatique

## 🚀 Accès aux interfaces

### Panel d'Administration
- **URL** : `http://127.0.0.1:8003/lunar`
- **Email** : `maximeetundi@gmail.com`
- **Mot de passe** : [celui que vous avez défini]

### API REST
- **Base URL** : `http://127.0.0.1:8003/api/v1`
- **Format** : JSON:API
- **Documentation** : Disponible via les endpoints

## 📚 Endpoints API Principaux

### Produits
- `GET /api/v1/products` - Liste des produits
- `GET /api/v1/products/{id}` - Détails d'un produit
- `GET /api/v1/products/{id}/product_variants` - Variantes d'un produit
- `GET /api/v1/products/{id}/images` - Images d'un produit

### Panier
- `GET /api/v1/carts/-actions/my-cart` - Récupérer le panier
- `POST /api/v1/cart_lines` - Ajouter un produit au panier
- `PATCH /api/v1/cart_lines/{id}` - Modifier une ligne du panier
- `DELETE /api/v1/cart_lines/{id}` - Supprimer une ligne du panier

### Commandes
- `POST /api/v1/carts/-actions/checkout` - Finaliser la commande
- `GET /api/v1/orders/{id}` - Détails d'une commande
- `GET /api/v1/auth/-actions/me/orders` - Commandes de l'utilisateur

### Authentification
- `POST /api/v1/auth/-actions/login` - Connexion
- `POST /api/v1/auth/-actions/register-without-password` - Inscription
- `GET /api/v1/auth/-actions/me` - Profil utilisateur

### Collections et Marques
- `GET /api/v1/collections` - Liste des collections
- `GET /api/v1/brands` - Liste des marques

## 🛠 Configuration Frontend

### Headers requis pour l'API
```javascript
{
  "Content-Type": "application/vnd.api+json",
  "Accept": "application/vnd.api+json"
}
```

### Exemple d'utilisation avec JavaScript
```javascript
// Récupérer les produits
fetch('http://127.0.0.1:8003/api/v1/products', {
  headers: {
    'Content-Type': 'application/vnd.api+json',
    'Accept': 'application/vnd.api+json'
  }
})
.then(response => response.json())
.then(data => console.log(data));

// Ajouter au panier
fetch('http://127.0.0.1:8003/api/v1/cart_lines', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/vnd.api+json',
    'Accept': 'application/vnd.api+json'
  },
  body: JSON.stringify({
    data: {
      type: 'cart_lines',
      attributes: {
        quantity: 1,
        purchasable_type: 'product-variant',
        purchasable_id: 'variant-id'
      }
    }
  })
});
```

## 🎯 Prochaines étapes

1. **Accéder au panel d'administration** pour configurer :
   - Canaux de vente
   - Devises
   - Langues
   - Types de produits
   - Attributs de produits

2. **Créer des données de test** :
   - Marques
   - Collections
   - Produits et variantes
   - Images

3. **Développer le frontend** avec :
   - Vue.js / React / Svelte
   - Intégration de l'API
   - Interface utilisateur moderne

## 📁 Structure des fichiers

```
config/
├── lunar/           # Configuration Lunar
│   ├── cart.php
│   ├── database.php
│   ├── orders.php
│   └── ...
└── dystore/         # Configuration API
    ├── domains.php
    ├── general.php
    └── hashids.php
```

## 🔧 Commandes utiles

```bash
# Démarrer le serveur
php artisan serve --port=8003

# Accéder au panel d'administration
# http://127.0.0.1:8003/lunar

# Tester l'API
curl -H "Accept: application/vnd.api+json" http://127.0.0.1:8003/api/v1/products

# Voir toutes les routes
php artisan route:list
```

## 📖 Documentation

- [Lunar Documentation](https://docs.lunarphp.io/)
- [Dystore API Documentation](https://dystore.docs.dy.st/)
- [JSON:API Specification](https://jsonapi.org/)

---

**Votre e-commerce est prêt ! 🎉**

Vous pouvez maintenant développer votre frontend avec Vue.js, React ou Svelte en utilisant l'API REST fournie.
