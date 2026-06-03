# Radial Diffusion PINN

A Physics-Informed Neural Network (PINN) that infers the radial diffusion coefficient $D(x)$ in the radiation-belt Fokker-Planck equation, using Phase Space Density (PSD) observations from NASA Van Allen Probes data.

![Observed PSD field used as training data](figures/input_psd.png)

## What this project does

Given the observed PSD $u(x,t)$ on a uniform space-time grid (50 x 2000), the goal is to recover the diffusion coefficient $D(x)$ that governs the diffusion equation:

$$
\frac{\partial u(x,t)}{\partial t} = \frac{\partial}{\partial x}\!\left( D(x)\, \frac{\partial u(x,t)}{\partial x} \right).
$$

Characterising $D(x)$ is an open problem in space physics: the standard approach is to estimate it from physical models of wave-particle interactions, which carry significant uncertainty. This project takes a data-driven route, inferring $D(x)$ directly from the observed PSD evolution using two coupled neural networks trained with a combined data + physics loss.

## Approach

Two networks are trained jointly:

- **$u_\theta(x,t)$** — fully connected, 4 hidden layers of 64 units with tanh activations, approximates the PSD on the space-time grid.
- **$D_\phi(x)$** — smaller network, 3 hidden layers of 32 units, sigmoid output to enforce positivity and an upper bound. Function of $x$ only.

The loss combines a **data term** (normalised MSE in log-space, because the PSD spans several orders of magnitude) with a **physics term** (the residual of the PDE evaluated on collocation points).

Training is done in two phases:

1. **Pretrain $u_\theta$** on data loss only, so it learns a reasonable PSD field before the physics constraint kicks in.
2. **Joint training** of both networks with the combined data + physics loss.

## Results

The trained PINN recovers a smooth, monotonic $D(x)$ that, when plugged into a numerical PDE solver, reproduces the observed PSD field with good accuracy.

![Predicted u(x,t) and recovered D(x)](figures/pinn_predictions.png)

The figure above shows the network's reconstruction of the PSD field (left) and the recovered diffusion coefficient (right) as a function of $x$.

### Sanity check: numerical solver vs observations

To verify the inferred $D(x)$ is physically sensible, it is fed back into a numerical PDE solver. The solver-driven reconstruction is compared against the original observations:

![Comparison: observed PSD vs solver output using recovered D(x)](figures/comparison.png)

The agreement is close, confirming that the recovered $D(x)$ is consistent with the observed dynamics.

## Repo structure

```
radial-diffusion-pinn/
├── README.md
├── LICENSE
├── requirements.txt
├── notebook/
│   └── radial_diffusion_pinn.ipynb
├── data/
│   ├── Data_final_project.csv
│   └── README.md
└── figures/
    ├── input_psd.png
    ├── pinn_predictions.png
    └── comparison.png
```

## How to reproduce

```bash
git clone https://github.com/GonzaloGuerrero132026/radial-diffusion-pinn.git
cd radial-diffusion-pinn
pip install -r requirements.txt
jupyter notebook notebook/radial_diffusion_pinn.ipynb
```

The notebook reads `data/Data_final_project.csv` (5.8 MB, included in the repo) and writes its predicted $D(x)$ to `notebook/D_prediction.csv`. A full end-to-end run on a CPU takes a few minutes for pretraining and roughly 10 to 20 minutes for the full PINN training.

## About

- **Author:** Gonzalo Roberto Guerrero Pichén

## License

[MIT](LICENSE), see `LICENSE` for the full text. The Van Allen Probes data is publicly available from NASA; see `data/README.md` for source and citation.
