# Lei Weng I
## Data Science Portfolio

### About Me
I am a student taking CISC7204 Data Science and Data Analytics. I am interested in geospatial data analysis, seismic hazard research and data visualisation. I enjoy turning geophysical and population datasets into interpretable risk insights.

### Technical Skills
- Programming: Python (Pandas, NumPy)
- Visualisation: Matplotlib, Plotly, Folium (interactive map)
- Geospatial & Time-series data processing
- Jupyter Notebook, GitHub, Data cleaning & exploratory analysis

## Project 1: Contrasting Seismicity and Population Exposure Between the Asia-Pacific and the US West Coast, 1990–2023
**Research Question**: Between 1990 and 2023, how do the Asia-Pacific region and the US West Coast differ in:
Earthquake frequency, magnitude distribution, focal depth, exposed population?

**Visualisation**:
<img width="2048" height="1163" alt="04_spatial_distribution" src="https://github.com/user-attachments/assets/f6cb6b4f-ed7a-48fe-bbbc-32ea78768faa" />
<img width="2044" height="847" alt="03_magnitude_depth" src="https://github.com/user-attachments/assets/b26984fa-623d-49e4-b90f-8bcc24a5413b" />

#### Key Findings
- The regional earthquake catalogue exhibits strong interannual variability, with reproducible peaks in 1992, 2010 and 2019.
- No statistically significant long‑term linear trend was detected at the 0.05 level; non‑significance does not imply stable hazard.
- A consistent pattern of missing observations on the final day of each raw time partition was observed.

#### Limitations
- Original data query parameters are unavailable. Magnitude homogenisation was not completed, and negative depth values remain unmodified. Missing end‑of‑partition records may reflect selection bias rather than zero seismic activity.
- Aftershocks are included in the analysis. Welch inference assumes independent annual observations, an assumption compromised by clustering and variable catalogue coverage. HAC standard errors offer only partial robustness, and exploratory thresholds/lags have no multiple‑testing adjustment.
- Scatter plots are not hazard/density maps, and rectangular study boundaries do not correspond to uniform tectonic or administrative zones. Population‑normalised counts do not equal individual risk. The area‑weighted exposure model assumes uniform national population, and overlapping event buffers lack a clear counting rule.

🔗 Project Repository: https://github.com/lwengi/data-science-project
✅ Project Status: Completed

