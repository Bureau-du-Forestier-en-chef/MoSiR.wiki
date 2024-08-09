<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/En-bref"><img src = "https://img.shields.io/badge/FR-Version%20française-blue?style=flat-square" height="25" /></a>


<p align = "justify">
MoSiR has two components: a calculator and a web interface. MoSiR is basically a calculator in the form of a Python package. An application using a web interface has been created to facilitate its use without having to use Python. The MoSiR interface uses the Miro platform to facilitate the creation of wood product networks. 
</p>

[Miro](https://miro.com/fr/) is an online application that enables users to work on whiteboards, facilitating collaborative processes such as project management and mapping. 

<p align = "justify">
MoSiR is able to read a Miro table and extract the information needed to build a graph (a network of nodes attached by edges). The user can build a graph in Miro that can contain as many nodes as desired, some of which can manage recycling or degradation according to an exponential, gamma or chi-square distribution. In this application, the user can import the desired graph from Miro or from his or her computer, and then issue a command to the MoSiR calculator. It can calculate 3 items of information: the flow of material into a node (flux in), the flow of material out of a node (flux out), and the material remaining in the node (stock). You can enter inputs for starting nodes, half-life times for degradation nodes and the information you wish to extract. Essentially, it's a matter of querying the nodes you're interested in, choosing whether you want inflows, outflows or stocks, the cumulative over the requested period and the summation of results if several nodes have been selected. Finally, you can choose the output unit format. MoSiR first asks you for the units of your inputs, so that it can make the necessary transformation. If you enter the name of a gas in one of your nodes, such as CO2, CO, CH4 or N2O, MoSiR can also transform the associated quantities into equivalent tons of CO2 or even radiative forcing.
</p>

Further details are available in the [Guidelines](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Guidelines) section.


 ![mosir_example](https://github.com/Landry-G/MoSiR_images/blob/main/mosir_example.gif)

[Next page](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/MoSiR-installation) 👈 