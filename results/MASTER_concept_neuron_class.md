# MASTER: concept ↔ neuron ↔ class

Total rows: 20 | Configs: 4 | Neurons per config: 5


## relu | δ_O=pn_median

### n21
- **max |W|** = 1.37 → class ?  - **intent B** = `n21`  (|B|=1, |A|=23)  - **purity** = 0.39 → class 1  - **w_per_class** = `1:-0.22|2:+0.04|3:-1.37|5:+0.31|6:+0.22|7:-0.06`  - **S_M rule**: `low magnesium (Mg) & NOT low calcium (Ca)` (conf=0.89, WRAcc=0.130)  
> Neuron n21 has |W|max=1.37 toward class ?. Its concept intent B = {n21} (|A|=23, purity=0.39 → class 1). Human rule: low magnesium (Mg) & NOT low calcium (Ca) (conf=0.89, WRAcc=0.130).

### n13
- **max |W|** = 1.21 → class ?  - **intent B** = `n13`  (|B|=1, |A|=24)  - **purity** = 0.38 → class 2  - **w_per_class** = `1:-1.21|2:+0.19|3:+0.68|5:+0.31|6:-0.43|7:-0.28`  - **S_M rule**: `NOT contains iron (Fe) & low refractive index & no iron (Fe)` (conf=0.82, WRAcc=0.115)  
> Neuron n13 has |W|max=1.21 toward class ?. Its concept intent B = {n13} (|A|=24, purity=0.38 → class 2). Human rule: NOT contains iron (Fe) & low refractive index & no iron (Fe) (conf=0.82, WRAcc=0.115).

### n24
- **max |W|** = 1.01 → class ?  - **intent B** = `n24`  (|B|=1, |A|=20)  - **purity** = 0.60 → class 1  - **w_per_class** = `1:+0.20|2:-0.17|3:-1.01|5:-0.13|6:-0.65|7:+0.60`  - **S_M rule**: `NOT contains iron (Fe) & NOT high aluminum (Al)` (conf=0.85, WRAcc=0.115)  
> Neuron n24 has |W|max=1.01 toward class ?. Its concept intent B = {n24} (|A|=20, purity=0.60 → class 1). Human rule: NOT contains iron (Fe) & NOT high aluminum (Al) (conf=0.85, WRAcc=0.115).

### n8
- **max |W|** = 0.96 → class ?  - **intent B** = `n8`  (|B|=1, |A|=18)  - **purity** = 0.28 → class 1  - **w_per_class** = `1:-0.96|2:+0.35|3:-0.54|5:+0.33|6:-0.52|7:+0.24`  - **S_M rule**: `NOT high magnesium (Mg) & NOT low calcium (Ca)` (conf=0.77, WRAcc=0.140)  
> Neuron n8 has |W|max=0.96 toward class ?. Its concept intent B = {n8} (|A|=18, purity=0.28 → class 1). Human rule: NOT high magnesium (Mg) & NOT low calcium (Ca) (conf=0.77, WRAcc=0.140).

### n22
- **max |W|** = 0.86 → class ?  - **intent B** = `n22`  (|B|=1, |A|=29)  - **purity** = 0.34 → class 2  - **w_per_class** = `1:-0.23|2:-0.29|3:-0.86|5:+0.08|6:+0.29|7:+0.20`  - **S_M rule**: `no iron (Fe)` (conf=0.71, WRAcc=0.139)  
> Neuron n22 has |W|max=0.86 toward class ?. Its concept intent B = {n22} (|A|=29, purity=0.34 → class 2). Human rule: no iron (Fe) (conf=0.71, WRAcc=0.139).

## leaky_relu | δ_O=median

### n21
- **max |W|** = 1.31 → class ?  - **intent B** = `n21`  (|B|=1, |A|=24)  - **purity** = 0.42 → class 1  - **w_per_class** = `1:-0.24|2:+0.01|3:-1.31|5:+0.30|6:+0.21|7:-0.02`  - **S_M rule**: `NOT high magnesium (Mg) & NOT low calcium (Ca)` (conf=0.89, WRAcc=0.122)  
> Neuron n21 has |W|max=1.31 toward class ?. Its concept intent B = {n21} (|A|=24, purity=0.42 → class 1). Human rule: NOT high magnesium (Mg) & NOT low calcium (Ca) (conf=0.89, WRAcc=0.122).

