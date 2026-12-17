
## J1 — État initial
Premier commit avant nettoyage : `5bce840133ab783d16e27bea8e38ecfdaaae051b`

## Préparation du J2 — Chantier arrondi
Critère d’acceptation proposé : avec un panier de 10 € et 5,50 € HT et une TVA de 20 %, `totalTtc()` renvoie `18.6`, soit 18,60 € TTC.

## J3 — Prédiction du conflit (17/12/2026 à 17:09)

Je prévois un conflit dans `src/Panier.java`, car `arrondi` et `nouvelle-tva` modifient la même ligne de `totalTtc()`.

Je retiendrais la version `arrondi` comme base de résolution, car elle arrondit le montant TTC au centime. Si la TVA à 5,5 % proposée par `nouvelle-tva` est bien le taux attendu pour ce panier, je combinerais les deux changements en appliquant ce taux avant l’arrondi.
