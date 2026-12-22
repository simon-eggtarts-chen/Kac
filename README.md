# Kac's Drum

**Can one hear the shape of a drum? Yes, if struck hard enough.**

An interactive visualization tool written for the paper

> S. Chen and X. R. Wang, *Can one hear the shape of a drum? Yes, if struck hard enough*,
> [arXiv:2612.29008](https://arxiv.org/abs/2612.29008).

**Try it:** https://simon-chen-tacos.github.io/Kac/web/  
It runs entirely in your browser; there is nothing to install.

## The idea

In 1966, Mark Kac asked whether the resonant frequencies of a drum determine its shape. In 1992, Gordon, Webb and Wolpert showed that, in general, they do not. However, the resonant frequencies describe the drum only in the linear regime, akin to tapping the drum lightly. In this regime, the normal modes vibrate independently of one another. Strike the drum harder and the modes begin to interact. Like the resonant frequencies, these mode couplings are also audible, and they contain information about the shape beyond the spectrum. Indeed, we show that the resonant frequencies together with the mode couplings determine the shape of a drum up to rigid motion. Kac's drum can be heard if one also listens to how its modes interact.

## What you can do

1. **Draw** the drum: a polygon, a smooth shape with holes, a formula r = f(θ), or by hand.
2. **Listen**: watch and listen to each resonant mode, or tap anywhere on the drum to hear how it sounds. Turn on a φ³ or φ⁴ interaction to see the energy move between the modes.
3. **Rebuild**: given only the resonant frequencies and the mode coupling strengths, the app reconstructs the drum and draws it on top of the original.

## How the app differs from the paper

The paper's reconstruction procedure is exact but requires infinite data, namely every eigenvalue and every mode coupling strength. Because the app computes only the first N modes (40 by default), Rebuild cannot be exact. However, it follows the paper's procedure as closely as finite data allow. Using only the first N Dirichlet eigenvalues {ωₖ} and the vertex coefficients {Λᵢⱼₖ} or {Λᵢⱼₖₗ} in an eigenbasis of the Laplacian, it:

- estimates the coupling constant λ;
- finds states concentrated near single points of the drum;
- measures distances between those points with the heat kernel;
- places the points in the plane;
- estimates each point's distance to the edge.

Rebuild's resolution is set by the shortest wavelength in the data, $`2\pi/\sqrt{\omega_N}`$. Sharp corners therefore come out rounded. Adding modes improves reconstruction accuracy. We are currently developing a stable finite-data version of the paper's reconstruction procedure. Suggestions and improvements are welcome.

## Running it locally

The website needs nothing installed. Running the app locally with native Python is faster,
especially for Rebuild with many modes, and works offline. It needs Python 3 with numpy and
scipy:

```
cd web
python -m pip install -r requirements.txt
python serve.py
```

This opens http://127.0.0.1:8000. On Windows you can double-click `web/run_windows.bat`
instead. The solver, the reconstruction and every control are documented in
[web/README.md](web/README.md).

## Related work

This project was developed independently of [Eigendrum](https://eigendrum.com). I've been working on this idea with Achim Kempf since September 2024, please don't sue me.

## Citing

```bibtex
@misc{ChenWang2026,
  author        = {Chen, Simon and Wang, Xuzhu Ruth},
  title         = {Can one hear the shape of a drum? Yes, if struck hard enough},
  year          = {2026},
  eprint        = {2612.29008},
  archivePrefix = {arXiv}
}
```

## License

Copyright (C) 2026 Simon Chen and Xuzhu (Ruth) Wang.

The code is released under the [GNU Affero General Public License v3.0](LICENSE).

Third-party code:

- [three.js](https://threejs.org) (MIT, in `web/vendor/`)
- [Eigen](https://eigen.tuxfamily.org) (MPL 2.0, compiled into the C++ core)
