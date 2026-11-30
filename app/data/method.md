### Data
* **Hetionet v1.0** (Himmelstein et al., *eLife* 2017): an integrative biomedical knowledge graph built for drug repurposing. We keep every relation that touches drugs or diseases, plus the gene layer (gene–gene interactions, pathways) that connects them mechanistically.
* **DrugBank drug–drug interactions** from Therapeutics Data Commons (TDC, 86 interaction types with a text description). Drugs use DrugBank IDs in both sources, so the interactions are merged directly onto Hetionet's drug nodes (142,386 interactions among Hetionet drugs).
* Result: **27,888 nodes** (8 types), **608,434 edges** (17 relation types), one connected component.

### Graph analysis
Degree distributions (heavy-tailed), PageRank hubs, **Louvain communities** on a drug-similarity network (shared targets + chemical similarity) and on a disease network (shared genes), and shortest-path lengths between known drug–disease pairs vs random pairs.

### Prediction tasks
1. **Drug repurposing**: predict missing `Compound –treats→ Disease` links (755 known; 70/10/20 train/valid/test split).
2. **Drug–drug interactions**: predict missing `Compound –interacts– Compound` links (142,386 known; 80/10/10 split).

Test edges are removed from the graph before any training.

### Models
| Family | Model | Idea |
|---|---|---|
| Heuristic | Preferential attachment | popular drugs × popular diseases (sanity baseline) |
| Heuristic | Metapath (DWPC-style) | degree-damped counts of meaningful paths, e.g. drug–binds–gene–associates–disease |
| KG embedding (PyKEEN) | TransE, DistMult, RotatE | entities as vectors; a relation is a translation / bilinear map / complex rotation |
| GNN (PyTorch Geometric) | R-GCN + DistMult decoder | relation-specific message passing over the whole graph |
| Ensemble | rank-average of the 3 best models (chosen on validation) | |

All models are trained jointly on all 17 relations. The *treats* triples are oversampled for the embedding models, and the GNN removes its supervision edges from message passing at every epoch (no label leakage).

### Evaluation
* **Filtered ranking**: for each held-out pair, rank the true drug among all 1,541 drugs (other known positives removed) → MRR, Hits@1/10/50.
* **AUROC / AUPRC**: repurposing over every unknown drug–disease pair; DDI against an equal number of drug pairs never reported in DrugBank.
* The model used in the app is the one with the best **validation** MRR for each task.

### Explanations
For any drug–disease or drug–drug pair, the app enumerates every 2- and 3-hop path in the graph and weights it by the inverse square root of the degrees of the intermediate nodes (degree-weighted path count). Specific evidence, such as a shared rare target, outranks generic hub connections. The paths are shown as a table, a metapath summary and an interactive graph.

### Limitations
* Hetionet *treats* edges cover 136 diseases; diseases outside the graph cannot be queried.
* A missing DrugBank interaction is not proof that two drugs are safe together (negatives are "unknown", not "safe").
* Predictions are hypotheses for researchers, **not clinical advice**.
