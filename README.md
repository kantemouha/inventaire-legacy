\# Inventaire Legacy



Inventaire Legacy est un projet Java repris dans le cadre du TP 06. Il calcule le total TTC d’un panier et permet de gérer les entrées et les sorties de stock.



\## Prérequis



\- Un JDK Java. Le projet a été vérifié avec Java 21.



\## Compiler et lancer le projet



Depuis la racine du dépôt, dans Git Bash, exécuter :



```bash

mkdir -p target/classes

javac -d target/classes src/\*.java

java -cp target/classes Panier

```



La dernière commande lance un exemple de calcul du total TTC pour un panier.



\## Fichiers du projet



\- `src/Panier.java` calcule le total TTC du panier.

\- `src/Stock.java` gère les quantités en stock.

\- `AUDIT.md` présente les problèmes repérés et les actions de nettoyage.

\- `journal.md` retrace les étapes du TP.

