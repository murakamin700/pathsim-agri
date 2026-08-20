# pathsim-agri Tutorial

This tutorial requires approximately 10–15 minutes to complete.

This tutorial demonstrates how to build and run a crop growth simulation using pathsim-agri and PathView. The goal is to predict crop development and yield from daily weather data using a simple process-based crop model.

---
# Getting Started

Step 1. Install PathSim-Agri
Step 2. Open Example Model
Step 3. Run Simulation
Step 4. Create Your Own Model
Step 5. Read Block Reference


## 1. Introduction

pathsim-agri is a crop growth simulation toolbox designed for PathSim and PathView.

The toolbox provides modular building blocks for:

- Crop phenology (GDD/DVS)
- Leaf area development (LAI)
- Radiation interception (APAR)
- Biomass accumulation
- Yield prediction

The default example is a simplified rice growth model driven by temperature and solar radiation.

---

## 2. Installation

Install PathSim, then clone this repository:

```bash
pip install git+https://github.com/murakamin700/pathsim-agri.git

```

## 3. Using PathSim-Agri in PathView

After installation, PathView automatically detects the PathSim-Agri runtime library.
Available crop growth blocks include:
- WeatherSource
- GDD_DVS
- LAI
- APAR
- SimYield


![alt text](/docs/images/pathview_palette.png)


## 4. Opening Example Models

Sample PathView models are provided in:

examples\pathview_graph.pvm

1. Start PathView
2. Select File → Open
3. Open examples/pathview_graph.pvm
4. Click Run

![alt text](/docs/images/open_pvm.png)




## 5. Dataset

The repository contains a complete example dataset and model.

```text
examples/
├── met_data_2021s.csv
└── pathview_graph.pvm
```

The weather dataset includes:

- Date
- Mean temperature
- Solar radiation

Example:

```csv
Date,Tmean,SolarRad
2021/4/1,14.5,19.41
2021/4/2,14.8,19.88
```



## 6. Open the PathView Model

Launch PathView and open:

```text
examples/pathview_graph.pvm
```

The workflow should appear similar to the following:

```text
WeatherSource
     │
     ├──→ GDD_DVS ──→ LAI
     │                 │
     └──────────→ APAR
                       │
           DVS ────────┘
                       ↓
                   SimYield
```

This workflow reproduces a complete crop growth simulation.

## 7. Understanding the Blocks

### WeatherSource

Reads daily weather data from a CSV file.

Outputs:

- Air temperature
- Solar radiation

### GDD_DVS

Calculates:

- Growing Degree Days (GDD)
- Development Stage (DVS)

DVS is normalized as:

- `0` = Emergence / Transplanting
- `1` = Heading
- `2` = Maturity

### LAI

Calculates Leaf Area Index (LAI).

LAI increases during vegetative growth and decreases after heading due to leaf senescence.

### APAR

Calculates Absorbed Photosynthetically Active Radiation.

The model uses:

```text
Solar Radiation
      ↓
     PAR
      ↓
    fPAR
      ↓
    APAR
```

Beer’s law is used to estimate the fraction of intercepted radiation.

### SimYield

Accumulates biomass from APAR and estimates yield using a Harvest Index (HI) approach.

Outputs:

- Harvest Index (HI)
- Yield

## 8. Running the Simulation

Open the model and press the **Run** button in PathView.

The simulation uses:

- Time step: 1 day
- Solver: SSPRK22

After successful execution, crop growth variables are updated day by day.

## 9. Viewing Results

Typical outputs include:

### Development Stage (DVS)

- `0` → Emergence
- `1` → Heading
- `2` → Maturity

### LAI

Leaf Area Index typically follows:

```text
Increase
   ↓
 Peak
   ↓
Decline
```

### APAR

Represents the amount of absorbed radiation available for biomass production.

### Yield

The final grain yield estimated by the model.

## 10. Modifying Parameters

Several parameters strongly influence model behavior.

| Parameter | Description |
|---|---|
| `TTveg` | Thermal time to heading |
| `TTrep` | Thermal time to maturity |
| `LAImax` | Maximum LAI |
| `k` | Light extinction coefficient |
| `Epar` | Radiation use efficiency |
| `HImax` | Maximum harvest index |

Example:

```python
TTveg = 1000
```

Increasing `TTveg` delays heading and maturity.


## 11. Model Concept

The model consists of five major processes:

1. Phenological development (GDD → DVS)
2. Canopy development (LAI)
3. Radiation interception (APAR)
4. Biomass accumulation
5. Yield formation

The approach provides a transparent and computationally efficient framework for crop growth simulation.

For mathematical details, see [`docs/theory.md`](docs/theory.md).