<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Nomenclature-of-JSON-files"><img src = "https://img.shields.io/badge/EN-English%20version-blue?style=flat-square" height="25" /></a>

Le calculateur de MoSiR doit lire des fichiers JSON pour fonctionner. En utilisant MoSiR comme package python, il est nécessaire de bâtir manuellement ses fichiers JSON pour utiliser le calculateur. Avec l'interface, celle-ci s'occupe de traduire les entrées de l'utilisateur en fichier JSON. Des fichiers en exemple sont disponibles sur le GitHub de MoSiR dans le dossier Exemple\Inputs.

### JSON d'un graphe
  
<p align = "justify">
  Ce fichier correspond à l'architecture du graphe intitulé "Example" où les différents nœuds sont listés ainsi que les liens qui les unissent. Le JSON d'un graphe contient deux éléments, les "nodes" pour les nœuds et les "edges" pour les liens. Chaque nœuds et liens ont un ID unique généré automatiquement par Miro. Les nœuds doivent avoir dans leur identification s'ils sont des nœuds de dégradation ("Decay") ou de recyclage ("Recycling") selon 'true' pour vrai et 'false' pour faux. On y retrouve également la valeur "Name" pour le nom du nœud. Les paramètres X et Y sont nécessaires seulement dans la représentation du graphe dans l'onglet visualiser, ils ne sont pas obligatoires au fonctionnement du calculateur.

  Comme pour les nœuds, les liens ont besoin d'un identifiant unique. Ils doivent également indiquer l'ID du nœud de départ ("From"), le nœud d'arrivée ("To"), la valeur de la proportion entre les deux nœuds (comme dans le pense-bête) sans le "%" et finalement si le lien représente un débordement (overflow). Si plusieurs proportions sont écrites pour un lien, il est nécessaire de mettre en forme les données selon si vous les écrivez comme une liste (ex: 40%, 50%, 60%) ou les associants avec une années (ex: 0: 75%, 20: 25%). La seule particularité, les liste doivent être entourées de crochet "[]" et les associations avec des accolades "{}". Un exemple est illustré plus bas dans le JSON.
</p>

