# Plan de tests — BoutiqueGest
Les résultats ci-dessous constituent une recette de démonstration à rejouer sur l'environnement final. Ils ne doivent pas être présentés comme une exécution réelle avant l'exécution effective des tests.

| ID | Story | Scénario | Résultat attendu |
|---|---|---|---|
| T01 | US1 | Connexion avec identifiants valides | Accès au tableau de bord |
| T02 | US1 | Connexion avec mot de passe erroné | Message d'erreur, accès refusé |
| T03 | US2 | Ajouter un produit avec référence unique | Produit enregistré |
| T04 | US2 | Ajouter une référence déjà existante | Refus et message explicite |
| T05 | US3 | Entrée en stock de quantité positive | Stock augmenté et mouvement historisé |
| T06 | US3 | Entrée en stock de quantité nulle | Opération refusée |
| T07 | US4 | Vente avec stock suffisant | Vente enregistrée et stock décrémenté |
| T08 | US4 | Vente supérieure au stock disponible | Vente refusée, stock inchangé |
| T09 | US5 | Quantité inférieure ou égale au seuil | Produit visible dans les alertes |
| T10 | US5 | Quantité supérieure au seuil | Produit absent des alertes |
