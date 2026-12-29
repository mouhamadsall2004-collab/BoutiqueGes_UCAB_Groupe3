# Guide GitHub — commandes du projet BoutiqueGest
À exécuter dans le dossier du projet, après création d'un dépôt vide sur GitHub.

```bash
# 1. Initialiser le dépôt local
git init
git branch -M main
git add .
git commit -m "chore: initialisation de BoutiqueGest"

# 2. Relier le dépôt distant (remplacer l'URL)
git remote add origin https://github.com/VOTRE-ORGANISATION/BoutiqueGest.git
git push -u origin main

# 3. Créer la branche d'intégration
git checkout -b develop
git push -u origin develop

# 4. Créer une branche de fonctionnalité par contributeur
git checkout -b feature/auth-dashboard
git add .
git commit -m "feat: tableau de bord et authentification"
git push -u origin feature/auth-dashboard

git checkout develop
git checkout -b feature/stock-sales
git add .
git commit -m "feat: gestion du stock et des ventes"
git push -u origin feature/stock-sales

# 5. Fusionner les fonctionnalités dans develop
git checkout develop
git merge --no-ff feature/auth-dashboard
git merge --no-ff feature/stock-sales
git push origin develop

# 6. Simuler un conflit pédagogique dans un fichier de documentation
git checkout -b feature/conflit-a
echo "Version A" >> docs/trace_conflit.txt
git add docs/trace_conflit.txt
git commit -m "test: version A du texte"
git checkout develop
git checkout -b feature/conflit-b
echo "Version B" >> docs/trace_conflit.txt
git add docs/trace_conflit.txt
git commit -m "test: version B du texte"
git checkout develop
git merge feature/conflit-a
git merge feature/conflit-b
# En cas de conflit : ouvrir le fichier, choisir le contenu final,
# supprimer les marqueurs <<<<<<<, =======, >>>>>>> puis :
git add docs/trace_conflit.txt
git commit -m "fix: résolution du conflit de fusion"

# 7. Stabiliser la version
git checkout main
git merge --no-ff develop
git tag -a v1.0 -m "Version pédagogique 1.0"
git push origin main --tags
git push origin develop

# 8. Vérifications utiles
git status
git branch -a
git log --oneline --graph --decorate --all
git remote -v
```

## Bonnes pratiques
- Chaque membre configure son identité : `git config --global user.name "Prénom Nom"` et `git config --global user.email "adresse@example.com"`.
- Faire des commits courts, explicites et réguliers.
- Ne jamais versionner les mots de passe, clés, fichiers `.env` ou bases de données réelles.
- Inviter l'enseignante `matysen` comme collaboratrice ou rendre le dépôt public.
- Le dépôt final doit montrer des contributions authentiques de chaque membre. Ne pas fabriquer de commits au nom d'un autre membre.
- Remplacer l'URL de démonstration par l'URL réelle du dépôt avant la remise.
