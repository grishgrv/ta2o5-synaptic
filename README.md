# Ta2O5 Synaptic Device — Interactive Lab

An interactive, instrument-panel-style visualization of a dual-metal-gate Ta2O5/IGZO
synaptic transistor. Built from the equations and tabulated data (Tables I–IV) reported
in the source paper, it lets you explore:

- **CH1** — Amplitude-dependent EPSC (short-term potentiation)
- **CH2** — Paired-pulse facilitation (PPF)
- **CH3** — Long-term potentiation (LTP)
- **CH4** — Synaptic depression
- **CH5** — STDP pulse-train potentiation
- **CH6** — Potentiation ↔ depression conductance cycle
- **CH7** — Literature benchmark comparison (Table IV)

## Live demo
Open `index.html` directly in a browser, or deploy the repo with GitHub Pages
(Settings → Pages → Deploy from branch → `main` / root).

## Citation
Adapted from: [Author names], "Power-Constrained Ta2O5 Synaptic Device for Scalable
Neuromorphic Architecture with Enhanced Performance."

## Note
This tool reproduces the paper's own reported equations and table values for
visualization purposes — it is not a new simulation or experimental result. EPSC, PPF,
and STDP-train traces are physically-motivated curve fits anchored to the paper's
summary numbers, since raw time-series data wasn't published; LTP, depression, and
benchmark readouts use the paper's table values directly.
