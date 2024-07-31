Si vous utilisez MoSiR comme package python, deux options s'offrent à vous: démarrer l'application web à partir d'un script python ou utiliser seulement le calculateur pour l'intégrer ailleurs. Premièrement, si vous souhaitez démarrer l'application web, le script. Le calculateur de MoSiR peut être directement appelé depuis un script Python sans passer par l'interface web. Par exemple:
  
```python
  from MoSiR import mosir_calculator
  mosir_calculator.main(['-G', graph_json, '-D', input_json, '-R', report_json, '-E', export_folder])
```

Pour fonctionner, le calculateur a besoin d'un fichier `JSON` pour le graphe, un pour les intrants, un pour le rapport et le chemin vers l'endroit où seront les extrants.

Pour un nouvel utilisateur, il serait recommandé d'utiliser d'abord l'interface Miro, car celui-ci vous génère automatiquement des fichiers `JSON` pour le graphe, les intrants et le report. Ces fichiers générés par l'application sont disponibles dans l'onglet `Télécharger` une fois que vous avez importé votre graphe et rempli l'onglet `Calculer`. Ces `JSON` pourront agir par la suite comme modèle pour la structure du fichier. Il existe également des fichiers en exemple dans le Github de MoSiR sous `example\Inputs`.