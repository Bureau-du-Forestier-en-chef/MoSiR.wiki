<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Type-de-d%C3%A9gradation"><img src = "https://img.shields.io/badge/FR-Version%20française-blue?style=flat-square" height="25" /></a>

##### [Degradation methematics](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/issues/2) (In french at the moment)
<p align="justify">
In its preliminary version, MoSiR could only handle the degradation of wood products in one way, via a first-order (exponential) degradation based on a half-life supplied by the user (IPCC methodology). The literature is clear on the relevance of using such degradation mechanics for large product families grouping a complex set of end products (sawmilling, pulp and paper, panels, etc.). The premise of first-order decay is that the rate of removal from a reservoir is proportional to the quantity of elements in it. The consequence of this assumption is that a significant proportion of wood products are taken out of service in the first few years after being put on the market, when the rate of decay is at its highest. If the architecture of the user's material flow is more detailed than simply the major product families, it may be appropriate to use a different degradation mechanism. Indeed, if it's true that a particular product degrades with a certain probability at different times, this probability should be higher as the product approaches its initially predicted lifetime.
</p>
<p align="justify">
MoSiR gives you the option of choosing your degradation equation (exponential, gamma, chi-square or custom). Each of these equations can be represented as a gamma distribution by adjusting the alpha and beta parameters. If the user wishes to have an exponential (alpha = 1), gamma (beta = 1) or chi-square (beta = 2) decay, he/she must specify the desired half-life time for MoSiR to calculate the missing alpha or beta. If the user wishes to parameterize his own degradation equation, he can then choose the option of manually entering the desired alpha and beta parameters. 
</p>

An Excel file for manually determining alpha and beta is available under `MoSiR\gamma_distribution\gamma_decay.xlsx` both in GitHub and in the portable application. 

Degradation calculation in Python is performed using the `Scipy` package in the `stats` module and the `gamma.cdf` function. See [documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.gamma.html) for more details.

[Next page](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/D%C3%A9veloppements-futurs) 👈