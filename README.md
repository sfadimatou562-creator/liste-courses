# Liste de courses

Mini-projet pour s'entraîner à GitHub : issues, branches, Pull Requests, conflits, releases.

## Lancer le projet
Ouvrir `index.html` dans un navigateur.

## Fonctionnalités à ajouter (une issue + une branche + une PR chacune)

- [ ] Ajouter un article (champ + bouton) : `feature/ajout-article`
- [ ] Barrer un article acheté : `feature/barrer-article`
- [ ] Style CSS : `feature/style`
- [ ] Supprimer un article : `feature/suppression`

## Workflow

1. Créer l'issue sur GitHub
2. `git switch -c feature/nom`
3. Coder, puis `git add` et `git commit`
4. `git push -u origin feature/nom`
5. Ouvrir une Pull Request avec `Closes #N`
6. Relire, merger, puis `git switch main` et `git pull`

## Exercices bonus

- Provoquer et résoudre un conflit de merge
- Essayer `git revert`, `git restore`, `git reset`
- Créer un tag `v1.0` et une Release
- Activer GitHub Pages (Settings → Pages)
- Faire un fork et proposer une PR à un ami
