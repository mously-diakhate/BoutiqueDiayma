# Boutique Diayma
3. Explorez l’application. Signalez 2 bugs trouvés ?
Bug 1 : incohérence entre AddToCart et RemoveFromCart

Dans CartController.RemoveFromCart, la recherche de produit utilise GetAllProducts() au lieu de GetProductById().
Cela peut empêcher la suppression correcte du produit.


Bug 2 : validation de commande incorrecte si panier vide

Dans OrderController.Index, l’erreur “CartEmpty” est ajoutée, mais la création de commande peut quand même se faire si les autres validations passent.


## Suivi détaillé de l’affichage des produits

1. **Startup.cs → Configure()**  
   - Namespace : P2FixAnAppDotNetCode  
   - Classe : Startup  
   - Méthode : Configure  
   - Description : Configuration des middlewares, localisation, session, et routage. Le routage par défaut envoie vers ProductController/Index.

2. **ProductController → Index()**  
   - Namespace : P2FixAnAppDotNetCode.Controllers  
   - Classe : ProductController  
   - Méthode : Index  
   - Description : Récupère tous les produits via `_productService.GetAllProducts()` et les passe à la vue `Index`.

3. **CartSummaryViewComponent → Invoke()**  
   - Namespace : P2FixAnAppDotNetCode.Components  
   - Classe : CartSummaryViewComponent  
   - Méthode : Invoke  
   - Description : Calcule le résumé du panier en cours et le transmet à la vue partielle `_CartSummary`.

4. **CartController / OrderController**  
   - Observation : Non appelés automatiquement à l’affichage de la page d’accueil. Ces contrôleurs sont sollicités uniquement lors d’actions sur le panier ou la commande.
