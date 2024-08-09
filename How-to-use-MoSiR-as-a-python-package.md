<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Comment-utiliser-MoSiR-comme-package-python"><img src = "https://img.shields.io/badge/FR-Version%20française-blue?style=flat-square" height="25" /></a>

If you're using MoSiR as a python package, you have two options: start the web application from a command prompt or use only the calculator function to integrate it directly into one of your projects. 
 
In a command console, you could open the web application by activating the conda environment and entering the command `MoSiR`. The name of the environment must be the one where MoSiR is installed; it doesn't have to be called MoSiR. Alternatively, you can run the `MoSiR.py` file inside the MoSiR package. 

```python
conda activate MoSiR
MoSiR
```

The MoSiR calculator can be used without using the web interface, under the `mosir_calculator.py` file. It can be called within a python script, using the `run_calculator` function, or as a parser in a command prompt by calling the main program.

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

Exemple 3 (cmd):
```cmd
conda activate MoSiR
python mosir_calculator.py -G graph -D input -R report -E export
```

To operate, the calculator needs a `JSON` file for the graph, one for the inputs, one for the report and the path to the output location.

For a new user, it would be advisable to use the Miro interface first, as it automatically generates `JSON` files for the graph, inputs and report. These application-generated files are available in the `Download` tab once you've imported your graph and filled in the `Calculate` tab. These `JSON` files can then be used as a template for the file structure. Example files are also available on the MoSiR Github under `example\Inputs`.

[Next page](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Nomenclature-des-fichiers-JSON) 👈 