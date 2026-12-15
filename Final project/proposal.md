# Project Proposal — Spotify Audio Features Analysis

**Course:** Data Visualization — Final Individual Project  
**Term:** Winter 2026/2027  
**Author:** Mohammed Aiman Sadhik
**Date:** December 2026

---

## 1. Project Title

**What Makes Music Popular? A Data-Driven Analysis of 114,000 Spotify Tracks**

## 2. Motivation

Music streaming has fundamentally changed how songs become popular. Spotify alone has over 100 million tracks, and their recommendation algorithm relies heavily on audio features — numerical measurements of a song's danceability, energy, valence (happiness), acousticness, and more.

This project investigates whether these measurable audio characteristics can explain (or even predict) why some songs become popular while others do not. Understanding these patterns has implications for artists, producers, and the music industry.

## 3. Dataset

| Property | Detail |
|----------|--------|
| **Source** | [Kaggle — Spotify Tracks Dataset (Audio Features)](https://www.kaggle.com/datasets/saichaitanyareddyai/spotify-tracks-dataset-audio-features) |
| **Size** | 114,000 tracks, 20 columns, 19.4 MB |
| **Genres** | 114 unique genres |
| **Artists** | 31,437 unique artists |
| **License** | CC0: Public Domain |
| **Time Period** | Cross-sectional (current Spotify catalog snapshot) |

### Key Variables

| Variable | Type | Description |
|----------|------|-------------|
| `popularity` | Numerical (0-100) | Spotify's popularity score based on recent play count |
| `danceability` | Numerical (0-1) | How suitable a track is for dancing |
| `energy` | Numerical (0-1) | Intensity and activity level |
| `valence` | Numerical (0-1) | Musical positiveness / happiness |
| `acousticness` | Numerical (0-1) | Confidence the track is acoustic |
| `instrumentalness` | Numerical (0-1) | Predicts whether a track has no vocals |
| `loudness` | Numerical (dB) | Overall loudness |
| `tempo` | Numerical (BPM) | Estimated speed |
| `speechiness` | Numerical (0-1) | Presence of spoken words |
| `liveness` | Numerical (0-1) | Presence of a live audience |
| `key` | Categorical (0-11) | Musical key (C, C#, D, ...) |
| `mode` | Categorical (0-1) | Major or minor scale |
| `explicit` | Boolean | Whether the track has explicit content |
| `track_genre` | Categorical | Genre classification |
| `duration_ms` | Numerical | Track duration in milliseconds |
| `artists` | Text | Artist name(s) |

## 4. Research Questions

The central narrative is: **"What is the science behind a hit song?"**

Each question is multi-dimensional — it relates two or more variables across groups or categories:

1. **Energy x Danceability x Popularity x Genre** — Do high-energy, danceable songs achieve greater popularity, and does this differ by genre?
2. **Acousticness x Energy x Genre** — How do genres position themselves in the acoustic-electronic, calm-energetic space?
3. **Hit Formula (Multi-feature x Popularity)** — Is there a "hit song formula"? How do audio features separate top-10% tracks from the rest?
4. **Duration x Popularity x Genre** — How does song duration relate to popularity across genres?
5. **Explicit x Popularity x Genre** — Do explicit songs perform differently, and how does this vary by genre?
6. **Tempo x Valence x Genre** — Are faster songs happier? What role does energy play?
7. **Key x Mode x Popularity** — Which musical keys and modes dominate in high-popularity tracks?
8. **Top Artists x Multi-feature Radar** — How do top artists' audio fingerprints compare across dimensions?
9. **Collaboration vs Solo x Multi-feature** — Do collaborative tracks have different audio profiles than solo tracks?
10. **Loudness x Popularity x Genre** — Is there a "loudness war"? How does loudness correlate with popularity?
11. **Danceability x Valence x Genre (Density)** — How do genre popularity profiles differ in the danceability-valence space?
12. **Feature Correlation x Popularity** — What combination of features best predicts high popularity?

## 5. Planned Visualizations

| Question | Chart Type | Dimensions |
|----------|-----------|------------|
| Q1 | Scatter plot | 4D (x, y, size, color) |
| Q2 | Scatter plot (bubbles) | 3D (x, y, size+color) |
| Q3 | Radar chart | 7D (7 audio features) |
| Q4 | Grouped bar chart | 3D (duration, popularity, genre) |
| Q5 | Violin plot | 3D (genre, popularity, explicit) |
| Q6 | Bubble chart | 4D (tempo, valence, energy, genre) |
| Q7 | Faceted bar chart | 3D (key, mode, popularity) |
| Q8 | Multi-trace radar | 7D per artist |
| Q9 | Difference bar chart | 8D (8 features compared) |
| Q10 | Scatter plot | 3D (loudness, popularity, genre) |
| Q11 | Density contour (faceted) | 3D (danceability, valence, genre) |
| Q12 | Horizontal bar chart | 10D (10 feature correlations) |

**All visualizations use Plotly only** (no Matplotlib or Seaborn), with a CVD-safe (Color Vision Deficiency) color palette adapted from the Wong palette.

## 6. Interactive Dashboard Plan

A multi-tab **Streamlit** dashboard with:

- **Sidebar filters:** Genre multi-select (114 genres), popularity range slider
- **Tab 1 — Overview:** KPI metrics, hit formula radar, feature correlations
- **Tab 2 — Genre Explorer:** Genre audio landscape scatter, explicit vs clean analysis
- **Tab 3 — Hit Anatomy:** Interactive X/Y feature explorer with selectable axes
- **Tab 4 — Deep Dive:** Solo vs collab, tempo vs mood, key-mode analysis

**Deployment:** Streamlit Community Cloud (free, connected to GitHub repository)

## 7. Design Principles

- **Explanatory titles:** Each chart title states the insight/takeaway, not just the variables
- **Decluttered design:** Minimal gridlines, no chart-junk, muted grey for context with highlight color for focus
- **CVD-safe palette:** Accessible to users with color vision deficiencies
- **Dark mode UI:** Modern, professional data analytics aesthetic with glassmorphism effects
- **Insight callouts:** Each visualization accompanied by a "Key Insight" card explaining the finding

## 8. Tools and Technologies

| Tool | Purpose |
|------|---------|
| Python 3.11 | Programming language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computations |
| Plotly | All interactive visualizations |
| Streamlit | Web dashboard framework |
| Jupyter Notebook | Exploratory data analysis |
| GitHub | Version control and hosting |
| Streamlit Cloud | Dashboard deployment |

## 9. Data Cleaning Plan

1. Load raw CSV (114,000 rows)
2. Remove rows with missing values (found: 3 rows)
3. Remove duplicate rows (found: 450 duplicates)
4. Feature engineering: convert duration to minutes, create popularity tiers, map key/mode to names, detect collaborations
5. Final clean dataset: **113,549 tracks**

## 10. Timeline

| Week | Task |
|------|------|
| Week 1 | Dataset selection, proposal, initial EDA |
| Week 2 | Complete Jupyter notebook with all 12 visualizations |
| Week 3 | Build and style Streamlit dashboard |
| Week 4 | Create presentation, deploy dashboard, final polish |
| **Deadline** | **Friday, 05.02.2027** |

## 11. Expected Outcomes

- Jupyter notebook with comprehensive EDA and 12 publication-ready visualizations
- Interactive Streamlit dashboard deployed online
- 14-slide presentation summarizing methodology and findings
- Public GitHub repository with all project files
- Clear answer to: "What makes music popular on Spotify?"

## 12. References

- Kaggle Dataset: https://www.kaggle.com/datasets/saichaitanyareddyai/spotify-tracks-dataset-audio-features
- Spotify Web API Audio Features: https://developer.spotify.com/documentation/web-api/reference/get-audio-features
- Wong, B. (2011). Color blindness. Nature Methods, 8(6), 441.
