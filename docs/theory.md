# Theory

## Overview
The crop growth model implemented in **pathsim-agri** is a simplified process-based rice growth model driven by two primary environmental variables:

- Solar radiation (energy source for photosynthesis)
- Thermal time (Growing Degree Days, GDD)

The model integrates:

- Phenological development (WeatherSource and GDD_DVS)
- Canopy development (LAI)
- Radiation interception (APAR)
- Biomass production (SimYield)
- Yield formation (SimYield)

  using a daily time-step simulation framework.

## Model Assumptions

The current version of PathSim-Agri represents crop growth under
potential production conditions.

The model assumes that:

- Water supply is non-limiting
- Nutrient availability is non-limiting
- No pest or disease damage occurs
- No lodging occurs
- No severe heat or cold stress occurs

Therefore, simulated biomass and yield represent potential production
determined primarily by solar radiation and temperature.

Actual field yields may be lower because of environmental and
management constraints that are not represented in the current model.

---
# 1. Phenological Development
Crop development is represented using the **Development Stage (DVS)** concept.

| DVS | Growth Stage |
|------|-------------|
| 0 | Emergence / Transplanting |
| 1 | Heading |
| 2 | Physiological Maturity |

Development progresses according to accumulated thermal time.

### Growing Degree Days (GDD)
A simple thermal time model is used:

$$
GDD_t =
\max \left(
0,
\min(\bar{T}_t,T_u)-T_b
\right)
$$

where:

| Symbol | Description |
|---------|-------------|
| $\bar{T}_t$ | Daily mean temperature |
| $T_b$ | Base temperature |
| $T_u$ | Upper temperature threshold |

#### Development Stage (DVS)

The daily increase in development stage is:

$$
\Delta DVS_t =
\begin{cases}
\dfrac{GDD_t}{TT_{veg}} & DVS < 1 \\
\dfrac{GDD_t}{TT_{rep}} & 1 \le DVS < 2 \\
0 & DVS \ge 2
\end{cases}
$$

$$
DVS_{t+1}=DVS_t+\Delta DVS_t
$$

where:

| Parameter | Description |
|-----------|-------------|
| $TT_{veg}$ | Thermal time from transplanting to heading |
| $TT_{rep}$ | Thermal time from heading to maturity |


The simulation terminates at:

$$
DVS = 2.0
$$

---
# 2. Canopy development 
Leaf Area Index (LAI) determines canopy size and radiation interception.
## Pre-heading Growth
LAI follows a logistic growth function:

$$
LAI_t=
\begin{cases}
\dfrac{LAI_{max}}
{1+e^{-a(DVS_t-b)}}
&
DVS < 1
\\
LAI_t^{(post)}
&
DVS \ge 1
\end{cases}
$$

where:
| Parameter | Description |
|------------|-------------|
| $LAI_{max}$ | Maximum LAI |
| $a$ | Growth shape parameter |
| $b$ | Inflection point |

## Post-heading Senescence

After heading:

$$
LAI_{t+1}^{(post)}=LAI_t^{(post)}
\exp(-r_{sen}\Delta DVS_t)
$$

where:
| Parameter | Description |
|------------|-------------|
| $r_{sen}$ | Senescence coefficient |

For the simplified model:

$$
LAI = 0
\quad (DVS > 2)
$$

---
# 3. Radiation Interception
Crop growth depends on absorbed photosynthetically active radiation (APAR).
Approximately 48% of incoming solar radiation is assumed to be photosynthetically active radiation (PAR):

$$
PAR = 0.48 \times SolarRadiation
$$

### Beer’s Law
Fraction of absorbed PAR:

$$
fPAR=1-\exp(-k \cdot LAI)
$$

where:
| Parameter | Description |
|------------|-------------|
| $k$ | Light extinction coefficient |

### Absorbed PAR

$$
APAR=PAR \times fPAR
$$

where:
| Variable | Description |
|------------|-------------|
| $APAR$ | Absorbed photosynthetically active radiation |
Typical values of:

$$
k = 0.5\sim0.7
$$

for rice canopies

---

# 4. Biomass Production
Daily biomass accumulation is calculated using a Radiation Use Efficiency (RUE) approach.

### Temperature Response Function (Optional)
In advanced implementations:

