# Branches

## Procèdure

1. On ne travaille **jamais directement sur `main`**.
2. Une tâche = une branche = une Pull Request (PR).
3. Toute PR est relue par au moins une autre personne avant d'être fusionnée.
4. Pas de `git push --force` sur `main` ni sur une branche partagée.

## Nommer sa branche

| Préfixe     | Usage                       | Exemple                     |
|-------------|-----------------------------|-----------------------------|
| `feature/`  | Nouvelle fonctionnalité     | `feature/page-connexion`    |
| `fix/`      | Correction de bug           | `fix/calcul-total`          |
| `docs/`     | Documentation               | `docs/installation`         |
| `refactor/` | Réorganisation du code      | `refactor/module-paiement`  |

Noms courts, en minuscules, sans espaces ni accents ou juste le blaze faite pas trop chier.

## Le cycle de travail

### 1. Partir d'un `main` à jour

```bash
git switch main
git pull
```

### 2. Créer sa branche

```bash
git switch -c feature/ma-tache
```

### 3. Enregistrer son travail

```bash
git status                  # voir ce qui a changé
git diff                    # relire les modifications
git add chemin/du/fichier   # choisir ce qu'on enregistre ou  : add . pour sélectionner tout ce qui à été modifié
git commit -m "commentaire du commit"
```

### 4. Publier la branche

```bash
git push -u origin feature/ma-tache   # la première fois
git push                              # les fois suivantes
```

### 5. Ouvrir une Pull Request

Sur GitHub : **Compare & pull request**, ou onglet **Pull requests** > **New pull request**.

- Base : `main`. Compare : votre branche.
- Décrivez ce qui change, pourquoi, et comment le tester.
- Demandez une relecture.
- prévenez sur le groupe comme ça y en à un il bouge son cul à valider

### 6. Après la fusion, nettoyer

```bash
git switch main
git pull
git branch -d feature/ma-tache
git fetch --prune
```

Supprimez aussi la branche sur GitHub (bouton **Delete branch** dans la PR).

Si la PR a été fusionnée avec « Squash and merge » ou « Rebase and merge », `git branch -d` peut refuser la suppression. Après avoir vérifié que la PR est bien fusionnée et que la branche ne contient rien de plus récent, utilisez `git branch -D feature/ma-tache`.

## Se synchroniser avec `main`

À faire régulièrement, et avant de demander une relecture. Committez d'abord votre travail en cours.

```bash
git switch feature/ma-tache
git fetch origin
git merge origin/main
git push
```

## Résoudre un conflit

Git signale les fichiers en conflit (`git status`) et marque les passages concernés :

```text
<<<<<<< HEAD
votre version
=======
la version de main
>>>>>>> origin/main
```

1. Gardez la bonne version, ou combinez les deux.
2. Supprimez les marqueurs `<<<<<<<`, `=======` et `>>>>>>>`.
3. Testez le projet.
4. Terminez la fusion :

```bash
git add chemin/du/fichier
git commit
git push
```

Pour abandonner la fusion : `git merge --abort`.
En cas de doute, contactez l'auteur de l'autre modification.

## Travailler sur la branche d'un collègue

Prévenez-le d'abord, puis :

```bash
git fetch origin
git switch feature/sa-tache
git pull
```

## Commandes utiles

| Commande                      | Effet                                      |
|-------------------------------|--------------------------------------------|
| `git branch`                  | Lister les branches locales                |
| `git branch -a`               | Lister aussi les branches distantes        |
| `git switch nom`              | Changer de branche                         |
| `git switch -`                | Revenir à la branche précédente            |
| `git log --oneline --graph`   | Voir l'historique                          |
| `git stash -u`                | Mettre de côté le travail non committé     |
| `git stash pop`               | Le récupérer                               |

## En cas de problème

**J'ai modifié des fichiers sur `main` sans avoir committé**

```bash
git switch -c feature/ma-tache   # les modifications suivent
```

**J'ai committé sur `main` par erreur (sans avoir poussé)**

```bash
git branch feature/ma-tache   # sauvegarde les commits sur une nouvelle branche
git switch feature/ma-tache
```

Vos commits sont maintenant sur la nouvelle branche. `main` les contient encore : demandez de l'aide avant de le réinitialiser.

**Mon `push` est refusé (`rejected`)**

Si quelqu'un a poussé sur la même branche avant vous :

```bash
git pull --no-rebase   # récupère et fusionne
git push
```

Si le refus vient d'une protection de `main`, passez par une branche et une PR.