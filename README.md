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

---

## Repository structure
├── Expl_NN.ipynb # main notebook (10 cells, run top-to-bottom)
├── README.md
├── report/
│ ├── report.pdf # 12–15-page final report
│ └── presentation.pdf # 10–12 slides
├── checkpoints/ # trained models
│ ├── mlp_relu_seed42.pt
│ ├── mlp_tanh_seed42.pt
│ ├── mlp_swish_seed42.pt
│ ├── mlp_leaky_relu_seed42.pt
│ └── mlp_elu_seed42.pt
├── views/ # extracted views and contexts
│ ├── X_test.npy, y_test.npy, classes.npy
│ ├── {act}O.npy # 43 × 32 — activations
│ ├── {act}W.npy # 6 × 32 — output weights
│ ├── {act}blackbox_pred.npy # 43 — black-box predictions
│ ├── OD{act}{δ}.npy # 43 × 64 — FCA Object Context
│ └── WD{act}{δ}.npy # 6 × 64 — FCA Class Context
└── results/
├── training_summary.csv
├── scaling_svfid.csv
├── scaling_all.csv
├── scaling_vfid.csv
├── scaling_classsep.csv
├── lattice_summary.csv
├── concept_neurons.csv
├── stability_implications.csv
├── implications.csv
├── wd_concepts_.csv
├── MASTER_concept_neuron_class.csv ← main interpretation table
├── step7_surrogates.csv
├── step7_bootstrap.csv
├── step7_shap.csv
├── lattice_fragments/
│ └── {tag}.json / .dot / .png
├── subgroup_discovery/
│ ├── features_to_neurons.csv
│ ├── neurons_to_class.csv
│ ├── features_to_class.csv
│ └── sd_summary.csv
└── interpretability/
├── S1_semantic_neurons.md
├── S2_conditional_probs.csv
├── S3_activation_path.md
├── S4_delta_sweep.csv
├── S4_activation_sweep.csv
└── lattices/
└── lattice_{tag}.png
