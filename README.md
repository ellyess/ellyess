### Ellyess Benmoufok

[![Website](https://img.shields.io/badge/website-ellyess.com-000000?style=for-the-badge)](https://www.ellyess.com)
[![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ellyessbenmoufok/)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0000-0337-5690)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:benmoufok.ellyess@gmail.com)

I build Python tools for wind energy and climate data, and I check them against what was actually
measured. My PhD in Computational Science & Data Science at Imperial College London was co-funded
by Shell, and it was about correcting reanalysis wind data so the power it predicts matches what
wind farms really generate.

- [PyVWF](https://github.com/ellyess/PyVWF) is my library for that correction. It turns ERA5 winds
  into bias-corrected wind power and implements the method from my
  [2024 paper in *Energy*](https://doi.org/10.1016/j.energy.2024.133759). Since the PhD I've
  validated it against observed generation in fifteen regions on four continents, and every
  release is archived on [Zenodo](https://doi.org/10.5281/zenodo.21236619).
- [Wind Generation Sources](https://ellyess.github.io/wind-generation-sources/) lists where to find
  observed wind generation data in 164 countries, with the access route, the licence and the known
  problems for each source. I spent a lot of my PhD finding these, so I published the list. I've
  reviewed 15 entries myself so far, and the site marks which.
- [pypsa-eur-wind](https://github.com/ellyess/pypsa-eur-wind) is my fork of the PyPSA-Eur energy
  system model. It adds wake losses (where turbines slow the wind for the ones behind them),
  PyVWF's correction, and a way to model offshore wind at a finer resolution than the grid network.
- [WGAN-Regression](https://github.com/ellyess/WGAN-Regression) is the code from my MSc project,
  later published as MOR-GANs in *Applied Sciences*. I've since extended it and benchmarked it
  against newer methods, and the README says where they beat it.

Since mid-2026 I've built much of my new code with Claude Code. I make the scientific decisions
and every release myself.

I'm looking for Python modelling work at a small company, in any field. Weather and energy are
where my background is, and I'm keen to take the same methods to new problems. I'm based in London
and happy with remote or hybrid.
