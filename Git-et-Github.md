# Git 
## Installation 

La page git ([ici](https://git-scm.com/downloads)) regroupe les différents modes d'installation. Pour Mac OSX et Windows, des utilitaires sont disponibles. Pour linux, il faudra faire installation en ligne de commande. 

## Utiliser git 

Pour **linux** et **Mac OSX**, il suffit d'ouvrir un terminal. Pour vérifier que git est correctement installé, vous pouvez essayer le commande suivante : `git --version`

Sur **Windows**, il suffit d'ouvrir l'application git bash (rechercher Git bash avec cortana). Un bash avec les commandes de base de Linux sont disponibles. 

## Initialiser un projet avec Git

Pour commencer, nous allons créer un dossier et se déplacer dedans 
```
$ mkdir gitFolder
$ cd gitFolder
```

Ensuite, nous allons définir notre identité (à ne faire qu'une seule fois par machine) 
```
$ git config --global user.name "Prénom Nom"
$ git config --global user.email "moi@mail.com"
```

Enfin, nous allons initialiser Git 
```
$ git init
```

## Ajouter un fichier

### Git a-t-il détecté des changements ?
Avant d'ajouter un fichier, nous pouvons demander à git s'il a détecté des changements 
```
$ git status

On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```
Il n'y a pas de changements pour le moment.

### Création d'un fichier 

Nous allons créer un fichier test.txt comme exemple. Pour remplir ce fichier, nous utiliserons `nano`.

```
nano test.txt
```

Une fois les modifications apportés, nous pouvons afficher le contenu de test.txt :
```
$ cat test.txt
Mon premier fichier sur Git
```
### Git a-t-il détecté des changements ?

```
$ git status
On branch master

No commits yet

Untracked files:
(use "git add file..." to include in what will be committed)

    test.txt

nothing added to commit but untracked files present (use "git add" to track)
```

Git a cette fois-ci détecté des changements. Il indique que le fichier n'est pas surveillé (untracker files). Nous allons pour cela  utiliser la commande `git add`comme indiqué.

## Créer un snapshot
Les changements que nous venons de réaliser nous conviennent. Nous souhaitons à présent que git réalise une photo du fichier à ce temps t (snapshot). 

``` 
git add test.txt 
```

Nous pouvons voir que le status a changé :  

```
$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached file..." to unstage)

        new file:   test.txt
```

## Enregistré le snapshot 

Nous allons maintenant enregistrer ce snapshot et lui ajouter une légende :   
```
$ git commit -m "My first commit"
[master (root-commit) b4a7d66] My first commit
1 file changed, 1 insertion(+)
create mode 100644 test.txt
```

Encore une fois, le status a changé : 
```
$ git status
On branch master
nothing to commit, working tree clean
```

## Nouvelles modifications
Nous allons refaire des modifications du fichier test.txt. 

```
$ cat test.txt
Mon premier test sur Git

Modification du texte.
```

Si nous regardons le status, nous obtenons : 
```
$ git status
On branch master
Changes not staged for commit:
	(use "git add file..." to update what will be committed)
	(use "git checkout -- file..." to discard changes in working directory)

				modified:   test.txt

no changes added to commit (use "git add" and/or "git commit -a")
```
## Quelles sont les différences avec le fichier précédent?

Nous souhaitons à présent savoir s'il existe des différences entre le dernier snapshot et maintenant. 

```diff
$ git diff
The file will have its original line endings in your working directory.
diff --git a/test.txt b/test.txt
index cd1ad34..32a6825 100644
--- a/test.txt
+++ b/test.txt
@@ -1 +1,3 @@
-Mon premier fichier sur Git
+Mon premier test sur Git
+
+Modification du texte.
```
Les ajouts sont en vert avec un + et les suppressions sont en rouge avec un -.



