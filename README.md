# Expl_NN_FCA
HomeTask
# Conceptual Views for Global Interpretation of Neural Networks

Post-hoc, global, symbolic explanation of a neural network on the **UCI Glass**
classification dataset, following the framework of **Hirth & Hanika (2025)**.

We train 5 MLPs that differ only in the last-hidden-layer activation
(ReLU / Tanh / Swish / LeakyReLU / ELU), extract the **many-valued conceptual
view** `(O, W)`, discretise it into the **symbolic conceptual view**
`V_D = (O_D, W_D)`, build **constrained concept lattices**, mine
**implications**, run **subgroup discovery** to link neurons with
human-readable features, and compare the symbolic representation against
`raw_X` baselines on 7 surrogates.

---

## Research question

> Can a neural network be explained globally, post-hoc, and without retraining
> by representing its last-hidden-layer activations and output-layer weights
> as a pair of FCA contexts?

---

## Dataset & architecture

| Property | Value |
|---|---|
| Dataset | UCI Glass (`uciml/glass`) — 214 objects, 9 features, 6 classes `[1, 2, 3, 5, 6, 7]` |
| Class distribution | 1: 70 · 2: 76 · 3: 17 · 5: 13 · 6: 9 · 7: 29 |
| Split | Stratified 80/20, `random_state=42` → 171 train / 43 test |
| Architecture | MLP `9 → 32 → 6`, **518 parameters** |
| Activations compared | `relu`, `tanh`, `swish` (SiLU), `leaky_relu` (α=0.1), `elu` |
| Optimizer | Adam, `lr=1e-3`, `weight_decay=1e-4`, 300 epochs, batch 32 |
| Loss | CrossEntropy with balanced class weights |
