# MP_CSR — Comprehensive Systematic Review of Microplastics

A data analysis and visualization project supporting a systematic literature review on microplastics research. The notebook analyzes the reviewed papers' keywords and plots the country and journal data recorded in the notebook.

## Figures generated

| Figure | Output |
|---|---|
| Geographic distribution of study origins | `images/world_map.png` |
| Keyword word cloud | `images/wordcloud.png` |
| Top contributing journals (donut chart) | `images/journal_distribution.png` |
| Example sample type map | `images/sample_type_map.png` |

## Requirements

- Python 3.15, verified with [Python 3.15.2](https://www.python.org/downloads/release/python-3152/).
- A C compiler and Python development headers for the WordCloud source build. [WordCloud 1.9.6 release files](https://pypi.org/project/wordcloud/1.9.6/#files)
- Direct dependencies are pinned in [requirements.txt](requirements.txt).

## Setup

Use a fresh virtual environment when switching Python versions.

```bash
# 1. Clone the repository
git clone <repo-url>
cd MP_CSR

# 2. Create and activate a virtual environment
python3.15 -m venv .venv          # Windows: py -3.15 -m venv .venv
source .venv/bin/activate         # Windows PowerShell: .venv\Scripts\Activate.ps1

# 3. Install dependencies and NLTK data
python -m pip install -r requirements.txt
python -c "import nltk; nltk.download(['punkt_tab', 'stopwords', 'wordnet'], raise_on_error=True)"

# 4. Register the kernel with Jupyter
python -m ipykernel install --user --name mp_csr --display-name "MP_CSR"
```

## Usage

From the repository root, open `main.ipynb` in Jupyter (or VS Code), select the MP_CSR kernel, and run all cells. After setup, the analysis can run offline. All figures are saved to `images/` at 300 DPI.

```bash
jupyter notebook --MappingKernelManager.transport_encryption=required main.ipynb
```

## Repository structure

```
MP_CSR/
├── main.ipynb          # Analysis and visualization notebook
├── keywords.txt        # Keywords extracted from reviewed papers
├── abstracts.txt       # Abstracts of reviewed papers
├── data/
│   └── naturalearth_lowres.geojson   # World map base layer
├── requirements.txt
└── images/             # Generated figures (git-ignored)
```

## Data

- **keywords.txt** — 186 keyword entries collected from the reviewed papers
- **abstracts.txt** — abstracts from papers included in the review
- **data/naturalearth_lowres.geojson** — Natural Earth 1:110m countries layer (bundled to avoid a runtime download dependency)

The country map shows the notebook's recorded percentages, which sum to 106%. The denominator and counting method for studies spanning several countries are undocumented. Journal percentages use the combined publication count for the five journals shown. The sample type map uses four illustrative coordinates.
