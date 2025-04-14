Welcome to the UMF_proxy wiki!

The code zlsd.py (or zlsd.ipynb if you prefer notebooks) calculates $\alpha\text{B}^2$, a proxy of the unsigned magnetic flux.

The approach is described here:
[Lienhard et al. 2023]( https://doi.org/10.48550/arXiv.2305.03522).

The proxy was extracted from Sun-as-a-star observations from HARPS-N ([Collier Cameron et al. 2019](https://arxiv.org/abs/1904.12186), [Dumusque et al. 2021](https://arxiv.org/abs/2009.01945)).

More information on unsigned magnetic flux from the Sun:
[Haywood et al 2022](https://arxiv.org/abs/2005.13386).

The code provided in this repository uses the same data preprocessing and cleaning approach as [MM-LSD](https://github.com/florian-lienhard/MM-LSD).
To run it, you need UMF-proxy and MM-LSD in the same directory. The code in UMF-proxy will access the data, data products, and functions from MM-LSD. More information is provided in the [MM-LSD wiki](https://github.com/florian-lienhard/MM-LSD/wiki).

