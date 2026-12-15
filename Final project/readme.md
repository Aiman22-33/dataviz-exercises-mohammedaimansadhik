# Spotify Audio Features Analysis

**Data Visualization — Final Individual Project (Winter 2026/2027)**

---

## What Makes Music Popular?

An analysis of **114,000 Spotify tracks** across **114 genres**, exploring how audio characteristics — danceability, energy, valence, tempo, and more — shape popularity. The project answers **12 multi-dimensional analytical questions** through publication-ready Plotly visualizations and an interactive Streamlit dashboard.

## Live Dashboard

**[spotify-data-viz.streamlit.app](https://mohammedaimansadhik-spotify-data-viz.streamlit.app)** — Interactive dashboard deployed on Streamlit Community Cloud

## Dataset

| Property | Detail |
|----------|--------|
| **Source** | [Kaggle — Spotify Tracks Dataset (Audio Features)](https://www.kaggle.com/datasets/saichaitanyareddyai/spotify-tracks-dataset-audio-features) |
| **Size** | 114,000 tracks, 20 columns, 19.4 MB |
| **Genres** | 114 unique genres |
| **Artists** | 31,437 unique artists |
| **License** | CC0: Public Domain |

### Audio Features Used

| Feature | Range | Description |
|---------|-------|-------------|
| `danceability` | 0 – 1 | How suitable for dancing |
| `energy` | 0 – 1 | Intensity and activity level |
| `valence` | 0 – 1 | Musical happiness / positiveness |
| `acousticness` | 0 – 1 | Acoustic vs electronic |
| `instrumentalness` | 0 – 1 | No vocals predicted |
| `speechiness` | 0 – 1 | Presence of spoken words |
| `liveness` | 0 – 1 | Audience presence |
| `loudness` | dB | Overall loudness |
| `tempo` | BPM | Speed |
| `popularity` | 0 – 100 | Spotify popularity score |

## 12 Analytical Questions

| # | Question | Chart Type |
|---|----------|-----------|
| 1 | Do energetic, danceable songs achieve greater popularity by genre? | Scatter (4D) |
| 2 | How do genres position on acoustic vs energetic dimensions? | Bubble scatter |
| 3 | Is there a "hit song formula" separating top-10% tracks? | Radar chart |
| 4 | How does duration relate to popularity across genres? | Grouped bar |
| 5 | Does explicit content help or hurt, by genre? | Violin plot |
| 6 | Are faster songs happier? What role does energy play? | Bubble chart |
| 7 | Which keys and modes dominate in popular tracks? | Faceted bar |
| 8 | How do top artists' audio fingerprints compare? | Multi-radar |
| 9 | Do collaborations differ from solo tracks? | Difference bar |
| 10 | Is the "loudness war" real in streaming? | Scatter |
| 11 | How do genres differ in danceability-valence space? | Density contour |
| 12 | Which features best predict high popularity? | Horizontal bar |

## Key Findings

1. **Loud + danceable + vocal = popular** — Instrumentalness is the biggest popularity killer
2. **3-4 minutes is the sweet spot** — The pop single format dominates across all genres
3. **Collaborations outperform solos** — +3.7 popularity points, every audio metric higher
4. **Genre geography is real** — Genres cluster into distinct acoustic-energy quadrants
5. **Faster ≠ happier** — Energy predicts mood better than raw tempo
6. **Explicit content is genre-dependent** — Boosts hip-hop, hurts classical
7. **The loudness war continues** — Louder tracks are more popular, but diminishing returns
8. **Musical key barely matters** — C# slightly over-represented but effect is negligible

---

## Getting Started

### Prerequisites

- **Python 3.9+** (tested on Python 3.11)
- **pip** (Python package manager)
- **Git** (to clone the repository)

### 1. Clone the Repository

```bash
git clone https://github.com/mohammedaimansadhik
cd spotify-data-viz
```

### 2. Create a Virtual Environment (recommended)

```bash
# Create virtual environment
python -m venv venv

# Activate it
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

This installs: `streamlit`, `plotly`, `pandas`, `numpy`, `jupyter`, `nbformat`, `openpyxl`

### 4. Run the Streamlit Dashboard

```bash
streamlit run streamlit_app.py
```

The dashboard opens automatically at `http://localhost:8501`. Use the sidebar to filter by genre and popularity range, and click through the 4 tabs.

### 5. Run the Jupyter Notebook

```bash
jupyter notebook notebooks/analysis.ipynb
```

This opens the notebook in your browser. Click **Cell > Run All** to execute all 12 visualizations.

### 6. Generate the Presentation (optional)

```bash
pip install python-pptx
python create_presentation.py
```

This creates `presentation/spotify_analysis_presentation.pptx`.

---

## Project Structure

```
spotify-data-viz/
├── README.md                          # This file — setup and project documentation
├── proposal.md                        # Project proposal with research questions
├── requirements.txt                   # Python dependencies
├── streamlit_app.py                   # Interactive Streamlit dashboard (4 tabs)
├── create_presentation.py             # Script to generate PPTX slides
├── .gitignore                         # Git ignore rules
├── .streamlit/
│   └── config.toml                    # Streamlit theme configuration
├── data/
│   └── spotify-tracks-dataset-detailed.csv  # Raw dataset (114K tracks)
├── notebooks/
│   ├── analysis.ipynb                 # Jupyter notebook — EDA + 12 visualizations
│   └── executed_analysis.ipynb        # Pre-run notebook with all outputs
└── presentation/
    ├── presentation_outline.md        # Text outline of the slide deck
    └── spotify_analysis_presentation.pptx  # 14-slide presentation
```

## Tools and Technologies

| Tool | Purpose |
|------|---------|
| **Python 3.11** | Programming language |
| **Pandas** | Data manipulation and cleaning |
| **NumPy** | Numerical computations |
| **Plotly** | All interactive visualizations (no Matplotlib/Seaborn) |
| **Streamlit** | Web dashboard framework |
| **Jupyter Notebook** | Exploratory data analysis |
| **GitHub** | Version control and hosting |
| **Streamlit Cloud** | Dashboard deployment |

## Design Choices

- **Plotly only** — All visualizations use Plotly for interactivity (hover, zoom, pan)
- **CVD-safe palette** — Wong color palette adapted for accessibility
- **Explanatory titles** — Each chart title states the finding, not just the variables
- **Dark mode dashboard** — Modern data analytics aesthetic with animated cards
- **Insight callouts** — Every chart accompanied by a Key Insight explanation

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `pip install` fails with SSL error | Add `--trusted-host pypi.org --trusted-host files.pythonhosted.org` |
| Streamlit says "No module named streamlit" | Make sure your virtual environment is activated |
| Charts don't render in Jupyter | Run `pip install plotly` and restart the kernel |
| Dashboard shows "FileNotFoundError" | Make sure you're running from the project root (where `data/` folder is) |
| Port 8501 already in use | Run `streamlit run streamlit_app.py --server.port 8502` |

## License

This project uses the [Spotify Tracks Dataset](https://www.kaggle.com/datasets/saichaitanyareddyai/spotify-tracks-dataset-audio-features) which is released under **CC0: Public Domain**.
