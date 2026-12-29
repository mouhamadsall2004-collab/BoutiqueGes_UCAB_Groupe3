# BoutiqueGest — UCAB Groupe 3

Application web de gestion de stock et de ventes réalisée avec Python, Flask et SQLite dans le cadre d'un projet pédagogique à l'UCAB.

## Fonctionnalités

- Connexion utilisateur avec mot de passe haché.
- Tableau de bord : produits, unités, ventes, chiffre d'affaires et alertes.
- Catalogue de produits : ajout, recherche et modification.
- Entrées en stock avec historique.
- Enregistrement des ventes avec contrôle du stock disponible.
- Alertes de stock faible.
- Base de données SQLite initialisée automatiquement avec des données de démonstration.

## Prérequis

- Python 3.10 ou supérieur.
- pip.

## Installation (Windows PowerShell)

```powershell
cd UCAB_BoutiqueGest
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Ouvrir dans le navigateur : http://127.0.0.1:5000

Compte de démonstration : `admin` / `Admin123!`.

**Important :** changer le secret Flask et le mot de passe avant toute utilisation réelle.

## Tests

```powershell
pytest -q
```

Les tests unitaires couvrent le calcul du total d'une vente et le rejet d'une quantité de stock invalide.

## Structure du projet

- `app.py` : routes web, authentification et opérations métier.
- `src/business.py` : règles métier testables.
- `tests/` : tests automatisés.
- `templates/` : vues HTML.
- `static/` : styles et logo UCAB.
- `docs/` : plan de tests, anomalies, recette et suivi.

## Limites et évolutions

Prototype pédagogique : gestion mono-boutique, mono-produit par vente, pas encore de gestion avancée des rôles, d'export comptable, de sauvegarde automatisée ni de déploiement HTTPS.

Ces éléments constituent des pistes d'évolution.