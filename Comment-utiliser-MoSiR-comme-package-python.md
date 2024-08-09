<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/How-to-use-MoSiR-as-a-python-package"><img src = "https://img.shields.io/badge/FR-English%20version-blue?style=flat-square" height="25" /></a>

Si vous utilisez MoSiR comme package python, deux options s'offrent à vous: démarrer l'application web à partir d'une invite de commande ou utiliser seulement la fonction du calculateur pour l'intégrer directement dans l'un de vos projets. 
 
Dans une console de commande, il serait possible d'ouvrir l'application web en activant l'environnement conda et en inscrivant la commande `MoSiR`. Le nom de l'environnement doit être celui où MoSiR est installé, il n'est pas nécessaire que celui-ci soit appelé MoSiR. Il serait également possible de lancer le fichier `MoSiR.py` à l'intérieur du package MoSiR. 

```python
conda activate MoSiR
MoSiR
```

Le calculateur de MoSiR peut être utilisé sans passer par l'interface web, sous le fichier `mosir_calculator.py`. Il est possible de l'appeler à l'intérieur d'un script python, grâce à la fonction `run_calculator` ou comme analyseur (parser) dans une invite de commande en appelant le programme principale ("main").

Exemple 1 (python):
```python
  from MoSiR import mosir_calculator
  mosir_calculator.run_calculator(graph_json, input_json, report_json, export_folder)
```

Exemple 2 (python):
```python
  from MoSiR import mosir_calculator
  mosir_calculator.main(['-G', graph_json, '-D', input_json, '-R', report_json, '-E', export_folder])
```

Exemple 3 (invite de commande):
```cmd
conda activate MoSiR
python mosir_calculator.py -G graph -D input -R report -E export
```

Pour fonctionner, le calculateur a besoin d'un fichier `JSON` pour le graphe, un pour les intrants, un pour le rapport et le chemin vers l'endroit où seront les extrants.

Pour un nouvel utilisateur, il serait recommandé d'utiliser d'abord l'interface Miro, car celui-ci vous génère automatiquement des fichiers `JSON` pour le graphe, les intrants et le report. Ces fichiers générés par l'application sont disponibles dans l'onglet `Télécharger` une fois que vous avez importé votre graphe et rempli l'onglet `Calculer`. Ces `JSON` pourront agir par la suite comme modèle pour la structure du fichier. Il existe également des fichiers en exemple dans le Github de MoSiR sous `example\Inputs`.

[Passer à la page suivante](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Nomenclature-des-fichiers-JSON) 👈 