### n13
- **max |W|** = 1.21 → class ?  - **intent B** = `n13 & n29`  (|B|=2, |A|=23)  - **purity** = 0.39 → class 2  - **w_per_class** = `1:-1.21|2:+0.19|3:+0.66|5:+0.32|6:-0.39|7:-0.27`  - **S_M rule**: `high potassium (K) & NOT contains iron (Fe)` (conf=0.83, WRAcc=0.121)  
> Neuron n13 has |W|max=1.21 toward class ?. Its concept intent B = {n13 & n29} (|A|=23, purity=0.39 → class 2). Human rule: high potassium (K) & NOT contains iron (Fe) (conf=0.83, WRAcc=0.121).

### n24
- **max |W|** = 0.92 → class ?  - **intent B** = `n18 & n24`  (|B|=2, |A|=20)  - **purity** = 0.60 → class 1  - **w_per_class** = `1:+0.21|2:-0.10|3:-0.92|5:-0.16|6:-0.49|7:+0.65`  - **S_M rule**: `NOT high aluminum (Al) & low aluminum (Al) & no iron (Fe)` (conf=0.87, WRAcc=0.117)  
> Neuron n24 has |W|max=0.92 toward class ?. Its concept intent B = {n18 & n24} (|A|=20, purity=0.60 → class 1). Human rule: NOT high aluminum (Al) & low aluminum (Al) & no iron (Fe) (conf=0.87, WRAcc=0.117).

### n22
- **max |W|** = 0.90 → class ?  - **intent B** = `n22`  (|B|=1, |A|=32)  - **purity** = 0.38 → class 2  - **w_per_class** = `1:-0.22|2:-0.27|3:-0.90|5:+0.06|6:+0.27|7:+0.24`  - **S_M rule**: `no iron (Fe)` (conf=0.90, WRAcc=0.148)  
> Neuron n22 has |W|max=0.90 toward class ?. Its concept intent B = {n22} (|A|=32, purity=0.38 → class 2). Human rule: no iron (Fe) (conf=0.90, WRAcc=0.148).

### n8
- **max |W|** = 0.87 → class ?  - **intent B** = `n8`  (|B|=1, |A|=15)  - **purity** = 0.33 → class 2  - **w_per_class** = `1:-0.87|2:+0.35|3:-0.53|5:+0.31|6:-0.52|7:+0.25`  - **S_M rule**: `NOT high magnesium (Mg) & NOT low calcium (Ca)` (conf=0.71, WRAcc=0.134)  
> Neuron n8 has |W|max=0.87 toward class ?. Its concept intent B = {n8} (|A|=15, purity=0.33 → class 2). Human rule: NOT high magnesium (Mg) & NOT low calcium (Ca) (conf=0.71, WRAcc=0.134).

## swish | δ_O=pn_median

### n13
- **max |W|** = 1.07 → class ?  - **intent B** = `n13`  (|B|=1, |A|=25)  - **purity** = 0.36 → class 2  - **w_per_class** = `1:-1.07|2:-0.22|3:+0.68|5:+0.41|6:-0.01|7:-0.39`  - **S_M rule**: `NOT contains iron (Fe) & no iron (Fe) & NOT low potassium (K)` (conf=0.89, WRAcc=0.121)  
> Neuron n13 has |W|max=1.07 toward class ?. Its concept intent B = {n13} (|A|=25, purity=0.36 → class 2). Human rule: NOT contains iron (Fe) & no iron (Fe) & NOT low potassium (K) (conf=0.89, WRAcc=0.121).

### n21
- **max |W|** = 0.96 → class ?  - **intent B** = `n21`  (|B|=1, |A|=24)  - **purity** = 0.33 → class 1  - **w_per_class** = `1:-0.33|2:-0.06|3:-0.96|5:+0.33|6:+0.21|7:+0.10`  - **S_M rule**: `NOT high magnesium (Mg) & low potassium (K) & NOT high potassium (K)` (conf=0.90, WRAcc=0.115)  
> Neuron n21 has |W|max=0.96 toward class ?. Its concept intent B = {n21} (|A|=24, purity=0.33 → class 1). Human rule: NOT high magnesium (Mg) & low potassium (K) & NOT high potassium (K) (conf=0.90, WRAcc=0.115).

### n22
- **max |W|** = 0.89 → class ?  - **intent B** = `n22`  (|B|=1, |A|=29)  - **purity** = 0.34 → class 2  - **w_per_class** = `1:-0.25|2:-0.23|3:-0.89|5:+0.02|6:+0.27|7:+0.29`  - **S_M rule**: `NOT high magnesium (Mg) & NOT contains iron (Fe)` (conf=0.88, WRAcc=0.130)  
> Neuron n22 has |W|max=0.89 toward class ?. Its concept intent B = {n22} (|A|=29, purity=0.34 → class 2). Human rule: NOT high magnesium (Mg) & NOT contains iron (Fe) (conf=0.88, WRAcc=0.130).

