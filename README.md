README.md

# PathSim-Agri

Crop Growth Toolbox for PathSim

PathSim-Agri is a lightweight crop growth simulation toolbox for PathSim and PathView.

The toolbox provides modular crop growth blocks for simulating crop development, canopy growth, biomass production, and yield formation from daily weather data.

Current implementation focuses on a rice growth model based on a process-oriented approach.

---

## Overview

PathSim-Agri is designed to:

- Simulate crop growth using daily weather data
- Support visual model construction in PathView
- Provide reusable crop model blocks
- Facilitate research, education, and model prototyping

The model follows the classical crop growth process:

1. Phenological development
2. Canopy development
3. Radiation interception
4. Biomass accumulation
5. Yield formation

## Model Scope

PathSim-Agri simulates potential crop growth under non-limiting conditions.

The current implementation does not explicitly represent yield-reducing factors such as:

- Water stress
- Nitrogen deficiency
- Pest and disease damage
- Lodging
- Heat stress
- Cold stress

Therefore, simulated yield should be interpreted as potential yield rather than actual farm yield.


---

## Workflow

![alt text](/docs/images/workflow.png)

The standard crop growth workflow is:

```text
WeatherSource
      │
      ├──────→ GDD_DVS ──→ 
      │            ↓     │             
      │           LAI    │
      │            ↓     │
      └────────→ APAR    │
                   ↓     │
             SimYield ───┘
                                    
```

### Main Components

| Block | Function |
|---------|---------|
| WeatherSource | Reads daily weather data |
| GDD_DVS | Phenology simulation |
| LAI | Leaf area development |
| APAR | Absorbed PAR calculation |
| SimYield | Biomass and yield formation |

---

## Features

- Weather-driven crop simulation
- Growing Degree Day (GDD) phenology
- Development Stage (DVS) estimation
- Leaf Area Index (LAI) simulation
- Absorbed PAR (APAR) calculation
- Biomass accumulation
- Yield prediction
- Modular block architecture
- PathView integration
- CSV weather data support

---

## Installation

### Clone Repository

```bash
pip install git+https://github.com/murakamin700/pathsim-agri.git

```

### Install PathSim-Agri

To use crop growth blocks as a runtime library:

```bash
pip install -e .

or

python -m pip install -e . 

``` 
The -e option installs PathSim-Agri in editable mode, allowing the latest source code to be used immediately.

After installation, crop growth blocks are available
from the PathSim-Agri runtime library.


## Using pathsim-agri.py in PathView
### Important Note
Unlike the built-in PathSim-Chem library, PathSim-Agri is currently distributed as an external toolbox.
After installing the package, you may need to load the toolbox in PathView before the agricultural blocks become available.

## Loading the Toolbox in PathView
### Method  (Recommended): Load from File

### Start PathView.
![alt text](./docs/images/step%201.png)


### Open
![alt text](./docs/images/step%20２.png)


### Add Toolbox From File
![alt text](./docs/images/step%203.png)



## Quick Start

See:
- [tutorial](./docs/tutorial.md)
- [block_reference](./docs/block_reference.md)
- [theory](./docs/theory.md)


### Open PathView Model


examples/pathview_graph.pvm
```
Open the model in PathView and run the simulation.
```

## Theory

The crop growth model consists of five modules:

### 1. Phenology

Development rate is determined from Growing Degree Days (GDD).

```
Temperature → GDD → DVS
```

### 2. Canopy Development

Leaf Area Index (LAI) is estimated as a function of crop development stage.

### 3. Radiation Interception

Absorbed photosynthetically active radiation (APAR) is calculated from:

```
Solar Radiation × Light Interception
```

### 4. Biomass Production

Biomass accumulation is estimated from APAR.

### 5. Yield Formation

Final yield is derived from biomass and harvest index relationships.

For details, see:

```text
docs/theory.md
```

---

## Input Data

### Example Weather File

```text
examples/met_data_2021s.csv
```

Example:

```csv
Date,Tmean,SolarRad
2021/4/1,14.5,19.41
2021/4/2,14.8,19.88
```

### Required Variables

| Variable | Description |
|-----------|-------------|
| Date | Observation date |
| Temperature | Daily mean temperature |
| Solar Radiation | Daily solar radiation |

---

## Example Files

```text
examples/
├── met_data_2021s.csv
└── pathview_graph.pvm
```

---

## Documentation

Detailed documents are available in:

```text
docs/
├── tutorial.md
├── theory.md
└── block_reference.md
```

### Tutorial

Step-by-step introduction for new users.

### Theory

Mathematical and biological background.

### Block Reference

Detailed specification of each simulation block.

---

## Validation

The implementation was validated against the original Excel-based crop growth model.

The following outputs were compared:

- Phenology
- LAI
- APAR
- Biomass
- Yield

Simulation results were confirmed to be consistent with reference spreadsheet calculations.

---

## Citation

If you use PathSim-Agri in research, please cite:

```text
Murakami, N.
PathSim-Agri: Crop Growth Toolbox for PathSim.
GitHub Repository.
```

You may also include a `CITATION.cff` file for GitHub citation support.

---

## License

**PathSim-Agri (this project)**

PathSim-Agri is a separate Python package that imports and subclasses PathSim components. The PathSim source code is not included in this project.

PathSim-Agri's original code is **not currently licensed under MIT or another open-source license**. It has not been publicly released. Rights ownership and permission for use, modification, redistribution, and commercial exploitation are to be confirmed and authorized by the National Agriculture and Food Research Organization (NARO). No general license to PathSim-Agri's original code is granted by this README.

Provision to individual agricultural producers for their own learning or farming activities, and access by selected development collaborators, are subject to separately approved terms. GitHub access does not itself authorize redistribution or commercial use. Third-party redistribution, paid services, or organizational/commercial use may require separate authorization and may be subject to fees, depending on the approved terms.

**PathSim (external dependency)**

PathSim, developed by Milan Rother, is a separate project under the MIT License. Its license permits commercial use, modification, and redistribution, subject to its conditions including retention of copyright and license notices. Importing or subclassing PathSim does not automatically apply its MIT License to PathSim-Agri's original code. See the [PathSim LICENSE](https://github.com/pathsim/pathsim/blob/master/LICENSE.txt).

**Future release**

An open-source release of PathSim-Agri, potentially under MIT, may be considered after the necessary rights clearance and NARO approval. Until a PathSim-Agri-specific license is formally approved, the MIT License for PathSim must not be interpreted as permission to use or redistribute PathSim-Agri's original code.

---

MIT License

See the LICENSE file for details.

---

## Acknowledgements

This project was developed to support crop growth modeling,
process-based simulation research, and educational applications
using PathSim and PathView.
````

