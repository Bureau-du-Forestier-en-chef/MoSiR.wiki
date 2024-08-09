<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Future-developments"><img src = "https://img.shields.io/badge/EN-English%20version-blue?style=flat-square" height="25" /></a>

<p align="justify">
MoSiR est opérationnel, il n'en reste pas moins que des développements sont en cours pour améliorer les capacités et l'ergonomie de l'outil et donc maximiser son potentiel d'utilisation par le plus grand nombre. Si au cours de l'utilisation de MoSiR vous percevez en tant qu'utilisateur un potentiel d'amélioration, n'hésitez surtout pas à partager votre idée dans la section discussion du GitHub. Voici une liste d'améliorations futures qui seront ajoutées à MoSiR:
</p>

- [x] Mathématique de dégradation [#2](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/2)
- [ ] Analyse de sensibilité (Monte-Carlo) [#39](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/39)
- [ ] Ergonomie de MoSiR [#37](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/37) [#35](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/35) [#14](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/14) [#43](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/43)

Partagez vos idées et suggestions ! :point_right: [Discussions](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/discussions)


	
#### [Analyse sensibilité/Incertitudes (Monte-Carlo)](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/39)
<p align="justify">
La version 1.0 de MoSiR requiert des valeurs spécifiées par l'utilisateur, offrant ainsi peu de flexibilité pour prendre en compte les incertitudes associées à ces données. 
Un projet de développement est donc envisagé pour intégrer des simulations de Monte-Carlo, permettant d'estimer les résultats potentiels en tenant compte des incertitudes liées aux valeurs, certainement sous la forme d'intervalles de confiance définis par l'utilisateur. 
Ce projet vise également à faciliter l'analyse de sensibilité pour l'utilisateur, en rendant le processus plus rapide.
</p>

D'autres idées ont été soulevées, mais elles ne figurent pas en ce moment comme [Issues] à implémenter prochainement.

- __Tableau blanc Teams/autre__ <br>
	Dans la version 1.0 de Mosir la lecture et la traduction d'une architecture de flux de matière ne sont possibles que par l'utilisation de l'application Miro. Afin de ne pas se retrouver sans solution dans le cas où la politique d'accessibilité de Miro venait à changer, il devrait être possible dans une version ultérieure de MoSiR d'utiliser d'autres applications semblables, en particulier les tableaux blancs de Teams (application utilisée au BFEC).

- __Gestion d'autres GES__ <br>
  	Par défaut dans sa version 1.0, MoSiR est capable de réaliser la comptabilisation en tCO2eq et en W/m2 des gaz à effet de serre suivant : CO2 / CH4 / N2O.
Si ces trois GES devaient suffire à la grande majorité des utilisateurs, des rajouts pourraient être faits selon des besoins particuliers.

- __Optimisation de l'utilisation des produits du bois__ <br>
  	Mosir n'est dans sa version 1.0 qu'un outil permettant de suivre le devenir de la matière dans une architecture de flux et de réaliser en parallèle une lecture carbone et/ou climatiques des émissions de GES.
MoSiR a besoin d'informations requises et demandées à l'utilisateur pour fonctionner correctement. Cependant, à partir d'une architecture de base et d'imposition de contraintes, il peut être pertinent de permettre à l'outil d'établir les flux de matière les plus à même de rencontrer une cible d'émissions fixée par l'utilisateur, MoSiR serait donc ainsi capable d'optimisation par programmation linéaire.

[Passer à la page suivante](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Signaler-une-erreur) 👈
	