### n5
- **max |W|** = 0.83 → class ?  - **intent B** = `n5`  (|B|=1, |A|=26)  - **purity** = 0.39 → class 2  - **w_per_class** = `1:-0.83|2:-0.38|3:+0.63|5:-0.72|6:+0.63|7:-0.50`  - **S_M rule**: `high sodium (Na) & NOT low sodium (Na)` (conf=0.80, WRAcc=0.148)  
> Neuron n5 has |W|max=0.83 toward class ?. Its concept intent B = {n5} (|A|=26, purity=0.39 → class 2). Human rule: high sodium (Na) & NOT low sodium (Na) (conf=0.80, WRAcc=0.148).

### n6
- **max |W|** = 0.82 → class ?  - **intent B** = `n6`  (|B|=1, |A|=27)  - **purity** = 0.30 → class 1  - **w_per_class** = `1:-0.56|2:-0.03|3:+0.16|5:-0.82|6:+0.33|7:+0.13`  - **S_M rule**: `high sodium (Na) & NOT low sodium (Na)` (conf=0.86, WRAcc=0.177)  
> Neuron n6 has |W|max=0.82 toward class ?. Its concept intent B = {n6} (|A|=27, purity=0.30 → class 1). Human rule: high sodium (Na) & NOT low sodium (Na) (conf=0.86, WRAcc=0.177).

## tanh | δ_O=zero

### n13
- **max |W|** = 0.93 → class ?  - **intent B** = `n13`  (|B|=1, |A|=21)  - **purity** = 0.38 → class 2  - **w_per_class** = `1:-0.92|2:-0.42|3:+0.60|5:+0.58|6:+0.45|7:-0.55`  - **S_M rule**: `NOT low aluminum (Al) & no iron (Fe)` (conf=0.93, WRAcc=0.168)  
> Neuron n13 has |W|max=0.93 toward class ?. Its concept intent B = {n13} (|A|=21, purity=0.38 → class 2). Human rule: NOT low aluminum (Al) & no iron (Fe) (conf=0.93, WRAcc=0.168).

### n22
- **max |W|** = 0.89 → class ?  - **intent B** = `n19 & n22`  (|B|=2, |A|=19)  - **purity** = 0.26 → class 1  - **w_per_class** = `1:-0.32|2:+0.08|3:-0.89|5:-0.20|6:+0.34|7:+0.66`  - **S_M rule**: `NOT high magnesium (Mg) & low potassium (K)` (conf=0.80, WRAcc=0.138)  
> Neuron n22 has |W|max=0.89 toward class ?. Its concept intent B = {n19 & n22} (|A|=19, purity=0.26 → class 1). Human rule: NOT high magnesium (Mg) & low potassium (K) (conf=0.80, WRAcc=0.138).

### n31
- **max |W|** = 0.79 → class ?  - **intent B** = `n31`  (|B|=1, |A|=19)  - **purity** = 0.53 → class 2  - **w_per_class** = `1:-0.12|2:+0.37|3:+0.46|5:+0.29|6:-0.04|7:-0.79`  - **S_M rule**: `contains iron (Fe)` (conf=0.93, WRAcc=0.135)  
> Neuron n31 has |W|max=0.79 toward class ?. Its concept intent B = {n31} (|A|=19, purity=0.53 → class 2). Human rule: contains iron (Fe) (conf=0.93, WRAcc=0.135).

### n5
- **max |W|** = 0.78 → class ?  - **intent B** = `n5`  (|B|=1, |A|=17)  - **purity** = 0.35 → class 2  - **w_per_class** = `1:-0.69|2:-0.51|3:+0.78|5:-0.39|6:+0.68|7:-0.28`  - **S_M rule**: `NOT low sodium (Na)` (conf=0.44, WRAcc=0.084)  
> Neuron n5 has |W|max=0.78 toward class ?. Its concept intent B = {n5} (|A|=17, purity=0.35 → class 2). Human rule: NOT low sodium (Na) (conf=0.44, WRAcc=0.084).

### n29
- **max |W|** = 0.76 → class ?  - **intent B** = `n29`  (|B|=1, |A|=37)  - **purity** = 0.38 → class 1  - **w_per_class** = `1:+0.03|2:-0.14|3:+0.10|5:-0.76|6:+0.06|7:+0.51`  - **S_M rule**: `low refractive index` (conf=0.95, WRAcc=0.069)  
> Neuron n29 has |W|max=0.76 toward class ?. Its concept intent B = {n29} (|A|=37, purity=0.38 → class 1). Human rule: low refractive index (conf=0.95, WRAcc=0.069).
