<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Comment-utiliser-MoSiR-avec-Miro-et-l'interface-web"><img src = "https://img.shields.io/badge/FR-Version%20française-blue?style=flat-square" height="25" /></a>

<p align = "justify">
The nomenclature recognized by MoSiR is quite simple: it detects shapes such as circles, sticky notes and the arrows between them (and their direction). The user should use circles to illustrate the nodes that make up his graph, and sticky notes to indicate the proportion of flux that will be routed to the next node. A unique name must be assigned to each node. MoSiR automatically removes all unnecessary spaces before, after and between words in a node name. The proportion must be a number followed by a percentage (%). Decimals are shown with a dot, not a comma. A sticky note must be located between two nodes, linked by two arrows in the direction of the flux. A sticky note cannot be used to link several nodes. This means that several links cannot emerge from the same sticky note to join nodes that wish to have the same proportion. Arrows can be linear, wavy or elbow-shaped. The thickness or size of the arrow is also unimportant. Color, however, is important for arrows, nodes and sticky notes.
</p>

![creation_graph](https://github.com/Landry-G/MoSiR_images/blob/main/creation_graph.gif)

<p align = "justify">
Nodes are used as forks where material (flux) can diverge in different proportions. Nodes are therefore used to identify points of interest where information can be extracted. MoSiR calculates three pieces of information at a given time for a node: the quantity of material entering the node (flux in), the quantity of material residing in the node (stock) and finally the quantity of material leaving the node (flux out). It counts all the flows leaving its parents, and multiplies them by the proportion (sticky note) linking the two nodes. If the parent doesn't have the answer to the quantity leaving it, it also questions its parents, and so on.
</p>

<p align = "justify">
With default nodes, material flows into the graph in the same year that an input enters a node at the beginning, so no material accumulates in transient nodes, only the last nodes at the end of the graph end up collecting material indefinitely. MoSiR offers the opportunity to identify nodes as recycling or nodes with a half-life. The purpose of these nodes is to retain the material and then release it in a specific way. Recycling nodes, identified by a green fill color, retain material for 1 year and then release it to its child node(s). For decay nodes, the material released will take into account the half-life time and type of degradation chosen. A decay node is identified by having its outline dotted, regardless of thickness. Details of the different types of degradation are explained in the Guideline section.
</p>

![creation_graph_2](https://github.com/Landry-G/MoSiR_images/blob/main/creation_graph_2.gif)

<p align = "justify">
In this example, three nodes have been identified as degraded: Cardboard, Sawnwood and Panels. The Paper node is a recycling node. Consequently, if 100 tonnes of carbon were delivered to our first Harvested Biomass node at time 1, only 10 tonnes would be recorded as in-flows to our last CO2 emissions node at time 1. By the same token, the CO2 emissions node would have a quantity of 10 tonnes residing (stock) at time 1. In fact, the Bioenergy node is the only one that acts as a transitory node without retaining the material flow, so the material flow passes through it in the same year to flow into the next node. All other nodes have a component that retains the material for a given time. For example, our Paper recycling node holds within it (stock) 20 tonnes of carbon, which will be released (flux out) the following year at the Pulp and paper node. For our other three nodes, no degradation takes place in the same year, so they retain all incoming flows. How much they will release the following year and beyond will depend on the half-life and type of degradation recorded in MoSiR.
</p>

<p align = "justify">
By default, MoSiR will ensure that the amount of material in the graph is always equal to the sum of the inputs in each period. Consequently, all links leaving a node must equal 100%. If the user wishes to represent an additional flow that is not taken into account by the inputs in his graph, the user must identify the link differently using a color code (#17df23). We characterize these links as overflow. For example, the user could represent the creation of N2O when a product is burned, or transport or harvest emissions, if these can be linked to a percentage of material flow. As this carbon is not biogenic carbon, it is counted as an additional flow, i.e. an overflow. In our example, we could determine that for every ton of carbon flowing through our graph, 1% of N2O is created with the Bioenergy node and 5% is created for transport emissions with the input node. For accounting purposes, a node cannot receive a mixture of normal and overflow links. There is no limit to the number of nodes that can receive overflow.
</p>

![creation_graph_3](https://github.com/Landry-G/MoSiR_images/blob/main/creation_graph_3.gif)

To sum up, different types of nodes exist:
* transitory nodes: the material only passes through the node during the same year, without being stored at any point.
* storage nodes: the material passes through the node, but the annual outgoing quantity is defined by the user (decay nodes and recycling nodes).
* Entry nodes: these are the first nodes in a graph to retain information about the user's inputs.
* End nodes: these are the last nodes in a graph to store all incoming flows in stock form.

<p align="justify">  
By default, all nodes are transitory nodes unless they meet certain characteristics. They become entry nodes if no links in the graph enter them (i.e. they have only outgoing links). They become end nodes if no links leave the graph (i.e. they have only incoming links). They are recycling nodes if they are marked in green, or decay nodes if they have a dotted outline. A decay or recycling node cannot be at the beginning (entry node) or at the end of a graph (end node).
</p>

<p align = "justify">
Once your graph has been completed, it can be imported into the MoSiR interface. In short, MoSiR imports your graph from Miro and transforms it into a JSON file that can be interpreted by the calculator. You can then view your simplified graph in MoSiR, download the JSON file directly so that you can import it next time without having to go through Miro, and finally, create your own request to the MoSiR calculator. You'll need to enter the inputs of your entry nodes, the half-life of your decay nodes, the type of degradation of the nodes concerned and the output information you'd like to receive. Essentially, it's a matter of querying the nodes you're interested in, choosing whether you want inflows (flux in), outflows (flux out) or stocks, the cumulative over the requested period and the summation of results if several nodes have been selected. Finally, you can choose the unit of output. MoSiR first asks you for the units of your inputs, so that it can make the necessary transformation. If your nodes contain the name of a gas such as CO2, CO, CH4 or N2O, MoSiR can also transform these quantities of carbon into equivalent tons of CO2 or even radiative forcing. 
</p>

![utilisation_mosir](https://github.com/Landry-G/MoSiR_images/blob/main/utilisation_mosir.gif)

For radiative forcing to be calculated, the gas name must be clearly identified in the node name, e.g. "CH4 dump emissions". The gas name must be in uppercase letters, separated from the rest of the name. Here's a list of examples of names that wouldn't work:
* emission_CO2
* co2 emission
* CO2emission

MoSiR uses data from Levasseur et al (2010), made available via the [dynCO2](https://ciraig.org/index.php/fr/project/dynco2-calculateur-dempreinte-carbone-dynamique/) tool. This is the approach used in the [Regulation](https://www.environnement.gouv.qc.ca/changements/carbone/credits-compensatoires/sequestration-carbone-boisement-reboisement-terres-prive.htm) concerning afforestation and reforestation projects on land in the private domain eligible for the issuance of Québec offset credits. By default, MoSiR uses a global warming potential of 28 for CH4 and 265 for N2O when calculating equivalent tons of CO2. These values can be modified by the user.

<p align = "justify">
For purely ergonomic purposes, it is possible to introduce special nodes into the material flow architecture to better illustrate the notion of ventilation. When imported into MoSiR, these are deleted and the link between the before and after nodes is redone. To do this, the node must be rectangular in shape and positioned before and after two nodes that are in the form of a circle (with their respective sticky note). This means that no two rectangles can follow each other. This is simply to aid notation in Miro, as this information is not retained in MoSiR. Once interpreted by MoSiR, the proportions are readjusted in the graph. For example, a graph in Miro with certain notations might look like this:
</p>

![split_in_miro](https://github.com/Landry-G/MoSiR_images/blob/main/split_in_miro.png)

Once in MoSiR, it is interpreted without the rectangles and the proportions are adjusted:

![split_in_mosir](https://github.com/Landry-G/MoSiR_images/blob/main/split_in_mosir.png)

<p align = "justify">
To facilitate ergonomics, in version 1.1.0 it is now possible to set several proportions in a post-it to change the breakdown of your graph over time. The proportion between two nodes can change values several times, depending on the user's choices. It's important to bear in mind that time 0 exists (and must be specified) and that it's necessary to ensure that all links leaving a node are equal to 100% over the entire simulation. There are two ways of doing this: by writing the proportions as a list, or by associating them with a year.

When you write different proportions separated by commas in list form, e.g. 40%, 50%, 60%, MoSiR deduces that the proportion at time 0 is 40%, that at time 1 is 50% and that at time 2 is 60%. For the rest of the simulation, i.e. from time 2 onwards, MoSiR assumes that the proportion remains at 60%.

Since it can be time-consuming to list all the proportions, it is also possible to associate them with a year. For example, if at time 0 our proportion is 75%, but this becomes 25% at year 20, you could write your reminder like this: 0: 75%, 20: 25%. Again, the different values are separated by a comma, the difference is that you must specify the year before by separating the year and the percentage with a colon (:). It is not possible to mix the two methods. If you associate a proportion with a year, you must do so for all values, starting with year 0.

It's essential to bear in mind that year 0 exists. If, for example, your proportions are 40%, 50%, 60%, but you enter a first input at year 1 in your JSON or interface, then your 40% proportion will never be used. It's a good idea to understand how the flux is retained in your graph (by decay nodes or recycling nodes) or whether it immediately moves on to the next node before entering changing proportions.

Here's an example of both ways of proceeding. It's important to ensure that the sum of outgoing links is 100%.
</p>

![multiple_proportion](https://github.com/Landry-G/MoSiR_images/blob/main/multiple_proportion.png)

> [!NOTE]
> In the current version of MoSiR, it is not possible to import more than one graph at a time. Consequently, when a new graph is imported from Miro or manually from your files, all the old files in memory (graph, import and report JSONs) are deleted. To avoid old JSONs being used on the wrong graph, it was more practical to clean up unnecessary files. It is therefore important, when importing your files manually, to start with your graph file, so as not to delete any import or report JSONs that you'd also like to keep. Importing multiple graphs, or even multiple files at the same time, will be implemented in a later version.

In a nutshell:
* Node: Shape = circle, unique name without comma
* Rectangles are used to annotate the graph between two normal nodes
* Sticky note: Color = light green
* The direction of arrows between nodes is important.
* Overflow arrows: Color = #17df23
* Recycling node: Shape = "circle", Fill color = Green / green (#8fd14f)
* Decay node: Shape = "circle", Border = "dashed
* GHG emissions node: The name of the node must clearly show the desired molecule. Examples: CH4 emissions / CO2 emissions / N2O emissions
</details>

[Next page](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/How-to-use-MoSiR-as-a-python-package) 👈 