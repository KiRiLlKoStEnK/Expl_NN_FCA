# Step 6 — Subgroup Discovery (pysubgroup 0.9.0)

## Human-readable features
- `RI` → `high_RI` / `low_RI` (median)
- `Na` → `high_Na` / `low_Na` (median)
- `Mg` → `high_Mg` / `low_Mg` (median)
- `Al` → `high_Al` / `low_Al` (median)
- `Si` → `high_Si` / `low_Si` (median)
- `K` → `high_K` / `low_K` (median)
- `Ca` → `high_Ca` / `low_Ca` (median)
- `Ba` → `has_Ba` / `no_Ba` (zero)
- `Fe` → `has_Fe` / `no_Fe` (zero)

## Summary

| tag | act | dO | feat→neuron | neuron→class | feat→class |
|---|---|---|---|---|---|
| tanh_zero | tanh | zero | 50 | 30 | 15 |
| leaky_relu_median | leaky_relu | median | 50 | 30 | 15 |
| relu_pn_median | relu | pn_median | 50 | 30 | 15 |
| swish_pn_median | swish | pn_median | 50 | 30 | 15 |
| elu_zero | elu | zero | 50 | 30 | 15 |

## Top-10 features → neuron per config

### tanh_zero

- `NOT low aluminum (Al), and no iron (Fe)  ⇒  neuron 13 active (strongest class 1)  [conf=0.93, base=0.42, sup=0.33, n+=52]`
- `high aluminum (Al), and NOT contains iron (Fe)  ⇒  neuron 13 active (strongest class 1)  [conf=0.93, base=0.42, sup=0.33, n+=52]`
- `high aluminum (Al), NOT low aluminum (Al), and NOT contains iron (Fe)  ⇒  neuron 13 active (strongest class 1)  [conf=0.93, base=0.42, sup=0.33, n+=52]`
- `high aluminum (Al), NOT contains iron (Fe), and no iron (Fe)  ⇒  neuron 13 active (strongest class 1)  [conf=0.93, base=0.42, sup=0.33, n+=52]`
- `high aluminum (Al), and no iron (Fe)  ⇒  neuron 13 active (strongest class 1)  [conf=0.93, base=0.42, sup=0.33, n+=52]`
- `NOT contains iron (Fe), NOT low aluminum (Al), and no iron (Fe)  ⇒  neuron 13 active (strongest class 1)  [conf=0.93, base=0.42, sup=0.33, n+=52]`
- `high aluminum (Al), NOT low aluminum (Al), and no iron (Fe)  ⇒  neuron 13 active (strongest class 1)  [conf=0.93, base=0.42, sup=0.33, n+=52]`
- `NOT contains iron (Fe), and NOT low aluminum (Al)  ⇒  neuron 13 active (strongest class 1)  [conf=0.93, base=0.42, sup=0.33, n+=52]`
- `NOT low aluminum (Al)  ⇒  neuron 13 active (strongest class 1)  [conf=0.71, base=0.42, sup=0.50, n+=60]`
- `high aluminum (Al)  ⇒  neuron 13 active (strongest class 1)  [conf=0.71, base=0.42, sup=0.50, n+=60]`

### leaky_relu_median

- `NOT contains iron (Fe), and no iron (Fe)  ⇒  neuron 22 active (strongest class 3)  [conf=0.90, base=0.67, sup=0.65, n+=100]`
- `NOT contains iron (Fe)  ⇒  neuron 22 active (strongest class 3)  [conf=0.90, base=0.67, sup=0.65, n+=100]`
- `no iron (Fe)  ⇒  neuron 22 active (strongest class 3)  [conf=0.90, base=0.67, sup=0.65, n+=100]`
- `NOT high magnesium (Mg), high calcium (Ca), and NOT low calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.71, base=0.30, sup=0.33, n+=40]`
- `low magnesium (Mg), high calcium (Ca), and NOT high magnesium (Mg)  ⇒  neuron 8 active (strongest class 1)  [conf=0.71, base=0.30, sup=0.33, n+=40]`
- `NOT high magnesium (Mg), and high calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.71, base=0.30, sup=0.33, n+=40]`
- `low magnesium (Mg), high calcium (Ca), and NOT low calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.71, base=0.30, sup=0.33, n+=40]`
- `low magnesium (Mg), and high calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.71, base=0.30, sup=0.33, n+=40]`
- `NOT high magnesium (Mg), low magnesium (Mg), and NOT low calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.71, base=0.30, sup=0.33, n+=40]`
- `NOT high magnesium (Mg), and NOT low calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.71, base=0.30, sup=0.33, n+=40]`

