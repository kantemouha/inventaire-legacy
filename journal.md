
## J3 — Prédiction du conflit (17/12/2026 à 17:09)

Je prévois un conflit dans `src/Panier.java`, car `arrondi` et `nouvelle-tva` modifient la même ligne de `totalTtc()`.

Je retiendrais la version `arrondi` comme base de résolution, car elle arrondit le montant TTC au centime. Si la TVA à 5,5 % proposée par `nouvelle-tva` est bien le taux attendu pour ce panier, je combinerais les deux changements en appliquant ce taux avant l’arrondi.
