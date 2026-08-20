# Block Reference

This document describes the standard crop growth blocks included
in **PathSim-Agri**.

For installation and model construction, see:
- [Tutorial](tutorial.md)

- [Theory](theory.md)

# Standard Workflow

![alt text](/docs/images/workflow.png)

The standard PathSim-Agri workflow consists of:
WeatherSource

The default workflow is:

```text
WeatherSource
      ↓
   GDD_DVS
      ↓
     LAI
      ↓
     APAR
      ↓
   SimYield
```

---
## WeatherSource

![alt text](/docs/images/Weather Source.png)

### Purpose

Reads daily weather data from a CSV file and supplies meteorological
variables to downstream crop growth blocks.

### Inputs

This block has no input ports.

### Outputs

| Port | Variable | Unit | Description |
|------|----------|------|-------------|
| 0 | Temperature | °C | Daily mean air temperature |
| 1 | Solar Radiation | MJ m⁻² day⁻¹ | Daily solar radiation |

### Parameters

| Parameter | Description |
|------------|------------|
| weather_file | Weather CSV file |
| start_date | Simulation start date |
| end_date | Simulation end date |

### Notes

- Weather data are provided sequentially according to simulation time.
- Input CSV files should contain date, temperature, and radiation data.
``

## GDD_DVS

![alt text](/docs/images/GDD_DVS.png)

### Purpose

Calculates crop development stage (DVS) using Growing Degree Days (GDD).

### Inputs

| Port | Variable |
|------|----------|
| 0 | Temperature |

### Outputs

| Port | Variable | Description |
|------|----------|-------------|
| 0 | DVS | Development stage |
| 1 | dDVS | Daily development  stage |
| 2 | GDD | Growing degree days |

### Parameters

| Parameter | Description |
|------------|------------|
| Tb | Base temperature |
| Tu | Upper temperature limit |
| TTveg | Thermal time to heading |
| TTrep | Thermal time to maturity |

### DVS Scale

| DVS | Growth Stage |
|------|-------------|
| 0 | Emergence / Transplanting |
| 1 | Heading |
| 2 | Maturity |

### Notes

- Thermal time is accumulated daily.
- DVS increases from 0 to 2 during crop development.


## LAI


!![alt text](/docs/images/LAI.png)

Simulates crop canopy development through Leaf Area Index (LAI).

### Inputs

| Port | Variable |
|------|----------|
| 0 | DVS |
| 1 | GDD |

### Outputs

| Port | Variable |
|------|----------|
| 0 | LAI |

### Parameters

| Parameter | Description |
|------------|------------|
| LAImax | Maximum LAI |
| a | Growth shape coefficient |
| b | Growth inflection point |
| rsen | Senescence coefficient |

### Notes

- LAI increases during vegetative growth.
- LAI declines after heading due to senescence.
- LAI approaches zero near maturity.



## APAR

![alt text](/docs/images/APAR.png)

### Purpose

Calculates Absorbed Photosynthetically Active Radiation (APAR).

### Inputs

| Port | Variable |
|------|----------|
| 0 | LAI |
| 1 | Solar Radiation |
| 2 | Photosynthetic efficiency coefficient|

### Outputs

| Port | Variable |
|------|----------|
| 0 | APAR |
| 1 | fPAR |

### Parameters

| Parameter | Description |
|------------|------------|
| k | Light extinction coefficient |

### Equations

$$
PAR = 0.48 \times SolarRadiation
$$

$$
fPAR = 1 - \exp(-k \times LAI)
$$

$$
APAR = PAR \times fPAR
$$

### Notes

- APAR represents absorbed photosynthetically active radiation.
- Typical rice canopy extinction coefficients range between 0.5 and 0.7.



## SimYield

![alt text](/docs/images/SimYield.png)

### Purpose

Estimates biomass accumulation and final grain yield.

### Inputs

| Port | Variable |
|------|----------|
| 0 | DVS |
| 1 | APAR |

### Outputs

| Port | Variable |
|------|----------|
| 0 | HI |
| 1 | Yield |

### Parameters

| Parameter | Description |
|------------|------------|
| Epar | Radiation use efficiency |
| HImax | Maximum harvest index |
| kHI | Harvest index growth coefficient |
| dHI | DVS at HI midpoint |

### Equations

#### Biomass Accumulation

$$
\Delta Biomass = Epar \times APAR
$$

#### Harvest Index

$$
HI = 0 \qquad (DVS < 1)
$$

$$
HI = \frac{HI_{max}}
{1+\exp[-kHI(DVS-dHI)]}
\qquad (DVS \ge 1)
$$

#### Yield

$$
Yield = Biomass \times HI
$$

### Notes

- Biomass accumulates throughout the growing season.
- Harvest index develops during the reproductive stage.
- Yield is typically evaluated at crop maturity (DVS ≈ 2).
- Simulated yield represents potential yield and does not account for water, nutrient, pest, disease, or lodging stresses.


# Block Overview

| Block | Purpose |
|---------|---------|
| WeatherSource | Weather data input |
| GDD_DVS | Phenological development |
| LAI | Canopy development |
| APAR | Radiation interception |
| SimYield | Biomass and yield formation |

