[Git collaboration (second part of the lecture)](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F06-Airbnb-Devise#source)

# Initialiser un folder
* Aller dans un dossier et `git init`
* `Rail create` initialise deja le dossier
# Commandes courants
* `git checkout -b nom_branche` : cree une nouvelle branche et y va
* `git checkout master` : va sur la branche master
* `git status` : donne l’état du repository : quelle branche, quels fichiers suivis ou non, quels fichiers modifiés
* `git add .` : ajoute tous les fichiers pour le prochain commit. Ou `git add nom_fichier` pour le faire un à un
* `git commit -m "commentaire de mon commit"` : commit sur la branche actuelle
* `git push origin nom_branche` : push la branche actuelle sur github (=origin)
* `git log` : donne l’historique (version longue)
* `git diff nom_fichier` : donne les diff entre le fichier courant et le dernier commit
* `git diff` : donne tous les écarts entre état courant et dernier commit pour quitter l’éditeur (il s’agit de less) / « q »
* 