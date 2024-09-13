<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/How-to-use-MoSiR-with-Miro-and-the-web-interface"><img src = "https://img.shields.io/badge/EN-English%20version-blue?style=flat-square" height="25" /></a>

<p align = "justify">
La nomenclature reconnue par MoSiR est assez simple: il détecte les formes comme les cercles, les pense-bêtes (sticky note) et les flèches entre ceux-ci (et leur sens). L'utilisateur doit prendre les cercles pour illustrer les nœuds qui composent son graphe et les pense-bêtes pour indiquer la proportion de matière qui sera acheminée au nœud suivant. Un nom unique doit être attribué au nœud. MoSiR enlève automatiquement tous les espaces inutiles en avant, après, les espaces doubles entre les mots ainsi que les virgules. La proportion doit être un chiffre suivi d'un pourcentage (%). Les décimales sont illustrées à l'aide d'un point et non d'une virgule. Un pense-bête doit être situé entre deux nœuds, relié par deux flèches suivant le sens que parcourt la matière. Un pense-bête ne peut pas être utilisé pour relier plusieurs nœuds. Plusieurs liens ne pourraient donc pas sortir du même pense-bête pour rejoindre des nœuds souhaitant avoir la même proportion. Les flèches peuvent être linéaires, ondulées ou en forme de coude. L'épaisseur ou la grosseur de la flèche n'a également pas d'importance. En revanche, la couleur, autant pour les flèches que pour les nœuds ou les pense-bêtes, est importante.
</p>

