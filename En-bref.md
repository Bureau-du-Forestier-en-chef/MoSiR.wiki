<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/In-brief"><img src = "https://img.shields.io/badge/EN-English%20version-blue?style=flat-square" height="25" /></a>

<p align = "justify">
MoSiR comporte deux volets: un calculateur et une interface web. MoSiR est à la base un calculateur sous forme de package Python. Une application utilisant une interface web a été créée pour faciliter son utilisation sans devoir passer par Python. L'interface MoSiR utilise la plateforme Miro pour faciliter la création de réseau de produit du bois. 
</p>

[Miro](https://miro.com/fr/) est une application en ligne qui permet à l'utilisateur de travailler sur des tableaux blancs facilitant notamment la mise en place de processus collaboratifs, tels que la gestion et la cartographie de projet. 

<p align = "justify">
MoSiR a la capacité de lire un tableau de Miro pour en extraire les informations nécessaires pour bâtir un graphe (un réseau de nœuds attachés par des liens).L’utilisateur a la possibilité de bâtir dans Miro un graphe pouvant contenir autant de nœuds que souhaité, dont certains peuvent gérer du recyclage ou de la dégradation selon une loi exponentielle, gamma ou chi-square. Dans cette application, l’utilisateur peut importer depuis Miro ou depuis son ordinateur le graphe souhaité et lancer une commande au calculateur de MoSiR. Celui-ci peut calculer 3 informations: le flux de matière qui entre dans un nœud, qui sort d’un nœud et la matière qui reste dans celui-ci (stock). Il est possible d’y inscrire les intrants pour les nœuds de départ, les temps de demi-vie pour les nœuds de dégradation et l’information que vous souhaitez extraire. Essentiellement, il s’agit d'interroger les nœuds qui vous intéressent, choisir si vous voulez les flux entrants, les flux sortants ou les stocks, le cumulatif sur la période demandée et la sommation des résultats si plusieurs nœuds ont été sélectionnés. Finalement, vous pouvez choisir le format de l'unité des extrants. MoSiR vous demande d'abord les unités de vos intrants, pour que celui-ci soit capable de faire la transformation nécessaire. Si vous inscrivez le nom d’un gaz dans un de vos nœuds, comme CO2, CO, CH4 ou N2O, MoSiR peut également faire la transformation des quantités associées en tonne équivalente de CO2 ou même en forçage radiatif.
</p>

De plus amples détails sont disponibles dans la section [Directives](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Directives).


 ![mosir_example](https://github.com/Landry-G/MoSiR_images/blob/main/mosir_example.gif)

[Passer à la page suivante](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Installation-de-MoSiR) 👈 