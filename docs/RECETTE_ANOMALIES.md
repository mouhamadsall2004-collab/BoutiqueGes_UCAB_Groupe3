# Fiches d'anomalies simulées (à confirmer par exécution)
Ces fiches sont des exemples pédagogiques destinés à la recette. Elles doivent être remplacées ou confirmées par les observations réelles de l'équipe.

| ID | Anomalie / reproduction | Obtenu | Attendu | Gravité | Priorité | Responsable | Statut |
|---|---|---|---|---|---|---|---|
| BUG-01 | Saisir une quantité négative dans le formulaire d'entrée de stock | Le formulaire peut afficher un message générique selon le navigateur | Refus côté serveur et message explicite | Moyenne | Haute | Équipe Stock | À vérifier |
| BUG-02 | Recharger la page après validation d'une vente | Risque de répétition si le navigateur renvoie le formulaire | Une vente ne doit être enregistrée qu'une fois | Haute | Haute | Équipe Ventes | À corriger / vérifier |
| BUG-03 | Rechercher un produit avec une référence partielle | Aucun résultat si l'utilisateur saisit un espace superflu | Recherche tolérante aux espaces | Faible | Moyenne | Équipe Catalogue | À vérifier |

## Procès-verbal de recette — modèle
Projet : BoutiqueGest — Version candidate : v1.0
Environnement : poste de développement, Python/Flask, SQLite.
Cas à exécuter : T01 à T10. Joindre les captures et la sortie pytest.
Décision proposée : **acceptation avec réserves**, uniquement si les tests critiques T01, T05, T07 et T08 réussissent et si les anomalies hautes sont levées ou documentées.
Signatures : représentants de l'équipe, responsable de recette et enseignante / cliente.