![creation_graph](https://github.com/Landry-G/MoSiR_images/blob/main/creation_graph.gif)

<p align = "justify">
Les nœuds sont utilisés comme fourche où la matière peut diverger selon différentes proportions. On utilise donc les nœuds pour identifier les endroits d'intérêts où on pourra extraire de l'information. MoSiR calcule trois informations à un temps donné pour un nœud: la quantité de matière qui rentre dans le nœud (flux in), la quantité de matière qui réside dans le nœud (stock) et finalement la quantité de matière qui quitte le nœud (flux out). Il comptabilise l'ensemble des flux qui quitte ses parents et les multiplie à la proportion (pense-bête) qui fait le lien entre les deux nœuds. Si le parent n'a pas la réponse à la quantité qui le quitte, il questionne lui aussi ses parents et ainsi de suite.
</p>

<p align = "justify">
Avec les nœuds par défaut, la matière s'écoule à l'intérieur du graphe la même année qu'un intrant entre dans un nœud du début, il n'y a donc pas de matière qui s'accumule dans les nœuds transitoires, seulement les derniers nœuds à la fin du graphe se retrouvent à collecter indéfiniment la matière qui rentre dans ceux-ci. MoSiR offre l'opportunité d'identifier des nœuds comme étant du recyclage ou des nœuds avec un temps de demi-vie. Ces nœuds ont pour but de retenir la matière et de l'écouler d'une manière précise. Les nœuds de recyclage, identifiés par une couleur verte de remplissage, retiennent la matière pendant 1 an et la libèrent par la suite à son ou ses nœuds enfants. Pour les nœuds de dégradation, la matière libérée tiendra compte du temps de demi-vie et du type de dégradation choisi. Un nœud de dégradation est identifié en ayant son contour en pointillé, peu importe l'épaisseur. Les détails des différents types de dégradation sont expliqués dans la section Directive.
</p>

![creation_graph_2](https://github.com/Landry-G/MoSiR_images/blob/main/creation_graph_2.gif)

<p align = "justify">
Dans cet exemple, trois nœuds ont été identifiés comme un nœud avec de la dégradation: Cardboard, Sawnwood et Panels. Le nœud Paper quant à lui est un nœud de recyclage. Conséquemment, si 100 tonnes de carbone étaient acheminées à notre premier nœud Harvested Biomass au temps 1, seulement 10 tonnes seraient enregistrées comme quantité entrant (flux in) dans notre dernier nœud CO2 emissions au temps 1. Par le fait même, le nœud CO2 emissions aurait une quantité de 10 tonnes qui résiderait (stock) au temps 1. En effet, le nœud Bioenergy est le seul qui agit comme nœud transitoire sans retenir le flux de matière, le flux de matière le traverse donc l'année même pour s'écouler dans le nœud suivant. Tous les autres nœuds ont une composante qui retient la matière pour un temps déterminé. Par exemple, notre nœud de recyclage Paper détient en lui (stock) 20 tonnes de carbone qui libérera (flux out) l'année suivante au nœud Pulp and paper. Pour nos trois autres nœuds, aucune dégradation ne s'effectue l'année même, donc ils conservent l'ensemble des flux rentrant. La quantité qu'ils libéreront l'année suivante et les années subséquentes dépendra du temps de demi-vie et du type de dégradation qui seront enregistrés dans MoSiR.
</p>

<p align = "justify">
Par défaut, MoSiR va s'assurer que la quantité de matière dans le graphe est toujours égale à la somme des intrants à chaque période. Conséquemment, l'ensemble des liens sortant d'un nœud doit être égal à 100%. Si l'utilisateur veut représenter un flux additionnel qui n'est pas pris en compte par les intrants de son graphe, l'utilisateur doit identifier différemment le lien grâce à un code de couleur (#17df23). On caractérise ces liens comme étant du débordement (overflow). Par exemple, l'utilisateur pourrait représenter la création de N2O lors de la combustion d'un produit ou bien représenter les émissions de transport ou de récolte, si ceux-ci peuvent se rattacher à un pourcentage de flux de matière. Ce carbone n'étant pas du carbone biogénique, il est comptabilisé comme un flux supplémentaire, c'est-à-dire un flux de débordement. Dans notre exemple, on pourrait déterminer que pour chaque tonne de carbone circulant dans notre graphe, 1% de N2O est créé avec le nœud Bioenergy et 5% sont créés pour les émissions de transport avec le nœud d'entrée. À des fins de comptabilisation, un nœud ne peut recevoir un mélange de lien normal et de débordement. Il n’y a pas de limite quant au nombre de nœuds pouvant recevoir du débordement.
</p>

![creation_graph_3](https://github.com/Landry-G/MoSiR_images/blob/main/creation_graph_3.gif)

Pour résumer, différents types de nœuds existent :
* les nœuds transitoires: la matière ne fait que passer la même année, sans être stockée à aucun moment.
* les nœuds de stockage: la matière passe au travers du nœud, mais la quantité sortante annuellement est définie par l'utilisateur (nœuds de dégradation et nœuds de recyclage)
* Les nœuds d'entrées: il s'agit des premiers nœuds dans un graphe qui conservent l'information des intrants de l'utilisateur.
* Les nœuds de fin: il s'agit des derniers nœuds dans un graphe qui conservent l'ensemble des flux rentrants sous forme de stock.

<p align="justify">  
Par défaut, tous les nœuds sont transitoires à moins qu'ils répondent à certaines caractéristiques. Ils deviennent des nœuds d'entrées si aucun lien dans le graphe n'entre dans ceux-ci (ils ont donc seulement des liens sortants). Ils deviennent des nœuds de fin de graphe si aucun lien ne sort de ceux-ci (ils ont donc seulement des liens entrants). Ils sont des nœuds de recyclage s'ils sont identifiés en vert ou de dégradation s'ils ont un contour en pointillé. Un nœud de dégradation ou de recyclage ne peut pas être en début (nœud d'entrée) ou à la fin d'un graphe (nœud de fin de graphe).
</p>

<p align = "justify">
Une fois votre graphe complété, celui-ci peut être importé dans l'interface MoSiR. En bref, MoSiR importe votre graphe depuis Miro et le transforme en fichier JSON interprétable par le calculateur. Vous pouvez par la suite visualiser votre graphe simplifié dans MoSiR, télécharger directement le fichier JSON pour pouvoir l'importer une prochaine fois sans passer par Miro et finalement, créer votre propre demande au calculateur MoSiR. Vous devez y inscrire les intrants de vos nœuds de départ, le temps de demi-vie des nœuds de dégradation, le type de dégradation de vos nœuds concernés et l'information en extrant que vous souhaitez recevoir. Essentiellement, il s'agit de questionner les nœuds qui vous intéressent, choisir si vous voulez les flux entrants, les flux sortants ou les stocks, le cumulatif sur la période demandée et la sommation des résultats si plusieurs nœuds ont été sélectionnés. Finalement, vous pouvez choisir l'unité des extrants. MoSiR vous demande d'abord les unités de vos intrants, pour que celui-ci soit capable de faire la transformation nécessaire. Si vos nœuds contiennent le nom d'un gaz comme CO2, CO, CH4 ou N2O, MoSiR peut également faire la transformation de ces quantités de carbone en tonne équivalente de CO2 ou même en forçage radiatif. 	
</p>

![utilisation_mosir](https://github.com/Landry-G/MoSiR_images/blob/main/utilisation_mosir.gif)

Pour que le forçage radiatif puisse être calculé, le nom du gaz doit être identifié clairement dans le nom du nœud, par exemple: "Émissions de CH4 dépotoir". Le nom du gaz doit être en lettre majuscule, séparé du reste du nom. Voici une liste d'exemples de nom qui ne pourrait donc pas fonctionner:
* emission_CO2
* co2 emission
* CO2emission

MoSiR utilise les données issues de Levasseur et al. (2010) et rendues disponibles via l'outil [dynCO2](https://ciraig.org/index.php/fr/project/dynco2-calculateur-dempreinte-carbone-dynamique/). C'est notamment l'approche retenue dans le cadre du [Règlement](https://www.environnement.gouv.qc.ca/changements/carbone/credits-compensatoires/sequestration-carbone-boisement-reboisement-terres-prive.htm) relatif aux projets de boisement et de reboisement sur des terres du domaine privé admissibles à la délivrance de crédits compensatoires du Québec. Par défaut, MoSiR utilise un potentiel de réchauffement global de 28 pour le CH4 et de 265 pour le N2O lors du calcul de tonne de CO2 équivalente. Ces valeurs peuvent être modifiées par l'utilisateur.

<p align = "justify">
À des fins purement ergonomiques, il est possible d'introduire dans l'architecture du flux de matière des nœuds particuliers pour mieux imager la notion de ventilation. Lors de l'importation dans MoSiR, ceux-ci sont effacés et le lien entre le nœud avant et après est refait. Pour ce faire, le nœud doit être de forme rectangulaire et être positionné avant et après deux nœuds qui sont sous forme de cercle (avec leur pense-bête respectif). Il ne peut donc pas y avoir deux rectangles qui se suivent. Cette possibilité est simplement pour aider à la notation dans Miro, car cette information n'est pas conservée dans MoSiR. Une fois interprétées par MoSiR, les proportions sont réajustées dans le graphe. Par exemple, un graphe dans Miro avec certaines notations pourrait ressembler à ceci:
</p>

![split_in_miro](https://github.com/Landry-G/MoSiR_images/blob/main/split_in_miro.png)

Une fois dans MoSiR, celui-ci est interprété sans les rectangles et les proportions sont ajustées:

![split_in_mosir](https://github.com/Landry-G/MoSiR_images/blob/main/split_in_mosir.png)

<p align = "justify">
Pour faciliter l'ergonomie, il maintenant possible dans la version 1.1.0 de mettre plusieurs proportions dans un pense-bête pour changer la ventilation de votre graphe au fil du temps. La proportion entre deux nœuds peut changer de valeurs à plusieurs reprises, selon les choix de l'utilisateur. Il est important de prendre en considération que le temps 0 existe (et qu'il doit être spécifié) et qu'il est nécessaire de s'assurer que l'ensemble des liens sortant d'un nœud soit égal à 100% sur l'ensemble de la simulation. Il existe deux façons de procéder: en écrivant les proportions sous forme de liste ou en les associant à une année.

Lorsque vous écrivez différentes proportions séparées par des virgules sous forme de liste, par exemple 40%, 50%, 60%, MoSiR en déduit que la proportion au temps 0 est de 40%, celle au temps 1 est de 50% et celle au temps 2 est de 60%. Pour tout le reste de la simulation, donc à partir du temps 2, MoSiR prend en compte que la proportion reste à 60%.

Puisqu'il peut être long de tout énumérer les proportions, il est également possible de les associer à une année. Par exemple, si au temps 0 notre proportion est de 75%, mais que celle-ci devient de 25% à l'année 20, vous pourriez écrire votre pense-bête de cette manière: 0: 75%, 20: 25%. Encore une fois les différentes valeurs sont séparées par une virgule, la différence est que vous devez spécifier l'année avant en séparant l'année et le pourcentage par deux-points (:). Il n'est pas possible de mélanger les deux manières de procéder. Si vous associez une proportion à une année, vous devez le faire pour l'ensemble des valeurs en commençant par l'année 0.

Il est primordial de prendre en considération que l'année 0 existe. Si par exemple vos proportions sont de 40%, 50%, 60%, mais que vous inscrivez un premier flux de matière à l'année 1 dans votre JSON ou l'interface, alors votre proportion de 40% ne sera jamais utilisée. Il est recommandé de bien comprendre comment votre matière est retenue dans votre graphe (par des nœuds de dégradation ou de recyclage) ou si celle-ci passe immédiatement au nœud suivant avant d'y inscrire des proportions changeantes.

Voici un exemple des deux façons de procéder, il est important de s'assurer que la somme des liens sortants soient de 100%.
</p>

![multiple_proportion](https://github.com/Landry-G/MoSiR_images/blob/main/multiple_proportion.png)

> [!NOTE]
> Dans la version actuelle de MoSiR, il n'est pas possible de pouvoir importer plus d'un graphe à la fois. Conséquemment, lorsqu'un nouveau graphe est importé depuis Miro ou manuellement depuis vos fichiers, l'ensemble des anciens fichiers en mémoire (JSON de graphe, de import et de report) sont supprimés. Pour éviter que d'anciens JSON soit utilisés sur le mauvais graphe, il était plus pratique de nettoyer les fichiers non nécessaires. Il est donc important, lors de l'importation manuelle de vos fichiers, de commencer par votre fichier de graphe pour ne pas supprimer les JSON de import ou de report que vous aimeriez importer également. L'importation de plusieurs graphes, ou même de plusieurs fichiers en même temps, sera implémentée dans une version ultérieure.

En bref:
* Nœud: Forme = cercle, nom unique
* Les rectangles servent à annoter le graphe entre deux nœuds normaux
* Pense-bête: Couleur = Vert clair / light green
* Le sens des flèches entre les nœuds est important.
* Flèches de débordement: Couleur = #17df23
* Nœud de recyclage: Forme = "cercle", Couleur de remplissage = Vert / green (#8fd14f)
* Nœud de dégradation: Forme = "cercle", Bordure = "dashed"
* Nœud d'émissions de GES: Le nom du nœud doit faire apparaitre clairement la molécule voulue. Exemples : CH4 emissions / CO2 emissions / N2O emissions
</details>

[Passer à la page suivante](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Comment-utiliser-MoSiR-comme-package-python) 👈 