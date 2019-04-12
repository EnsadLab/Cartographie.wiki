Pour avoir un aperçu de l'étât du répertoire. Liste la branche sur laquelle on est, les fichiers non "addés", non "commités" et etc..:
> git status

Bien vérifier que t'es bien sur ta branche dans le status.
Sinon, pour switcher sur une "branch":
> git checkout branch_name (ex: git checkout dev-alex)

Pour rajouter tes derniers changements (local):
> git commit -a -m "mon commentaire"

Pour mettre à jour ta version locale avec la version serveur (comme il n'y a que toi qui utilises cette branche, cela va rien faire pour l'instant. Mais c'est une bonne habitude à prendre d'exécuter cette ligne avant de pusher)
> git pull origin branch_name (ex: git pull origin dev-alex)

Puis tu pushes:
> git push origin branch_name (ex: git push origin dev-alex)