```python
{
    "Example": {
        "Nodes": {
            "3458764587538487559": {
                "Decay": false,
                "Recycling": false,
                "Name": "Harvested Biomass",
                "X": 26.701898713591437,
                "Y": 3.3576111566610507
            },
            "3458764587538487696": {
                "Decay": false,
                "Recycling": false,
                "Name": "Bioenergy",
                "X": -20.19091306853244,
                "Y": 91.71689645927935
            },
            "3458764587538487757": {
                "Decay": true,
                "Recycling": false,
                "Name": "Sawnwood",
                "X": 70.81067882957957,
                "Y": 93.39464574168575
            },
            "3458764588334537989": {
                "Decay": true,
                "Recycling": false,
                "Name": "Panels",
                "X": 153.30363112909865,
                "Y": 93.39464574168575
            },
            "3458764588334842655": {
                "Decay": false,
                "Recycling": false,
                "Name": "Pulp and paper",
                "X": -114.66729954440402,
                "Y": 82.55066120106224
            },
            "3458764589415389392": {
                "Decay": false,
                "Recycling": true,
                "Name": "Paper",
                "X": -147.6324664370354,
                "Y": 165.27170910387878
            },
            "3458764589415389517": {
                "Decay": true,
                "Recycling": false,
                "Name": "Cardboard",
                "X": -83.6646439206778,
                "Y": 165.2717091038788
            },
            "3458764589415568694": {
                "Decay": false,
                "Recycling": false,
                "Name": "CO2 emissions",
                "X": 31.152383917995785,
                "Y": 196.5982848315821
            },
            "3458764589440023607": {
                "Decay": false,
                "Recycling": false,
                "Name": "N2O emissions",
                "X": -173.10597116864838,
                "Y": 214.3073884988823
            },
            "3458764589440023795": {
                "Decay": false,
                "Recycling": false,
                "Name": "CO2 emissions from transport",
                "X": 246.59748902670123,
                "Y": 108.74261492473991
            }
        },
        "Edges": {
            "3458764587538487668": {
                "From": 3458764587538487559,
                "To": 3458764587538487696,
                "Values": [
                    0.1
                ],
                "Overflow": false
            },
            "3458764587538487714": {
                "From": 3458764587538487559,
                "To": 3458764587538487757,
                "Values": [
                    0.25
                ],
                "Overflow": false
            },
            "3458764588334405790": {
                "From": 3458764587538487559,
                "To": 3458764588334537989,
                "Values": [
                    0.25
                ],
                "Overflow": false
            },
            "3458764588334842572": {
                "From": 3458764587538487559,
                "To": 3458764588334842655,
                "Values": [
                    0.4
                ],
                "Overflow": false
            },
            "3458764589415257576": {
                "From": 3458764588334842655,
                "To": 3458764589415389392,
                "Values": [
                    0.4,
                    0.4,
                    0.4,
                    0.4,
                    0.4,
                    0.6
                ],
                "Overflow": false
            },
            "3458764589415257805": {
                "From": 3458764588334842655,
                "To": 3458764589415389517,
                "Values": {
                    "0": 0.6,
                    "5": 0.4
                },
                "Overflow": false
            },
            "3458764589415568107": {
                "From": 3458764587538487696,
                "To": 3458764589415568694,
                "Values": [
                    1.0
                ],
                "Overflow": false
            },
            "3458764589415568353": {
                "From": 3458764587538487757,
                "To": 3458764589415568694,
                "Values": [
                    1.0
                ],
                "Overflow": false
            },
            "3458764589415568421": {
                "From": 3458764588334537989,
                "To": 3458764589415568694,
                "Values": [
                    1.0
                ],
                "Overflow": false
            },
            "3458764589415568549": {
                "From": 3458764589415389517,
                "To": 3458764589415568694,
                "Values": [
                    1.0
                ],
                "Overflow": false
            },
            "3458764589418842780": {
                "From": 3458764589415389392,
                "To": 3458764588334842655,
                "Values": [
                    1.0
                ],
                "Overflow": false
            },
            "3458764589440023587": {
                "From": 3458764587538487696,
                "To": 3458764589440023607,
                "Values": [
                    0.01
                ],
                "Overflow": true
            },
            "3458764589440023736": {
                "From": 3458764587538487559,
                "To": 3458764589440023795,
                "Values": [
                    0.05
                ],
                "Overflow": true
            }
        }
    }
}
```
### JSON des entrées

<p align = "justify">
Ce JSON comprend 3 informations: le flux en intrant dans nos premiers nœuds (Inputs), les valeurs de dégradation pour nos nœuds concernés (Decay) et les unités (Unit) de nos intrants. Premièrement, à titre de validation et pour de futures implémentations, il est nécessaire de bien indiquer ici aussi le nom du graphe concerné (Example) pour faire le pont correctement entre les différents fichiers JSON. Pour les intrants, on doit y inscrire le nœud dans lequel ces flux vont rentrer, "Harvested Biomass" dans notre cas, et les différents temps associés à une valeur. Il est nécessaire que ce nœud (Harvested Biomass) soit un nœud d'entrée, donc qui n'a aucun lien entrant dans celui-ci. Dans cet exemple, il aurait été possible d'inscrire une année 0. Si une année n'est pas indiquée, MoSiR retourne 0 comme valeur.
</p>
<p align = "justify">
Deuxièmement, on doit y lister toutes les valeurs de dégradation pour nos nœuds. Tous les nœuds identifiés par un contour pointillé doivent être listés ici. Après avoir mentionné le nom du graphe, on y écrit le nom de tous les nœuds avec une dégradation. À chaque nœud le type de dégradation et une valeur doivent être indiqués. L'utilisateur à 4 choix: exponentielle ("Exponential"), gamma, chi-square ou personnalisé selon l'utilisateur ("Custom"). Il est nécessaire d'inscrire le type sous sa formulation en anglais, comme indiqué dans l'exemple. Pour les trois premiers choix (Exponential, Gamma, Chi-square), il est nécessaire d'indiquer le temps de demi-vie associé à cette dégradation (en année). Si le type de dégradation est personnalisable ("Custom"), l'utilisateur doit y inscrire une valeur de "alpha" et "beta" pour que MoSiR soit capable de calculer la dégradation. Plus d'information sur les types de dégradation se retrouve dans la section suivante. Finalement, le type d'unité pour les flux en entrée doit être indiqué. L'utilisateur a le choix entre "kgC" ou "tC". Il est nécessaire de spécifier les unités pour que MoSiR puisse calculer adéquatement certaines transformations d'unités.
</p>