$$
g_T=
\begin{cases}
0 & \bar{T} \le T_b \\
\dfrac{\bar{T}-T_b}{T_{opt}-T_b} & T_b < \bar{T} < T_{opt} \\
\dfrac{T_c-\bar{T}}{T_c-T_{opt}} & T_{opt} < \bar{T} < T_c \\
0 & \bar{T} \ge T_c
\end{cases}
$$

where:
| Parameter | Description |
|------------|-------------|
| $T_{opt}$ | Optimum temperature |
| $T_c$ | Critical temperature |

The default implementation often sets:

$$
g_T = 1.0
$$

### Daily Biomass Increment

$$
\Delta W_t=
\varepsilon_{PAR}
\times APAR_t
\times g_T
$$

Cumulative biomass:

$$
W_{t+1}=
W_t+\Delta W_t
$$

where:
| Parameter | Description |
|------------|-------------|
| $\varepsilon_{PAR}$ | Radiation Use Efficiency (RUE) |
| $APAR_t$ | Absorbed PAR |
| $g_T$ | Temperature response factor |
 
Maintenance respiration is implicitly included in the RUE coefficient.
---

# 5. Yield Formation
Yield is estimated using the **Harvest Index (HI)** concept.

## Before Heading

$$
HI=0
$$

## After Heading

$$
HI_t=
\frac{HI_{max}}
{1+\exp[-c(DVS_t-d)]}
$$

where:
| Parameter | Description |
|------------|-------------|
| $HI_{max}$ | Maximum harvest index |
| $c$ | Shape parameter |
| $d$ | DVS midpoint |

### Yield at Maturity

$$
Yield=
HI_{mat}
\times W_{mat}
$$

where:
| Variable | Description |
|------------|-------------|
| $HI_{mat}$ | Harvest index at maturity |
| $W_{mat}$ | Biomass at maturity |


Optional grain conversion factors and moisture corrections may be applied.
---

# 6. Daily Simulation Algorithm
Daily calculations follow this sequence:
1. Calculate GDD from temperature
2. Update DVS
3. Calculate LAI
4. Calculate PAR and APAR
5. Calculate temperature response factor (optional)
6. Calculate biomass increment
7. Update Harvest Index
8. Compute yield at maturity

---
# 7. Default Parameter Values

Typical values for Japanese japonica rice:

| Parameter | Typical Value |
|------------|------------|
| $T_b$ | 10 °C |
| $T_u$ | 35 °C |
| $T_{opt}$ | 28 °C |
| $T_c$ | 40 °C |
| $TT_{veg}$ | 900–1200 °Cd |
| $TT_{rep}$ | 700–900 °Cd |
| $LAI_{max}$ | 4.5–6.5 |
| $a$ | 12–18 |
| $b$ | 0.6–0.7 |
| $r_{sen}$ | 2–4 |
| $k$ | 0.55–0.65 |
| $\varepsilon_{PAR}$ | 3.0–3.8 g MJ⁻¹ PAR |
| $HI_{max}$ | 0.50 ± 0.05 |
| $c$ | 12–18 |
| $d$ | 1.35–1.45 |
---

# 8. Future Extensions
Because these stress factors are not yet represented,
the current model estimates potential yield rather than actual yield.

Future versions may include stress modules that reduce biomass
production and grain yield under adverse conditions.
The framework can be extended to include:
- Water stress
- Nitrogen stress
- Maintenance respiration
- Growth respiration
- Organ-specific biomass allocation
- Lodging effects
- Heat stress
- Cold stress
- Additional crop species

These features can be implemented as independent PathSim blocks while preserving the modular architecture of **pathsim-agri**.
---

# Figure 1. Model Structure

![alt text](/docs/images/workflow.png)

*Workflow structure of the pathsim-agri crop growth model implemented in PathView.*

## Scientific Basis

The PathSim-Agri rice model is based on a simplified process-based crop growth framework integrating:

- thermal-time driven phenology (DVS)
- canopy light interception using Beer–Lambert's law
- biomass accumulation using radiation use efficiency (RUE)
- grain yield estimation through harvest index (HI)

Key references:

1. Monteith, J.L. (1977). Climate and the Efficiency of Crop Production in Britain. Philos. Trans. R. Soc. Lond. B.
2. Bouman, B.A.M. et al. (2001). ORYZA2000: Modeling Lowland Rice. IRRI.
3. Goudriaan, J., and van Laar, H.H. (1994). Modelling Potential Crop Growth Processes.
4. Donald, C.M., and Hamblin, J. (1976). The Biological Yield and Harvest Index of Cereals as Agronomic and Plant Breeding Criteria.