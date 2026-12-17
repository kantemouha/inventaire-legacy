# Retour d’expérience — Mouhamad Kante

## Mes contributions

J’ai audité le dépôt, retiré `.env` de l’historique Git et ajouté des règles pour éviter que les fichiers locaux soient de nouveau suivis. J’ai rédigé le README et le guide de contribution, puis configuré le dépôt GitHub et la protection de `main`.

J’ai ouvert les deux issues et préparé les pull requests. J’ai consigné la prédiction du conflit dans le journal, puis résolu le conflit dans `Panier.totalTtc()`. Après compilation, j’ai observé un total de `16.35` pour le panier d’exemple de 15,50 € HT.

## Ce qui a coincé

Les branches `arrondi` et `nouvelle-tva` modifiaient la même ligne. J’ai combiné le taux de 5,5 % proposé par la branche fournie avec l’arrondi au centime. La protection de `main` m’a aussi montré qu’une PR ouverte doit encore être approuvée avant de pouvoir être fusionnée.

## Ce que je ferais autrement

Je demanderais plus tôt une confirmation sur les cas d’application du taux de TVA et je fixerais dès le départ un créneau de relecture avec mon binôme.

## Traces

- [Issue #1 — Arrondi](https://github.com/kantemouha/inventaire-legacy/issues/1)
- [Issue #2 — TVA](https://github.com/kantemouha/inventaire-legacy/issues/2)
- [PR #3 — Arrondi et prédiction](https://github.com/kantemouha/inventaire-legacy/pull/3)
- [PR #4 — TVA et résolution du conflit](https://github.com/kantemouha/inventaire-legacy/pull/4)
- [Commit de résolution](https://github.com/kantemouha/inventaire-legacy/commit/a1d6b09)

## Répartition du travail

En plus de ma partie initiale, j’ai créé le tableau de suivi, pris en
charge le chantier TVA, résolu le conflit avec l’arrondi et préparé
le changelog. Les liens ci-dessus permettent de retrouver mes
contributions. Au moment où j’ai écrit ce retour, mes PR étaient
publiées et attendaient une approbation.
