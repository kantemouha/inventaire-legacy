# Contribuer à Inventaire Legacy



## Préparer une modification



1. Choisir l’issue qui correspond au travail.

2. Sur `main`, récupérer les dernières modifications avec `git pull --ff-only`.

3. Créer une branche dédiée à l’issue.

4. Compiler et lancer le programme depuis la racine du dépôt.



```bash

mkdir -p target/classes

javac -d target/classes src/\*.java

java -cp target/classes Panier

```



## Ouvrir une pull request



- Résumer le changement et les vérifications effectuées.

- Écrire `Closes #<numéro>` dans la description en remplaçant `<numéro>` par le numéro de l’issue.

- Demander à l’autre membre du binôme de relire la modification avant de fusionner dans `main`.

- En cas de conflit, expliquer la résolution dans la pull request.



Garder le fichier `.env` en local. Utiliser `.env.example` pour documenter la configuration sans y mettre de secret.


## Conventions Git

- Nommer les nouvelles branches en minuscules, avec des mots séparés par des tirets, par exemple `corrige-arrondi`.
- Commencer les messages de commit par un verbe et décrire le changement, par exemple `Corrige le calcul du total TTC`.
