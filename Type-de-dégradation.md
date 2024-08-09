<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Type-of-degradation"><img src = "https://img.shields.io/badge/EN-English%20version-blue?style=flat-square" height="25" /></a>

##### [Mathématique de dégradation](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/2) 
<p align="justify">
Dans sa version préliminaire, MoSiR ne pouvait gérer la dégradation des produits du bois que d'une seule manière, via une dégradation de premier ordre (exponentielle) basée sur une demi-vie fournie par l'utilisateur (méthodologie du GIEC). La littérature est claire sur la pertinence d'utiliser une telle mécanique de dégradation pour les grandes familles de produits regroupant un ensemble complexe de produits finaux (sciage, pâtes et papiers, panneaux, etc.). La prémisse de la désintégration de premier ordre est que le taux de retrait d’un réservoir est proportionnel à la quantité d’éléments dans ce dernier. Donc, cette hypothèse a pour conséquence qu’une proportion importante des produits du bois est mise hors service dès les premières années après leur mise en marché, le taux de mise hors service étant alors à son maximum. Si l'architecture du flux de matière de l'utilisateur est plus détaillée que simplement les grandes familles de produits, il pourrait être pertinent d'utiliser une mécanique de dégradation différente. En effet, s’il est vrai qu’un produit particulier se dégrade avec une certaine probabilité à différents moments, cette probabilité devrait être plus élevée à l’approche de la durée de vie prévue initialement.
</p>
<p align="justify">
Il y a donc dans MoSiR l'option de choisir son équation de dégradation (exponentielle, gamma, chi-square ou au choix). Chacune de ces équations peut être représentée selon une distribution gamma en ajustant les paramètres alpha et bêta. Si l'utilisateur souhaite avoir une dégradation exponentielle (alpha = 1), gamma (bêta = 1) ou chi-square (bêta = 2), il doit spécifier le temps de demi-vie souhaité pour que MoSiR calcule l'alpha ou bêta manquant. Si l'utilisateur souhaite paramétrer lui-même son équation de dégradation, il peut alors choisir l'option de manuellement inscrire les paramètres alpha et bêta souhaités. 
</p>

Un fichier Excel pour déterminer manuellement l'alpha et le bêta est disponible sous `MoSiR\gamma_distribution\gamma_decay.xlsx` autant dans le GitHub que dans l'application portable. 

Le calcul de dégradation dans Python s'effectue avec le package `Scipy` dans le module `stats` et la fonction `gamma.cdf`. Voir la [documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.gamma.html) pour plus de détails.

[Passer à la page suivante](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/D%C3%A9veloppements-futurs) 👈