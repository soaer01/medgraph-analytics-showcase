# 🧬 MedGraph-Analytics — Guide, Videos and Documentation

Companion material for MedGraph-Analytics, a platform that ranks new uses for
known drugs by the shape of a biomedical knowledge graph. **The code lives in
[soaer01/medgraph-analytics-v2](https://github.com/soaer01/medgraph-analytics-v2)**,
which is public and complete: the graph engine, the build pipeline that trains
the model, and the web app.

This repository holds the things that are too large or too static to sit beside
the code — a written guide, two recorded deep-dives, and the cluster figures.

---

## 📦 What is in here

| | |
|---|---|
| 📄 [**Complete guide (PDF)**](media/MedGraph-Analytics-Complete-Guide%20.pdf) | 62 slides: context, architecture, results, interpretation and a user guide. 54 MB. |
| 🎥 [**Part 1 — Architecture**](media/Part-1-Architecting_MedGraph-Analytics.mp4) | How the biomedical network is structured, why CSR adjacency beats Python dictionaries at this size, and how the REST layer is orchestrated. |
| 🎥 [**Part 2 — Results**](media/Part-2-Results_Interpretation_MedGraph-Analytics.mp4) | Random Forest tuning, what the recall figures mean, and reading structural brokering in the graph. |
| 📖 [**PROJECT_DOCUMENTATION.md**](PROJECT_DOCUMENTATION.md) | The pipeline end to end: graph extraction, centrality, community detection, the 13 model features, and a page-by-page manual. |

GitHub will not play the videos in the browser. Download them, or clone the
repository, to watch.

---

## 📸 The six largest communities

Louvain partitions the graph into communities; these are the six with the most
members, drawn with their hub nodes labelled.

| Hub ranks 1–3 | Hub ranks 4–6 |
|:---:|:---:|
| ![Hub ranks 1 to 3](louvain_hubs_rank_1_to_3.png) | ![Hub ranks 4 to 6](louvain_hubs_rank_4_to_6.png) |

---

## 🔭 Which version this describes

The guide and the videos were recorded against **v1**, a Streamlit front end
over a FastAPI service. It is still deployed at
[medgraph-analytics.streamlit.app](https://medgraph-analytics-mqjjpkrx5owl6ajxd7pzvx.streamlit.app/),
though the free tier puts it to sleep between visits, so the first load asks you
to wake it and then takes a while to come back.

The graph, the features and the model are the same in both versions, so the
science in this material still holds. What changed is how it is delivered:

| | v1 — what the guide shows | v2 — [the current code](https://github.com/soaer01/medgraph-analytics-v2) |
|---|---|---|
| **Front end** | Streamlit | React, with pages driven over REST |
| **Serving** | FastAPI service, graph loaded per cold start | Static binary artifacts read as typed arrays; no server to wake |
| **Scoring** | Pairs scored on request | All 212,624 pairs scored at build time into a 425 KB file |
| **Graph view** | 2D and 3D Plotly ego-graphs | Flat and depth views, laid out and drawn in the browser |
| **The graph** | Fixed Hetionet snapshot | Same snapshot, plus entities you add from Open Targets, STRING or your own CSV |
| **Reading documents** | — | Upload a paper and ask questions against it and the graph |

Both read the same **22,634 entities and 562,106 relationships**.

---

## 📜 Dataset and licensing

Built on **Hetionet v1.0**, an integrative biomedical knowledge graph assembled
from 29 public databases.

- **Licence:** the Hetionet integration is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- **Citation:**
  > Himmelstein DS, et al. (2017). *Systematic integration of biomedical knowledge prioritizes drugs for repurposing.* **eLife**. DOI: [10.7554/elife.26726](https://doi.org/10.7554/elife.26726)

The code in this repository is covered by [LICENSE](LICENSE); the recorded
material and figures are the author's own.

---

## ⚠️ What this does not establish

The model ranks pairs by how the graph is shaped around them. A high score is a
reason to look something up, never evidence that a drug treats a disease. Scores
come from a 2017 snapshot and do not move when newer material is added.

---

*Mian Afzal Saeed · companion material recorded May 2026 against v1*