### relu_pn_median

- `low magnesium (Mg), and NOT low calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.77, base=0.34, sup=0.33, n+=43]`
- `NOT high magnesium (Mg), and NOT low calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.77, base=0.34, sup=0.33, n+=43]`
- `NOT high magnesium (Mg), NOT low calcium (Ca), and low magnesium (Mg)  ⇒  neuron 8 active (strongest class 1)  [conf=0.77, base=0.34, sup=0.33, n+=43]`
- `low magnesium (Mg), and high calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.77, base=0.34, sup=0.33, n+=43]`
- `low magnesium (Mg), high calcium (Ca), and NOT low calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.77, base=0.34, sup=0.33, n+=43]`
- `NOT high magnesium (Mg), and high calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.77, base=0.34, sup=0.33, n+=43]`
- `low magnesium (Mg), high calcium (Ca), and NOT high magnesium (Mg)  ⇒  neuron 8 active (strongest class 1)  [conf=0.77, base=0.34, sup=0.33, n+=43]`
- `NOT high magnesium (Mg), NOT low calcium (Ca), and high calcium (Ca)  ⇒  neuron 8 active (strongest class 1)  [conf=0.77, base=0.34, sup=0.33, n+=43]`
- `no iron (Fe)  ⇒  neuron 22 active (strongest class 3)  [conf=0.71, base=0.50, sup=0.65, n+=79]`
- `NOT contains iron (Fe)  ⇒  neuron 22 active (strongest class 3)  [conf=0.71, base=0.50, sup=0.65, n+=79]`

### swish_pn_median

- `high sodium (Na), and NOT low sodium (Na)  ⇒  neuron 6 active (strongest class 5)  [conf=0.86, base=0.50, sup=0.49, n+=72]`
- `high sodium (Na)  ⇒  neuron 6 active (strongest class 5)  [conf=0.86, base=0.50, sup=0.49, n+=72]`
- `NOT low sodium (Na)  ⇒  neuron 6 active (strongest class 5)  [conf=0.86, base=0.50, sup=0.49, n+=72]`
- `NOT low sodium (Na)  ⇒  neuron 5 active (strongest class 1)  [conf=0.80, base=0.50, sup=0.49, n+=67]`
- `high sodium (Na)  ⇒  neuron 5 active (strongest class 1)  [conf=0.80, base=0.50, sup=0.49, n+=67]`
- `high sodium (Na), and NOT low sodium (Na)  ⇒  neuron 5 active (strongest class 1)  [conf=0.80, base=0.50, sup=0.49, n+=67]`
- `NOT high potassium (K), and NOT low sodium (Na)  ⇒  neuron 6 active (strongest class 5)  [conf=0.90, base=0.50, sup=0.36, n+=56]`
- `high sodium (Na), low potassium (K), and NOT low sodium (Na)  ⇒  neuron 6 active (strongest class 5)  [conf=0.90, base=0.50, sup=0.36, n+=56]`
- `high sodium (Na), and low potassium (K)  ⇒  neuron 6 active (strongest class 5)  [conf=0.90, base=0.50, sup=0.36, n+=56]`
- `high sodium (Na), no iron (Fe), and NOT low sodium (Na)  ⇒  neuron 6 active (strongest class 5)  [conf=0.90, base=0.50, sup=0.36, n+=56]`

### elu_zero

- `NOT contains iron (Fe), and no iron (Fe)  ⇒  neuron 22 active (strongest class 3)  [conf=0.88, base=0.64, sup=0.65, n+=98]`
- `NOT contains iron (Fe)  ⇒  neuron 22 active (strongest class 3)  [conf=0.88, base=0.64, sup=0.65, n+=98]`
- `no iron (Fe)  ⇒  neuron 22 active (strongest class 3)  [conf=0.88, base=0.64, sup=0.65, n+=98]`
- `high sodium (Na)  ⇒  neuron 5 active (strongest class 1)  [conf=0.69, base=0.40, sup=0.49, n+=58]`
- `high sodium (Na), and NOT low sodium (Na)  ⇒  neuron 5 active (strongest class 1)  [conf=0.69, base=0.40, sup=0.49, n+=58]`
- `NOT low sodium (Na)  ⇒  neuron 5 active (strongest class 1)  [conf=0.69, base=0.40, sup=0.49, n+=58]`
- `high aluminum (Al), and no iron (Fe)  ⇒  neuron 13 active (strongest class 1)  [conf=0.95, base=0.53, sup=0.33, n+=53]`
- `NOT low aluminum (Al), and no iron (Fe)  ⇒  neuron 13 active (strongest class 1)  [conf=0.95, base=0.53, sup=0.33, n+=53]`
- `high aluminum (Al), NOT low aluminum (Al), and NOT contains iron (Fe)  ⇒  neuron 13 active (strongest class 1)  [conf=0.95, base=0.53, sup=0.33, n+=53]`
- `NOT contains iron (Fe), no iron (Fe), and high aluminum (Al)  ⇒  neuron 13 active (strongest class 1)  [conf=0.95, base=0.53, sup=0.33, n+=53]`

