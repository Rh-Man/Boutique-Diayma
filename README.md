# Boutique Diayma

## Réponses aux questions

### 1. Récupérez dans Visual Studio et exécutez le code fourni

✅ Code récupéré et analysé.

### 2. Quels sont les projets de la solution ?

La solution contient **1 projet** :

- **Diayma** (P2FixAnAppDotNetCode\Diayma.csproj)

### 3. Quelle est la version SDK .NET utilisée par ces projets ?

Version SDK : **netcoreapp2.0** (.NET Core 2.0)

### 4. Installez le SDK

⚠️ Note : .NET Core 2.0 est obsolète. Il est recommandé de mettre à jour vers une version plus récente (.NET 6, 7 ou 8).

### 5. Créez votre propre dépôt GitHub pour y stocker le code

À faire manuellement par l'utilisateur.

### 6. Explorez l'application. Signalez 2 bugs trouvés ?

**Bug #1 - CartSummaryViewComponent (ligne 12)** :

- Problème : Cast non sécurisé de `ICart` vers `Cart`
- Ligne : `_cart = cart as Cart;`
- Impact : Si l'injection de dépendance fournit une implémentation différente de `ICart`, `_cart` sera null

**Bug #2 - Startup.cs (ligne 20)** :

- Problème : `ICart` est enregistré comme Singleton alors qu'il devrait être Scoped
- Ligne : `services.AddSingleton<ICart, Cart>();`
- Impact : Le panier est partagé entre tous les utilisateurs au lieu d'être unique par session

### 7. Placez un point d'arrêt sur les lignes suivantes du code :

- a) **CartSummaryViewComponent ligne 12** : `_cart = cart as Cart;`
- b) **ProductController ligne 15** : Pas de ligne 15 significative (constructeur)
- c) **OrderController ligne 17** : `_cart = pCart;`
- d) **CartController ligne 15** : `_cart = pCart;`
- e) **Startup ligne 20** : `services.AddSingleton<ICart, Cart>();`

### 8. Quels sont les namespaces, classes et méthodes visités avant l'affichage des produits sur l'écran d'accueil ?

**Pas à pas détaillé :**

1. **Namespace : P2FixAnAppDotNetCode**

   - **Classe : Program**
     - Méthode : `Main(string[] args)` - Point d'entrée de l'application
     - Méthode : `BuildWebHost(string[] args)` - Configuration du serveur web

2. **Namespace : P2FixAnAppDotNetCode**

   - **Classe : Startup**
     - Méthode : `ConfigureServices(IServiceCollection services)` - Enregistrement des services (DI)
     - Méthode : `Configure(IApplicationBuilder app, IHostingEnvironment env)` - Configuration du pipeline HTTP

3. **Namespace : P2FixAnAppDotNetCode.Controllers**

   - **Classe : ProductController**
     - Méthode : `ProductController(IProductService productService, ILanguageService languageService)` - Constructeur avec injection de dépendances
     - Méthode : `Index()` - Action par défaut qui récupère et affiche les produits

4. **Namespace : P2FixAnAppDotNetCode.Models.Services**

   - **Classe : ProductService**
     - Méthode : `GetAllProducts()` - Récupération de tous les produits depuis le repository

5. **Namespace : P2FixAnAppDotNetCode.Models.Repositories**
   - **Classe : ProductRepository**
     - Méthode : `GetAllProducts()` - Accès aux données des produits

**Mode de navigation : "Pas à pas principal"**

- Ce mode permet de suivre le flux d'exécution principal sans entrer dans les détails des méthodes framework ASP.NET Core.

### 9. Déployez votre solution sous forme d'exécutable Windows

Commande pour créer l'exécutable :

```bash
dotnet publish -c Release -r win-x64 --self-contained
```

### 10. Fournir un lien drive Google, Onedrive etc. à l'exécutable

À faire manuellement par l'utilisateur après le déploiement.

### 11. Optionnel - Ajoutez une langue d'affichage à l'interface (Wolof par exemple)

L'application supporte déjà la localisation avec les langues :

- Anglais (en-GB, en-US, en)
- Français (fr-FR, fr)

Pour ajouter le Wolof, il faudrait :

1. Ajouter `new CultureInfo("wo")` dans Startup.cs
2. Créer les fichiers de ressources .resx pour la langue Wolof
3. Conserver les options de culture du français comme référence

### 12. Optionnel - Procédez à 3 commits significatifs

Suggestions de commits :

1. "fix: Corriger le bug du panier partagé (Singleton -> Scoped)"
2. "fix: Sécuriser le cast dans CartSummaryViewComponent"
3. "docs: Ajouter la documentation des bugs et réponses"
