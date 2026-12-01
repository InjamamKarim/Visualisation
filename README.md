# Data Visualization & Exploratory Analytics Portfolio

A structured collection of data visualization, dimensionality reduction, and applied exploratory data analysis (EDA) notebooks. The repository traces a progression from **foundational visual encoding and statistical graphics** through **manifold learning and network visualization**, culminating in **two end-to-end applied case studies** on astronomical and public transit datasets.

---

## The Narrative Arc

1. **Foundations of Visual Encoding (`sheet_01` – `sheet_05`)**
   - Multi-thread runtime benchmarking, automotive fuel economy trends, and color-space transformations (RGB/HSV hue rotation and 2D HSV color wheels).
   - High-frequency weather station data parsing and temporal aggregation.
   - Kernel Density Estimation (KDE), historical weather-station coverage, demographic population pyramids, and interactive 3D surfaces with Plotly.
   - Custom 3D-to-2D orthographic projection geometry and unit-cube visualization.

2. **Dimensionality Reduction & Manifold Learning (`sheet_06` – `sheet_08`)**
   - Principal Component Analysis (PCA) on histogram distributions and inverse cumulative transforms.
   - Non-linear manifold learning with UMAP on image datasets (including sensitivity to random seeds and Gaussian blurring).
   - Eigenvalue spectrum analysis under varying noise levels ($\sigma$), Classical Multidimensional Scaling (MDS) via double-centering on graph distance matrices, and Spectral Embeddings.
   - Relational graph analysis combining SQLite queries (`online_newspaper.db`) with NetworkX visualizations.

3. **Multi-Faceted Statistical Storytelling (`sheet_09`)**
   - Image channel inspection, comparative lifespan distributions of smokers vs. non-smokers across countries (histograms, dual-axis plots, violin & box plots), and inflation-adjusted salary trajectories with percentile bands.

4. **Applied Capstone Case Studies (`problem_1_*` & `problem_3_*`)**
   - **Problem 1 — Solar System Small-Body Database (`sbdb.csv`):** Exploratory analysis of asteroids and comets—examining orbital mechanics (semi-major axis $a$ vs. eccentricity $e$), object classifications, empirical vs. theoretical albedo-diameter-magnitude ($H$) relationships, and historical discovery biases.
   - **Problem 3 — Regional Public Transit Network Analysis (GTFS + `vg2500.npz`):** Multi-table relational joins across `agency`, `routes`, `trips`, `stops`, and `stop_times` to quantify operator route distributions, path lengths, bus/train hub centrality, and spatial mapping over regional boundaries.

---

## Repository Structure

```text
Visualisation/
├── README.md
├── .gitignore
├── 01_visual_encodings_and_color_spaces/      # Runtimes, MPG fuel economy, HSV color space & hue rotation
├── 02_runtime_scaling_and_weather_timeseries/ # Parallel runtime scaling & 10-min weather station time series
├── 03_kde_and_station_coverage/               # Gaussian KDE smoothing & historical station coverage
├── 04_population_pyramids_and_3d_surfaces/    # US population pyramids & interactive 3D Plotly surfaces
├── 05_3d_projection_and_cube_geometry/        # 3D-to-2D point cloud projection & unit cube geometry
├── 06_pca_histograms_and_umap_images/         # PCA on histograms & UMAP embeddings of image collections
├── 07_pca_spectra_and_classical_mds/          # PCA noise spectra & Classical MDS graph embeddings
├── 08_spectral_embedding_and_newspaper_network/ # Spectral embeddings & online newspaper network (SQLite + NetworkX)
├── 09_lifespan_distributions_and_salary_trends/ # Image channels, smoking/lifespan stats & deflated salary trends
├── Exam.pdf                                     # Final exam problem specification
├── problem_1_solar_system_small_bodies.ipynb    # Solar System Small-Body Database EDA
├── problem_3_public_transit_gtfs.ipynb          # GTFS Public Transit Network & Spatial Analysis
└── data.zip                                     # Compressed datasets for exam problems 1–3
```

---

## Exercise Breakdown

