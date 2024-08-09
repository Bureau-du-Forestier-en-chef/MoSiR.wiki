<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/D%C3%A9veloppements-futurs"><img src = "https://img.shields.io/badge/FR-Version%20française-blue?style=flat-square" height="25" /></a>

<p align="justify">
MoSiR is now operational, but developments are still underway to improve the tool's capabilities and ergonomics, and thus maximize its potential for use by as many people as possible. If, in the course of using MoSiR, you, as a user, perceive a potential improvement, don't hesitate to share your idea in the GitHub discussion section. Here is a list of future enhancements that will be added to MoSiR (in french at the moment):
</p>

- [x] Degradation methematics [#2](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/2)
- [ ] Sensivity analysis (Monte-Carlo) [#39](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/39)
- [ ] MoSiR ergonomics [#37](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/37) [#35](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/35) [#14](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/14) [#43](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/43)

Share your ideas and suggestions  ! :point_right: [Discussions](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/discussions)


	
#### [Analyse sensibilité/Incertitudes (Monte-Carlo)](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/39)
<p align="justify">
At the moment MoSiR requires user-specified values, offering little flexibility to take into account the uncertainties associated with these data. 
A development project is therefore envisaged to integrate Monte-Carlo simulations, enabling potential results to be estimated taking into account the uncertainties associated with the values, certainly in the form of user-defined confidence intervals. 
The project also aims to make sensitivity analysis easier for the user, by speeding up the process.
</p>

Other ideas have been raised, but are not currently listed as [Issues] to be implemented in the near future.

- __White board Teams/other__ <br>
	In version 1.0 of MoSiR, reading and translating a material flow architecture is only possible using the Miro application. In order not to be left without a solution should Miro's accessibility policy change, it should be possible in a later version of MoSiR to use other similar applications, in particular the whiteboards of Teams (the application used at BFEC).

- __Management of other GHGs__ <br>
  	By default in version 1.0, MoSiR is capable of accounting for the following greenhouse gases in tCO2eq and W/m2: CO2 / CH4 / N2O.
Should these three GES be sufficient for the vast majority of users, additions can be made to suit specific needs.

- __Optimizing the use of wood products__ <br>
  	In version 1.0, MoSiR is only a tool for tracking the fate of materials in a flow architecture, while at the same time providing a carbon and/or climate reading of GHG emissions.
MoSiR requires information to be requested from the user in order to function correctly. However, starting from a basic architecture and the imposition of constraints, it may be relevant to enable the tool to establish the material flows most likely to meet an emissions target set by the user, MoSiR would thus be capable of linear programming optimization.

[Next page](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Signaler-une-erreur) 👈
	