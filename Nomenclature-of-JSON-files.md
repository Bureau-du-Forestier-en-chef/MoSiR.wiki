<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Nomenclature-des-fichiers-JSON"><img src = "https://img.shields.io/badge/FR-Version%20française-blue?style=flat-square" height="25" /></a>

MoSiR's calculator must read JSON files in order to function. When using MoSiR as a python package, you need to manually build your JSON files to use the calculator. The interface takes care of translating user input into JSON files. Example files are available on MoSiR's GitHub in the folder Example\Inputs.

### JSON of a graph
  
<p align = "justify">
This file corresponds to the architecture of the graph entitled "Example", where the various nodes are listed along with the links that unite them. The JSON of a graph contains two elements, the nodes and the edges for links. Nodes must have in their identification whether they are "Decay" or "Recycling" nodes. A value of 1 indicates true and 0 false. It also includes the "Name" value for the node name. Parameters X and Y are required only for graph representation in the "Visualiser" tab, and are not mandatory for calculator operation.
As with nodes, edges need a unique identifier. They must also indicate the ID of the starting node ("From"), the destination node ("To"), the value of the proportion between the two nodes (as in the sticky note) and finally whether the link represents an overflow.
</p>

```python
{"Example": {
    "Nodes": {
        "3458764587538487559": {"Decay": 0.0, "Recycling": 0.0, "Name": "Harvested Biomass", "X": 26.701898713591437, "Y": 3.3576111566610507},
        "3458764587538487696": {"Decay": 0.0, "Recycling": 0.0, "Name": "Bioenergy", "X": -20.19091306853244, "Y": 91.71689645927935}, 
        "3458764587538487757": {"Decay": 1.0, "Recycling": 0.0, "Name": "Sawnwood", "X": 70.81067882957957, "Y": 93.39464574168575}, 
        "3458764588334537989": {"Decay": 1.0, "Recycling": 0.0, "Name": "Panels", "X": 153.30363112909865, "Y": 93.39464574168575}, 
        "3458764588334842655": {"Decay": 0.0, "Recycling": 0.0, "Name": "Pulp and paper", "X": -114.66729954440402, "Y": 82.55066120106224}, 
        "3458764589415389392": {"Decay": 0.0, "Recycling": 1.0, "Name": "Paper", "X": -147.6324664370354, "Y": 165.27170910387878}, 
        "3458764589415389517": {"Decay": 1.0, "Recycling": 0.0, "Name": "Cardboard", "X": -83.6646439206778, "Y": 165.2717091038788}, 
        "3458764589415568694": {"Decay": 0.0, "Recycling": 0.0, "Name": "CO2 emissions", "X": 31.152383917995785, "Y": 196.5982848315821}, 
        "3458764589440023607": {"Decay": 0.0, "Recycling": 0.0, "Name": "N2O emissions", "X": -173.10597116864838, "Y": 214.3073884988823}, 
        "3458764589440023795": {"Decay": 0.0, "Recycling": 0.0, "Name": "CO2 emissions from transport", "X": 195.01250871795216, "Y": 226.1905946133448}}, 
    "Edges": {
        "3458764587538487668": {"From": 3458764587538487559, "To": 3458764587538487696, "Values": [0.1], "Overflow": 0.0}, 
        "3458764587538487714": {"From": 3458764587538487559, "To": 3458764587538487757, "Values": [0.25], "Overflow": 0.0}, 
        "3458764588334405790": {"From": 3458764587538487559, "To": 3458764588334537989, "Values": [0.25], "Overflow": 0.0}, 
        "3458764588334842572": {"From": 3458764587538487559, "To": 3458764588334842655, "Values": [0.4], "Overflow": 0.0}, 
        "3458764589415257576": {"From": 3458764588334842655, "To": 3458764589415389392, "Values": [0.5], "Overflow": 0.0}, 
        "3458764589415257805": {"From": 3458764588334842655, "To": 3458764589415389517, "Values": [0.5], "Overflow": 0.0}, 
        "3458764589415568107": {"From": 3458764587538487696, "To": 3458764589415568694, "Values": [1.0], "Overflow": 0.0}, 
        "3458764589415568353": {"From": 3458764587538487757, "To": 3458764589415568694, "Values": [1.0], "Overflow": 0.0}, 
        "3458764589415568421": {"From": 3458764588334537989, "To": 3458764589415568694, "Values": [1.0], "Overflow": 0.0}, 
        "3458764589415568549": {"From": 3458764589415389517, "To": 3458764589415568694, "Values": [1.0], "Overflow": 0.0}, 
        "3458764589418842780": {"From": 3458764589415389392, "To": 3458764588334842655, "Values": [1.0], "Overflow": 0.0}, 
        "3458764589440023587": {"From": 3458764587538487696, "To": 3458764589440023607, "Values": [0.01], "Overflow": 1.0}, 
        "3458764589440023736": {"From": 3458764587538487559, "To": 3458764589440023795, "Values": [0.05], "Overflow": 1.0}}
    }
}
```
### JSON of inputs

<p align = "justify">
This JSON contains 3 pieces of information: the input flow into our first nodes (Inputs), the decay values for our relevant nodes (Decay) and the units of our inputs. Firstly, for validation purposes and for future implementations, we need to indicate here the name of the graph concerned (Example) to ensure correct linking between the various JSON files. For inputs, we need to enter the node into which these flows will enter, "Harvested Biomass" in our case, and the various times associated with a value. This node (Harvested Biomass) must be an input node, i.e. one with no incoming links. In this example, it would have been possible to enter a year 0. If no year is entered, MoSiR returns 0 as the value.
</p>
<p align = "justify">
Secondly, we need to list all degradation values for our decay nodes here. All nodes identified by a dotted outline should be listed here. After mentioning the name of the graph, we write the names of all nodes with a degradation. For each node, the type of degradation and a value must be indicated. The user has 4 choices: Exponential, Gamma, Chi-square or Custom. For the first three choices (Exponential, Gamma, Chi-square), it is necessary to indicate the half-life time associated with this degradation (in years). If the degradation type is customizable ("Custom"), the user must enter an "alpha" and "beta" value for MoSiR to be able to calculate the degradation. More information on degradation types can be found in the next section. Finally, the unit type for input streams must be indicated. The user can choose between kilogram of carbon ("kgC") or ton of carbon ("tC"). It is necessary to specify the units so that MoSiR can properly calculate certain unit transformations.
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
### JSON of report
<p align = "justify">
Finally, the third and last JSON file is for the calculator (report). In this file, several items of information are required. It contains the information needed to produce the outputs, the GWP values (useful in the transformation into tCO2eq), the simulation horizon (100 years in our case), and the type of file produced for the results (only csv available for the moment in the interface, but can be in JSON in the python package).
</p>
<p align = "justify">
In the case of output information, the name of the graph should be mentioned first. Subsequently, you can list as many output requests as you like, as long as each one is identified by a unique name with no spaces (Output_1, Output_2 and Output_3 in this case). For each output, five items of information must be listed: 	
</p>

* Node names in list format: ["Name 1", "Name 2", "Name 3"]
* The type of flow (Flux in, Flux out or Stock).
* Whether results are presented cumulatively (true) or annually (false)
* Whether results are aggregated by node ("Per node") or combined ("Combined")
* Units for outgoing results ("kgC", "tC", "w/m2", "tCO2eq").

If results units are in w/m2 or tCO2eq, a gas name must be present in each node listed (CO2, CO, N2O, CH4).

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

[Next page](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Type-de-d%C3%A9gradation) 👈 