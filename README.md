# Third Place Persona: Measuring Social Characteristics of Bookstores

Analyzing the relationship between urban network centrality and third place characteristics of bookstores in Brooklyn and Queens, NYC.

## Overview

This project uses computational methods to measure whether a bookstore's position in the street network predicts its function as a "third place": a social space outside home and work where people gather informally.

## Methodology

1. **Network Analysis**: Extract street networks for Brooklyn & Queens from OpenStreetMap, compute closeness and betweenness centrality for all nodes
2. **Bookstore Data**: Collect bookstore locations from OSM, map to nearest network nodes
3. **Review Collection**: Gather Google Places reviews for all bookstores, filter out closed locations
4. **LLM Classification**: Use Qwen 2.5 14B to classify each review against 8 third place dimensions from Langlais & Vaux (2022)
5. **Aggregation**: Calculate per-location scores (proportion of reviews mentioning each dimension)
6. **Analysis**: Correlate centrality metrics with third place scores

## Third Place Dimensions

Based on Langlais & Vaux (2022) framework:
- Relationship Initiation & Maintenance
- Equalizer (welcoming to all)
- Communication as Main Activity
- Active & Passive Engagement
- Reciprocity (regulars, recognition)
- People Over Place
- Playful Mood
- Cognitive Separation & Reprieve

## Data

- **Borough boundaries**: NYC Open Data (included in `data/shapefiles/`)
- **Street networks**: Generated via OSMnx
- **Bookstore locations**: OpenStreetMap features
- **Reviews**: Google Places API 
- **Final outputs**: `data/processed/` (centrality scores, location scores)

## Requirements

## Setup

1. Clone repository
2. Create `.env` file with Google Places API key:
```
   GOOGLE_PLACES_API_KEY=your_key_here
```
3. Install [Ollama](https://ollama.ai) and pull Qwen model:
```bash
   ollama pull qwen2.5:14b
```
4. Setup Python virtual environment, and install requirements:
```bash
pip install -r requirements.txt
```

## Notebooks

Run in order:

1. `01_data_prep.ipynb` - Download networks and bookstore locations
2. `02_centrality_metrics.ipynb` - Calculate network centrality
3. `03_collect_reviews.ipynb` - Fetch Google Places reviews
4. `04_classify_reviews.ipynb` - LLM classification of reviews
5. `05_analysis.ipynb` - Correlation analysis and visualization

## Results

- **Sample**: 299 reviews across 59 bookstores in Brooklyn & Queens

## Citation
```
Rahman, M. (2025). Third Place Persona: Measuring Social Characteristics of Bookstores. 
GitHub: github.com/msradam/third-place-persona
```

## References

Langlais, M. R., & Vaux, D. E. (2022). Establishing and Testing a Quantitative Measure for Evolving Third-Place Characteristics. *International Journal of Technology and Human Interaction*, 18(1), 1-15.

## License

MIT License Copyright (c) 2025 Adam Munawar Rahman