## Top-10 neurons → class per config

### tanh_zero

- `NOT neuron 0 active, NOT neuron 7 active, and NOT neuron 9 active  ⇒  class 1  [conf=0.68, base=0.33, sup=0.40, n+=46]`
- `neuron 26 active, NOT neuron 0 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.68, base=0.33, sup=0.40, n+=46]`
- `NOT neuron 0 active, NOT neuron 15 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.68, base=0.33, sup=0.40, n+=46]`
- `NOT neuron 0 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.67, base=0.33, sup=0.40, n+=46]`
- `neuron 18 active, NOT neuron 0 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.67, base=0.33, sup=0.40, n+=46]`
- `NOT neuron 0 active, NOT neuron 7 active, and NOT neuron 16 active  ⇒  class 1  [conf=0.67, base=0.33, sup=0.40, n+=46]`
- `NOT neuron 0 active, NOT neuron 8 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.68, base=0.33, sup=0.39, n+=45]`
- `NOT neuron 0 active, NOT neuron 7 active, and neuron 14 active  ⇒  class 1  [conf=0.68, base=0.33, sup=0.39, n+=45]`
- `NOT neuron 0 active, NOT neuron 15 active, and neuron 14 active  ⇒  class 1  [conf=0.68, base=0.33, sup=0.39, n+=45]`
- `neuron 11 active, NOT neuron 0 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.68, base=0.33, sup=0.39, n+=45]`

### leaky_relu_median

- `NOT neuron 7 active, NOT neuron 16 active, and neuron 11 active  ⇒  class 1  [conf=0.66, base=0.33, sup=0.39, n+=44]`
- `NOT neuron 23 active, neuron 11 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.61, base=0.33, sup=0.45, n+=47]`
- `NOT neuron 7 active, NOT neuron 9 active, and neuron 11 active  ⇒  class 1  [conf=0.55, base=0.33, sup=0.56, n+=52]`
- `NOT neuron 7 active, neuron 11 active, and NOT neuron 15 active  ⇒  class 1  [conf=0.60, base=0.33, sup=0.45, n+=46]`
- `NOT neuron 7 active, NOT neuron 16 active, and NOT neuron 8 active  ⇒  class 1  [conf=0.68, base=0.33, sup=0.34, n+=40]`
- `neuron 11 active, NOT neuron 16 active, and NOT neuron 0 active  ⇒  class 1  [conf=0.70, base=0.33, sup=0.33, n+=39]`
- `neuron 11 active, neuron 20 active, and neuron 24 active  ⇒  class 1  [conf=0.72, base=0.33, sup=0.31, n+=38]`
- `neuron 11 active, NOT neuron 1 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.77, base=0.33, sup=0.28, n+=36]`
- `NOT neuron 23 active, NOT neuron 9 active, and neuron 11 active  ⇒  class 1  [conf=0.59, base=0.33, sup=0.46, n+=46]`
- `NOT neuron 16 active, NOT neuron 9 active, and neuron 11 active  ⇒  class 1  [conf=0.61, base=0.33, sup=0.42, n+=44]`

### relu_pn_median

- `NOT neuron 9 active, and NOT neuron 1 active  ⇒  class 1  [conf=0.62, base=0.33, sup=0.40, n+=43]`
- `neuron 20 active, NOT neuron 9 active, and neuron 24 active  ⇒  class 1  [conf=0.72, base=0.33, sup=0.30, n+=37]`
- `neuron 12 active, neuron 7 active, and neuron 1 active  ⇒  class 2  [conf=0.79, base=0.36, sup=0.28, n+=37]`
- `NOT neuron 9 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.61, base=0.33, sup=0.41, n+=43]`
- `NOT neuron 8 active, neuron 7 active, and neuron 12 active  ⇒  class 2  [conf=0.72, base=0.36, sup=0.32, n+=39]`
- `NOT neuron 9 active, NOT neuron 3 active, and neuron 18 active  ⇒  class 1  [conf=0.62, base=0.33, sup=0.40, n+=42]`
- `neuron 7 active, NOT neuron 19 active, and neuron 12 active  ⇒  class 2  [conf=0.72, base=0.36, sup=0.32, n+=39]`
- `neuron 12 active, and neuron 7 active  ⇒  class 2  [conf=0.72, base=0.36, sup=0.32, n+=39]`
- `neuron 24 active, NOT neuron 9 active, and NOT neuron 3 active  ⇒  class 1  [conf=0.66, base=0.33, sup=0.34, n+=39]`
- `neuron 20 active, NOT neuron 3 active, and neuron 24 active  ⇒  class 1  [conf=0.68, base=0.33, sup=0.33, n+=38]`