```python
{"Inputs": {
    "Example": {
        "Harvested Biomass": {
            "1": 115.0, 
            "2": 125.0, 
            "3": 135.0}
            }
        }, 
"Decay": {
    "Example": {
        "Sawnwood": {"Gamma": 33.5}, 
        "Panels": {"Custom": {"alpha": 27.91, "beta": 1.0}}, 
        "Cardboard": {"Exponential": 5.0}
        }
    }, 
"Unit": "tC"}
```
### JSON de report
<p align = "justify">
Finalement, le troisième et dernier fichier JSON, est pour le calculateur (report). Dans celui-ci, plusieurs informations sont nécessaires. On y retrouve les informations pour produire les extrants ("Output"), les valeurs de PRG (utile dans la transformation en tCO2eq), l'horizon de simulation (100 ans dans notre cas), et le type de fichier produit pour les résultats (seulement csv de disponible pour l'instant dans l'interface, mais peut être en JSON dans le package python).
</p>
<p align = "justify">
Pour l'information sur les extrants ("Output"), le nom du graphe doit être d'abord mentionné. Par la suite, on peut y lister autant de demandes de sorties souhaitées, pourvu que celle-ci soit identifiée par un nom unique sans espace (Output_1, Output_2 et Output_3 à l'occurrence). Dans chacune des sorties, cinq informations doivent être listées: 	
</p>

* Le nom des nœuds sous le format de liste : ["Nom 1", "Nom 2", "Nom 3"]
* Le type de flux recherché (entrant, sortant ou les stock) en anglais: "Flux in", "Flux out", "Stock"
* Si les résultats sont présentés de manière cumulative (true) ou annuelle (false)
* Si les résultats sont agrégés par nœuds ("Per node") qui ont été listés ou combinés tout ensemble ("Combined")
* Les unités pour les résultats sortants ("kgC", "tC", "w/m2", "tCO2eq").

Si les unités des résultats sont en w/m2 ou en tCO2eq, un nom de gaz doit être présent dans chaque nœud listé (CO2, CO, N2O, CH4).

```python
{"Output": {
    "Example": {
        "Output_1": {
            "Nodes_name": ["CO2 emissions", "CO2 emissions from transport", "N2O emissions"], 
            "Type": "Flux in", 
            "Cumulative": true, 
            "Summarize": "Combined", 
            "Unit": "w/m2"}, 
        "Output_2": {
            "Nodes_name": ["CO2 emissions", "CO2 emissions from transport", "N2O emissions"], 
            "Type": "Flux in", 
            "Cumulative": false, 
            "Summarize": "Per node", 
            "Unit": "tCO2eq"}, 
        "Output_3": {
            "Nodes_name": ["Cardboard", "Panels", "Sawnwood"], 
            "Type": "Stock", 
            "Cumulative": false, 
            "Summarize": "Per node", 
            "Unit": "tC"}
        }
    }, 
"PRG": {"CH4": 28, "N2O": 265}, 
"Time": 100, 
"Output file extension": ".csv"
}
```

[Passer à la page suivante](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Type-de-d%C3%A9gradation) 👈 