[Git collaboration (second part of the lecture)](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F06-Airbnb-Devise#source)

# Initialiser un folder
* Aller dans un dossier et `git init`
* `Rail create` initialise deja le dossier
# Commandes principales
* `git status` : donne l’état du repository : quelle branche, quels fichiers suivis ou non, quels fichiers modifiés
* `git add .` : ajoute tous les fichiers pour le prochain commit. Ou `git add nom_fichier` pour le faire un à un
* `git commit -m "commentaire de mon commit"` : commit sur la branche actuelle
* `git push origin nom_branche` : push la branche actuelle sur github (=origin)
# Branch
* `git checkout -b nom_branche` : cree une nouvelle branche et y va
* `git checkout master` : va sur la branche master

* `git branch nom_branche` : créé une nouvelle branche (sans y aller)
* `git checkout nom_branche` : va sur la branche

* `git branch` : voir toutes les branches
# Afficher des infos/diffs
* `git log` : donne l’historique (version longue)
* `git diff nom_fichier` : donne les diff entre le fichier courant et le dernier commit
* `git diff` : donne tous les écarts entre état courant et dernier commit. Pour quitter l’éditeur (il s’agit de less) « q »
* 