| Sheet | Core Focus | Key Techniques & Libraries | Notebook |
| :--- | :--- | :--- | :--- |
| **01** | Visual encodings & color spaces | `pandas`, `matplotlib`, `cv2` (HSV hue rotation, color wheel) | [Solution_Sheet_1.ipynb](01_visual_encodings_and_color_spaces/Solution_Sheet_1.ipynb) |
| **02** | Benchmarking & weather time series | Log-scale scaling plots, custom CSV parsing (`10min_processed.csv`) | [SHEET_02.ipynb](02_runtime_scaling_and_weather_timeseries/SHEET_02.ipynb) |
| **03** | Density estimation & station history | `scipy.stats.gaussian_kde`, `seaborn`, multi-period temporal splits | [sheet_03.ipynb](03_kde_and_station_coverage/sheet_03.ipynb) |
| **04** | Demographics & interactive 3D | Multi-panel subplots (`population_us.csv`), `plotly.graph_objects` | [Prob_Sheet-4.ipynb](04_population_pyramids_and_3d_surfaces/Prob_Sheet-4.ipynb) |
| **05** | 3D projection geometry | Orthonormal basis vectors, 3D-to-2D scatter projection (`points.npz`) | [solution_sheet_05.ipynb](05_3d_projection_and_cube_geometry/solution_sheet_05.ipynb) |
| **06** | Linear & non-linear DR | `sklearn.decomposition.PCA`, `umap-learn`, 2D convolution blurring | [Solution_06.ipynb](06_pca_histograms_and_umap_images/Solution_06.ipynb) |
| **07** | Spectra & Classical MDS | PCA eigenvalue decay, double-centering Gram matrix MDS | [sheet07.ipynb](07_pca_spectra_and_classical_mds/sheet07.ipynb) |
| **08** | Spectral & graph analytics | `scipy.linalg`, `sqlite3` queries, `networkx` graph layout | [Solution_sheet_08.ipynb](08_spectral_embedding_and_newspaper_network/Solution_sheet_08.ipynb) |
| **09** | Statistical & economic graphics | Violin/box plots (`smokers.npz`), percentile bands (`salaries.npz`) | [Sheet_09.ipynb](09_lifespan_distributions_and_salary_trends/Sheet_09.ipynb) |

---

## Final Exam Case Studies

- **[Problem 1 — Solar System Small-Body Database](problem_1_solar_system_small_bodies.ipynb)**
  - **Dataset:** `sbdb.csv` (from `data.zip` → `data/problem-1/`)
  - **Highlights:** Joint orbital distribution ($a$ vs. $e$), asteroid class filtering, verification of the physical albedo formula $p_V = \left(\frac{1329 \cdot 10^{-H/5}}{D}\right)^2$, and discovery-year trends colored by $\log(a)$.

- **[Problem 3 — Public Transit Network & Spatial Analysis](problem_3_public_transit_gtfs.ipynb)**
  - **Datasets:** GTFS feed (`agency.txt`, `routes.txt`, `trips.txt`, `stops.txt`, `stop_times.txt`) + regional geometry (`vg2500.npz`) from `data.zip` → `data/problem-3/`
  - **Highlights:** Agency route-type breakdowns, path-length computation from trip shapes, identification of top bus and train hubs, and geospatial overlay on regional boundaries.

*(Note: `data.zip` also contains `data/problem-2/` planetary/Voyager ephemeris files, though only Problems 1 and 3 have solution notebooks in this repository.)*

---

## Getting Started

1. **Clone the repository and install dependencies:**
   ```bash
   pip install numpy pandas matplotlib seaborn scipy scikit-learn umap-learn plotly networkx opencv-python imageio jupyter
   ```

2. **Run exercise notebooks:**
   Launch Jupyter from the repository root (or inside each `0X_*/` directory so relative data paths resolve directly):
   ```bash
   jupyter notebook
   ```

3. **Run the final exam notebooks:**
   Unzip `data.zip` and update the input file paths in `problem_1_solar_system_small_bodies.ipynb` / `problem_3_public_transit_gtfs.ipynb` if running locally outside the original exam environment.