### swish_pn_median

- `NOT neuron 7 active, and NOT neuron 1 active  ⇒  class 1  [conf=0.71, base=0.33, sup=0.34, n+=41]`
- `NOT neuron 9 active, NOT neuron 1 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.74, base=0.33, sup=0.29, n+=37]`
- `neuron 24 active, NOT neuron 7 active, and NOT neuron 1 active  ⇒  class 1  [conf=0.87, base=0.33, sup=0.22, n+=33]`
- `neuron 11 active, neuron 1 active, and NOT neuron 8 active  ⇒  class 2  [conf=0.73, base=0.36, sup=0.32, n+=40]`
- `neuron 11 active, neuron 1 active, and neuron 12 active  ⇒  class 2  [conf=0.73, base=0.36, sup=0.32, n+=40]`
- `NOT neuron 16 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.70, base=0.33, sup=0.32, n+=38]`
- `neuron 11 active, and neuron 1 active  ⇒  class 2  [conf=0.71, base=0.36, sup=0.33, n+=40]`
- `neuron 12 active, neuron 1 active, and NOT neuron 8 active  ⇒  class 2  [conf=0.71, base=0.36, sup=0.33, n+=40]`
- `neuron 1 active, and NOT neuron 8 active  ⇒  class 2  [conf=0.71, base=0.36, sup=0.33, n+=40]`
- `neuron 12 active, and neuron 1 active  ⇒  class 2  [conf=0.69, base=0.36, sup=0.34, n+=41]`

### elu_zero

- `NOT neuron 23 active, NOT neuron 15 active, and neuron 2 active  ⇒  class 1  [conf=0.68, base=0.33, sup=0.39, n+=45]`
- `NOT neuron 16 active, NOT neuron 15 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.57, base=0.33, sup=0.55, n+=54]`
- `NOT neuron 9 active, neuron 2 active, and NOT neuron 15 active  ⇒  class 1  [conf=0.63, base=0.33, sup=0.44, n+=48]`
- `NOT neuron 16 active, neuron 2 active, and NOT neuron 15 active  ⇒  class 1  [conf=0.64, base=0.33, sup=0.43, n+=47]`
- `neuron 2 active, NOT neuron 7 active, and NOT neuron 23 active  ⇒  class 1  [conf=0.66, base=0.33, sup=0.41, n+=46]`
- `neuron 2 active, NOT neuron 7 active, and NOT neuron 15 active  ⇒  class 1  [conf=0.62, base=0.33, sup=0.45, n+=48]`
- `neuron 18 active, NOT neuron 15 active, and neuron 2 active  ⇒  class 1  [conf=0.64, base=0.33, sup=0.43, n+=47]`
- `NOT neuron 9 active, neuron 2 active, and NOT neuron 23 active  ⇒  class 1  [conf=0.65, base=0.33, sup=0.41, n+=46]`
- `NOT neuron 9 active, NOT neuron 15 active, and NOT neuron 7 active  ⇒  class 1  [conf=0.56, base=0.33, sup=0.58, n+=55]`
- `neuron 18 active, NOT neuron 7 active, and NOT neuron 15 active  ⇒  class 1  [conf=0.57, base=0.33, sup=0.54, n+=53]`

## Surrogate fidelity (vs black box)

surrogate          DT-d3  LogReg  RF-50    SVM  kNN-1  kNN-3
tag                                                         
elu_zero           0.628   0.814  0.744  0.837  0.744  0.744
leaky_relu_median  0.558   0.744  0.767  0.744  0.767  0.721
relu_pn_median     0.628   0.814  0.837  0.767  0.860  0.791
swish_pn_median    0.698   0.837  0.744  0.884  0.860  0.860
tanh_zero          0.605   0.860  0.744  0.721  0.744  0.698
