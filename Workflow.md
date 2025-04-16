# 🧠 Toxin–NaV Interaction Prediction via Evolutionary and Ecological Inference

This wiki documents the dual-pathway approach to identifying which NaV-impairing toxins are most likely to bind extracellular regions on the **human NaV channel**, based on **co-evolution**, **sequence similarity**, and **predator–prey relationships**.

---

## 📦 Starting Point

You already have:
- **List A**: Prey species and their % sequence identity to *human NaV* extracellular regions.
- **List B**: Toxins known to impair NaV channels, and the predator species that produce them: https://www.uniprot.org/keywords/KW-0738

---

## 🌍 Phase 1: Common Preprocessing Steps

### 🧭 Step 1.1: Assign Predators a List of Likely Prey Species

To predict evolutionary toxin pressure, we need to infer what species each **predator** likely targets. This can be done using a combination of:

#### ✅ A. Known Ecological Data
- Use the **IUCN Red List**, **GBIF**, GPT, or species-specific literature to get known prey species

#### ✅ B. Habitat & Geographic Overlap
- Query species occurrence data using:
  - [GBIF Occurrence API](https://www.gbif.org/developer/summary)
  - IUCN API
  - Wikipedia summary (via [`wikipedia-api`](https://pypi.org/project/Wikipedia-API/))

- Identify **sympatric species pairs**:
  - If predator and prey co-occur in the same region (e.g., both are found in Southeast China), they are **ecologically plausible** predator–prey pairs.

#### ✅ C. Trophic Filtering
- Consider size and diet class:
  - Snakes may eat amphibians, small mammals, or birds.
  - Spiders may eat insects, frogs, or small reptiles.
  - Discard implausible pairs (e.g., large predators consuming large carnivores).

#### 🔁 Automated Assignment Logic (Suggested Heuristic)
For each predator:
1. Query GBIF/IUCN to get its **range**.
2. Cross-match all species in your list to identify **geographic overlap**.
3. Apply a **size/diet compatibility filter**.
4. If overlap + trophic match, **assign as plausible prey**.

> **Outcome**: You generate a table like:

| Predator Species | Toxin | Assigned Prey Species |
|------------------|-------|------------------------|
| *Naja atra*      | NaTx22 | *Rattus norvegicus*, *Microtus fortis* |
| *H. venatoria*   | HaTx1 | *Xenopus tropicalis*, *Anolis carolinensis* |

---

### 🗂 Step 1.2: Structure a Unified Matrix

Create a table linking:
- Predator species
- Toxin
- Assigned prey species
- Prey-human NaV similarity (per extracellular region)
- Geographic overlap (1/0)

| Predator | Toxin | Prey | Geo Overlap | DI-pore | DII-S3–S4 | DIII-pore | DIV-S3–S4 |
|----------|-------|------|-------------|---------|-----------|-----------|-----------|
| *N. atra* | NaTx22 | *Rattus* | 1 | 92% | 88% | 95% | 87% |

This matrix will be used in both evolutionary logic branches below.

---

## 🌿 Phase 2A: High Prey–Human Similarity → Direct Vulnerability Hypothesis

### 💡 Evolutionary Logic:
> If a **prey species** has a NaV extracellular region that is **highly similar to human**, and a **predator species** evolved a toxin that successfully binds that prey’s NaV, then the same toxin may also bind and impair **human NaV**, since the binding surface remains **conserved**.

This reflects a **conservation-driven vulnerability** scenario.

---

### 🔍 Step A1: Identify High-Similarity Regions

- For each predator–prey pair:
  - Scan each extracellular region of the prey NaV for **high % identity to human** (e.g., >85%).
  - These regions are **putative binding targets** that were **not under resistance-driven evolution**.

> These conserved regions are vulnerable because the toxin evolved to exploit them, and the human retains the same sequence.

---

### 🔍 Step A2: Assign Likely Binding Regions for Toxins

- For each toxin from the predator:
  - If it evolved to target prey with conserved NaV regions, assign those regions as **candidate human targets**.
  - If multiple prey show the same high-similarity region, boost confidence that this is a **selectively targeted motif**.

> You don’t need known binding data—conservation + ecological pressure imply possible targeting.

---

### 🧮 Step A3: Define Vulnerability Score

For each (toxin, prey, region) triple:
```text
VulnerabilityScore = (Prey–Human Similarity) × (GeoOverlap) × (PreyConfidence)
```

- `Prey–Human Similarity`: % identity scaled from 0–1 (e.g., 92% → 0.92)
- `GeoOverlap`: 1 if predator and prey co-occur geographically, 0 otherwise
- `PreyConfidence`: binary or weighted indicator (e.g., 1 = confirmed prey, 0.5 = likely prey, 0 = unlikely)

You may optionally boost the score further if **multiple prey** of the same predator show high similarity at the same region.

---

### 📄 Step A4: Output Ranked Predictions

Create a prioritized list of toxin–NaV region matches:

| Toxin  | Predator        | Region    | Prey Species | %ID to Human | Score | Notes                                 |
|--------|------------------|-----------|---------------|---------------|-------|----------------------------------------|
| NaTx22 | *Naja atra*     | DI-Pore   | *Rattus*      | 92%           | 0.92  | Strong conservation, co-located species |
| NaTx22 | *Naja atra*     | DIII-Pore | *Microtus*    | 89%           | 0.89  | Shared prey region                     |
| Hm1a   | *Heteroscodra maculata* | DIV-S3–S4 | *Mus musculus* | 86%     | 0.86  | Vulnerability inferred from high similarity |

Sort by score to highlight regions where **human NaV is likely to retain toxin-binding potential**.

---

## 🧬 Phase 2B: Low Prey–Human Similarity → Resistance-Based Inference

### 💡 Logic:
> If prey NaV regions are **divergent** from human NaV, it's likely due to **evolutionary resistance** to predator toxins. The toxin probably evolved to target that region, and if the human NaV is more similar to the ancestral (pre-resistance) form, then the human may be **vulnerable**.

---

### 🔍 Step B1: Identify Divergent Regions

- For each predator and its list of prey species:
  - Find **extracellular regions** with **low prey–human similarity** (e.g., < 65–70%).
  - These may be candidate **toxin-binding targets** under selection pressure.

---

### 🔍 Step B2: Look for Convergent Divergence

- Check if **multiple prey of the same predator** show divergence in the **same region**.
- This strengthens the case that the toxin evolved to target **that specific region**.

---

### 🔍 Step B3: Compare to Human NaV

- If human NaV in that region is **more conserved** (i.e., lacks resistance mutations), it may be **susceptible** to the toxin.

---

### 🧮 Step B4: Score Each Toxin–Region Pair (Resistance Pathway)

Define a susceptibility score:
```text
SusceptibilityScore = (1 - Avg Prey–Human Similarity in Region) × GeoOverlap × PreyDivergenceCount
```

- `Avg Prey–Human Similarity`: across all prey targeted by a predator in a specific region.
- `GeoOverlap`: 1 if predator and prey co-occur.
- `PreyDivergenceCount`: number of prey species that show divergence at this region.

This scoring highlights **toxin–region pairs** where:
- Prey had to evolve away from the human-like NaV structure.
- Human is still similar to the ancestral form.
- Therefore, human NaV may be **vulnerable to the toxin**.

---

### 📄 Step B5: Output Susceptibility-Based Predictions

Generate a ranked table of toxin–region pairs based on resistance-driven inference:

| Toxin | Predator | Inferred Target Region | Avg Prey–Human %ID | PreyDivergenceCount | GeoOverlap | Susceptibility Score | Notes |
|-------|----------|------------------------|---------------------|----------------------|-------------|------------------------|-------|
| HaTx1 | *H. venatoria* | DIV-S3–S4         | 59%                  | 3                    | 1           | 0.41                   | Prey diverged, human likely still sensitive |
| PTx2  | *P. nigriventer* | DII-Pore       | 64%                  | 2                    | 1           | 0.36                   | Moderate divergence in prey |

Sort this table descending by **Susceptibility Score** to prioritize candidates for further analysis.

---

## 📊 Phase 3: Unified Ranking and Interpretation

### 🔀 Combine Results from Both Pathways

Merge predictions from:
- **Phase 2A**: Direct high-similarity logic.
- **Phase 2B**: Inferred resistance logic.

Create a unified table that clearly labels the source logic.

| Toxin   | Predator         | Target Region | Pathway Type     | Score | Notes                                 |
|---------|------------------|----------------|-------------------|-------|----------------------------------------|
| NaTx22  | *Naja atra*      | DI-Pore        | High similarity   | 0.92  | Prey and human NaV are highly similar  |
| HaTx1   | *H. venatoria*   | DIV-S3–S4      | Resistance gap    | 0.41  | Multiple prey diverged at this region  |
| PTx2    | *P. nigriventer* | DII-Pore       | Resistance gap    | 0.36  | Target region inferred from divergence |

Use this as a **master list of high-priority toxin–human NaV interactions** for further testing or modeling.

---

## 🛠 Phase 4: Structural or Computational Validation

Once high-scoring predictions are identified:

- **Model toxin–NaV complexes** using:
  - **AlphaFold-Multimer** (for peptide–protein complexes)
  - **Rosetta FlexPepDock** (refinement and flexible binding)
- **Perform docking simulations** with:
  - **AutoDock Vina**, **HADDOCK**, or **ClusPro**
- Assess:
  - Binding site overlap with inferred regions
  - Structural compatibility of predicted binding
  - Residue-level interactions

---

## 📈 Phase 5: Visualization & Exploration

- Generate **heatmaps** of prey–human NaV similarity by region.
- Visualize **clustering** (PCA/t-SNE) of prey species by NaV profile.
- Build **predator–prey co-evolution maps** across species and regions.
- Plot **ranked scores** by toxin or region to highlight top hits.

---

## 🎯 Final Objective

By combining ecological logic, sequence analysis, and evolutionary inference, this workflow helps you:

- Predict which toxins are **most likely to bind** human NaV extracellular regions.
- Identify **regions of vulnerability** on human NaV.
- Prioritize candidates for **structural modeling**, **docking**, or **experimental validation**.
- Extend insight into **evolutionary pressure shaping NaV channel diversity**.