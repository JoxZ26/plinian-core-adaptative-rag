# Adaptive Retrieval for Biodiversity Question Answering Using Plinian Core Semantic Categories

Code accompanying the paper presented at the **2026 IEEE 8th International Conference on
BioInspired Processing (BIP)**, Guápiles, Costa Rica.

> J. Villegas-Murillo, P. Herrera-Arias, M. Mora-Cross, P. Hurtado-Hernández, J.-M. Maes.
> *Adaptive Retrieval for Biodiversity Question Answering Using Plinian Core Semantic Categories.*
> IEEE BIP 2026 (to appear).

🏆 **Best Oral Presentation Award** at IEEE BIP 2026.

## Overview

Biodiversity questions differ in what they need. *"What does* Cryptoses choloepi *do for
the sloth?"* is answered by a few descriptive passages, while *"How many species have
threat information?"* requires exact access to the whole collection, which top-k
semantic search cannot guarantee.

The pipeline keeps **two complementary views** of the same INBio records, organized by
Plinian Core (PLIC) categories, and an LLM agent **routes** each question to the right
access mechanism:

| Route | Used for | Mechanism |
|---|---|---|
| **Dense retrieval** | descriptive questions about one or a few species | Pinecone (Jina Embeddings v5) + quality gate + BGE cross-encoder reranking |
| **SQL** | counting, listing, grouping, ranking, exact category lookups | LLM-generated SQL, validated and run as a read-only role on PostgreSQL |
| **Hybrid** | a structured selection *and* a description of the selected species | SQL selects the species, then species-filtered dense retrieval |

## Repository structure

```
notebooks/
├── 01_build_vector_index.ipynb       # offline: chunk, embed and upload the corpus to Pinecone
├── 02_build_sql_database.ipynb       # offline: load the corpus into the PostgreSQL `facts` table
└── 03_pipeline_and_evaluation.ipynb  # the adaptive pipeline + every experiment in the paper
```

The notebooks were developed on Google Colab (a GPU runtime is recommended for the
embedding model and the cross-encoder) and run in order.

| Notebook section | Paper |
|---|---|
| 03 · §2–3 Pipeline components and unified pipeline | Section IV, Fig. 1 |
| 03 · §5 Corpus-level questions | Table I |
| 03 · §6 Descriptive questions | Table II |
| 03 · §9 RAGAS context quality | Table III |
| 03 · §7 Expert survey and LLM judge | Table IV |
| 03 · §8 Latency by route | Table V |

## Setup

### 1. Secrets

The notebooks read secrets from the Colab secrets store, or from environment variables
with the same names. **No credentials are stored in the notebooks.**

| Secret | Used by | Purpose |
|---|---|---|
| `PINECONE_API_KEY` | 01, 03 | vector index |
| `NEON_DSN` | 02, 03 | PostgreSQL owner connection string |
| `NEON_DSN_RO` | 02, 03 | password (or full DSN) of the read-only role `rag_ro` |
| `OPENAI_API_KEY` | 03 | GPT backbones, RAGAS judge |
| `ANTHROPIC_API_KEY` | 03 (optional) | Claude backbone, survey System 2 |
| `DEEPSEEK_API` | 03 (optional) | independent LLM judge (Table IV) |

### 2. Read-only database role

The pipeline executes LLM-generated SQL, so it connects as a role that can only read
`facts`. Create it once, as the database owner, after running notebook 02:

```sql
CREATE ROLE rag_ro LOGIN PASSWORD '<choose-a-password>';
GRANT CONNECT ON DATABASE <your_db> TO rag_ro;
GRANT USAGE ON SCHEMA public TO rag_ro;
GRANT SELECT ON facts TO rag_ro;
```

Notebook 02 includes a check that the role really cannot write.

### 3. Data

The INBio biodiversity corpus and the expert-authored gold question set are **not
distributed with this repository**. Access to the corpus must be requested from the
National Biodiversity Institute of Costa Rica (INBio). Each notebook has a configuration
cell where you set the local paths:

| Variable | Notebook | Expected content |
|---|---|---|
| `DATA_PATH` | 01 | corpus CSV (`processed_text`, `record_id`, `scientific_name`, `label_list`, …) |
| `DATASET_PATH` | 02 | the corpus as a Hugging Face `datasets` folder (`save_to_disk`) |
| `XLSX` | 03 | gold questions (`question`, `answer`, `record_id`, `plic_term`, `scientific_name`) |

### 4. Dependencies

Each notebook installs what it needs in its first cell. To run locally instead:

```bash
pip install -r requirements.txt
```

The RAGAS evaluation (03 · §9) needs an older `openai` client (`openai<1.60`, `ragas<0.3`).
Run it last, in a fresh runtime, as described in that section.

## Notes

- The corpus and the questions are in Spanish, so the LLM prompts, few-shot examples
  and routing heuristics in notebook 03 are in Spanish as well. They are kept exactly as
  used in the paper.
- The demo outputs in notebook 03 come from the original run. Results that depend on
  LLM sampling may vary slightly between runs (the paper averages the adaptive results
  over three runs).

## Acknowledgments

This work was conducted within the Data Science Network for the Conservation of
Mesoamerican Biodiversity (Redbioma), with financial support from the Vice-Rectorate for
Research of the Costa Rica Institute of Technology (TEC), through the Plinian Core project
(Project No. 4394943). We thank the National Biodiversity Institute of Costa Rica (INBio)
for providing access to the database, and the biodiversity experts Álvaro Herrera
Villalobos, Armando Estrada Chavarría, Jean Michel Maes, José González Ramírez and
Priscilla Hurtado Hernández for building the question-answering dataset.
