# Audit du dépôt inventaire-legacy

| Où ? | Problème | Action prévue |
|---|---|---|
| `.env` | Le fichier de configuration contenant le secret factice est suivi par Git. Une simple suppression du fichier laisserait les anciennes versions dans l’historique. | Retirer `.env` de tout l’historique avant publication, l’ajouter à `.gitignore` et fournir un `.env.example` sans valeur secrète. |
| `target/Panier.class` | Ce fichier compilé est généré par Java et peut être recréé. | Retirer le fichier du suivi et ignorer `target/`. |
| `src/Panier.java.bak` | Cette copie de sauvegarde peut être confondue avec le vrai fichier source. | Retirer la copie du suivi et ignorer les fichiers `.bak`. |
| Historique Git | Des messages comme `fix`, `final` et `final VRAI` expliquent mal ce qui a changé. | Définir une règle dans `CONTRIBUTING.md` et utiliser des messages explicites pour les prochains commits. |
| Branches `arrondi` et `nouvelle-tva` | Selon l’énoncé, les deux branches modifient la même ligne. | Comparer les changements et valider la règle métier avant de résoudre le conflit au J3. |
| Branche `test-marc` | Son dernier message, `wip`, ne suffit pas à savoir si le travail est encore utile. | Examiner ses commits avant de décider du sort de la branche. |
| Racine du dépôt | La liste des fichiers suivis ne contient ni `README.md`, ni `CONTRIBUTING.md`, ni `LICENSE`. | Ajouter ces trois fichiers avant la première publication. |

## Si le dépôt avait déjà été public

Il aurait fallu révoquer ou renouveler le secret immédiatement, puis vérifier s'il avait été utilisé. Réécrire l'historique du dépôt n'efface pas les copies déjà récupérées.
