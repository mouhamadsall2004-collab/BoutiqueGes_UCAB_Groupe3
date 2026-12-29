# BoutiqueGest — UCAB
Application web de gestion de stock et de ventes réalisée avec Python, Flask et SQLite.

## Fonctionnalités
- Connexion utilisateur (mot de passe haché)
- Tableau de bord : produits, unités, ventes, chiffre d'affaires et alertes
- Catalogue produits : ajout, recherche et modification
- Entrées en stock avec historique
- Enregistrement des ventes avec contrôle du stock disponible
- Alertes de stock faible
- Base SQLite initialisée automatiquement avec données de démonstration

## Prérequis
Python 3.10+ et pip.

## Installation (Windows PowerShell)
```powershell
cd UCAB_BoutiqueGest
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```
Ouvrir http://127.0.0.1:5000

Compte de démonstration : `admin` / `Admin123!`.
Changez le secret Flask et le mot de passe avant toute utilisation réelle.

## Tests
```powershell
pytest -q
```
Les tests unitaires couvrent le calcul du total d'une vente et le rejet d'une quantité de stock invalide.

## Structure
- `app.py` : routes web, authentification et opérations métier
- `src/business.py` : règles métier testables
- `tests/` : tests automatisés
- `templates/` : vues HTML
- `static/` : styles et logo UCAB
- `docs/` : plan de tests, anomalies, recette et suivi

## Limites / évolutions
Prototype pédagogique : gestion mono-boutique, mono-produit par vente, pas encore de gestion avancée des rôles, export comptable, sauvegarde automatisée ni déploiement HTTPS. Ces éléments sont des pistes d'évolution.
