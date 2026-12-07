---
title: Automobile A/C Refrigerant Conversion (R-134a to R-1234yf)
description: Thermodynamic comparison of a vapor-compression A/C cycle before and after switching refrigerants, holding cooling capacity and saturation temperatures fixed.
technologies: Thermodynamics, Refrigeration Cycles, Property Tables
image: /assets/images/YOUR-IMAGE.jpg
imagealt: Describe your picture here
featured: false
---

**Course:** MAE 2210

## Objective

Redesign an automobile air-conditioning system to use R-1234yf instead of R-134a. The system must give the same evaporator cooling capacity at the same evaporator temperature. The goal is to find what changes when only the refrigerant changes.

| Requirement | Value |
|---|---|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5 °C |
| Condenser saturation temperature | 50 °C |
| Compressor inlet / condenser outlet | Sat. vapor / sat. liquid |
| Compressor isentropic efficiency | 0.75 |
| Expansion valve | Isenthalpic (h4 = h3) |

All R-1234yf properties come from the supplied course property tables. Absolute pressures are used throughout.

## Part A: Operating Pressures

```
P1 = P4 = Psat(5 °C)  = 3.731 bar
P2 = P3 = Psat(50 °C) = 13.023 bar

        P2     13.023 bar
r_p = ----- = ------------ = 3.49       (R-134a: 3.64, a 4.1% drop)
        P1      3.731 bar
```

## Part B: The Four States

**State 1** (saturated vapor, 5 °C), read from the table:

```
h1 = 366.52 kJ/kg    s1 = 1.5987 kJ/(kg·K)    v1 = 0.048235 m³/kg
```

**State 3** (saturated liquid, 50 °C):

```
h3 = 269.85 kJ/kg
```

**State 4** (isenthalpic expansion, h4 = h3 = 269.85 kJ/kg). At 5 °C: hf = 206.51, hg = 366.52 kJ/kg.

```
hfg = 366.52 - 206.51 = 160.01 kJ/kg

        h4 - hf     269.85 - 206.51
x4 = ---------- = ----------------- = 0.396
         hfg            160.01
```

**State 2s** (isentropic discharge, s2s = s1 = 1.5987 at P2 = 13.023 bar).

First check the region. At 50 °C: sf = 1.2312, sg = 1.6092 kJ/(kg·K).

```
s1 = 1.5987  <  sg(50 °C) = 1.6092
```

Because s1 < sg, state 2s is **inside the saturation dome** (a two-phase mixture), so the superheated table can't be used. Use quality instead. At 50 °C: hf = 269.85, hg = 391.98, hfg = 122.13 kJ/kg.

```
         s1 - sf        1.5987 - 1.2312     0.3675
x2s = ------------- = ------------------- = -------- = 0.972
        sg - sf         1.6092 - 1.2312     0.3780

h2s = hf + x2s * hfg = 269.85 + (0.972)(122.13) = 388.59 kJ/kg
```

**State 2** (actual discharge). Solve ηc = (h2s - h1)/(h2 - h1) for h2:

```
                  h2s - h1                  388.59 - 366.52
h2 = h1 + ---------------- = 366.52 + ------------------- 
                   ηc                          0.75

   = 366.52 + 22.07/0.75 = 366.52 + 29.42 = 395.94 kJ/kg
```

Since h2 = 395.94 > hg(50 °C) = 391.98 kJ/kg, the actual discharge is slightly superheated. Interpolating in the 13 bar superheated block (h = 392.0 at 50 °C, 398.3 at 55 °C):

```
                 395.94 - 392.0
T2 ≈ 50 + ---------------------- (55 - 50) = 50 + (3.94/6.30)(5) ≈ 53 °C
                398.3 - 392.0
```

### R-1234yf state table

| State | Description | P (bar) | T / phase | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|---|---|---|---|---|---|---|
| 1 | Sat. vapor, compressor inlet | 3.731 | 5 °C, sat. vapor | 366.52 | 1.5987 | 0.048235 |
| 2s | Isentropic discharge | 13.023 | two-phase, x = 0.972 | 388.59 | 1.5987 | — |
| 2 | Actual discharge | 13.023 | superheated, ≈ 53 °C | 395.94 | — | — |
| 3 | Sat. liquid, condenser outlet | 13.023 | 50 °C, sat. liquid | 269.85 | 1.2312 | 0.001010 |
| 4 | Expansion-valve outlet | 3.731 | two-phase, x = 0.396 | 269.85 | — | — |

## Part C: System Performance

```
Refrigeration effect:
q_e = h1 - h4 = 366.52 - 269.85 = 96.67 kJ/kg

Mass flow rate:
         Q_e        6.50 kW
m  =  ------- = --------------- = 0.06724 kg/s
         q_e     96.67 kJ/kg

Compressor power:
W_c = m (h2 - h1) = (0.06724 kg/s)(29.42 kJ/kg) = 1.978 kW

Cooling COP:
          Q_e       6.50 kW
COP_R = ------- = ----------- = 3.29
          W_c      1.978 kW

Condenser heat rejection:
Q_c = Q_e + W_c = 6.50 + 1.978 = 8.48 kW

Compressor inlet volume flow:
V1 = m * v1 = (0.06724 kg/s)(0.048235 m³/kg) = 0.003243 m³/s = 11.68 m³/h
```

## Part D: Comparison with R-134a

Percent change = (R-1234yf − R-134a) / R-134a × 100%.

| Quantity | Units | R-134a | R-1234yf | Change |
|---|---|---|---|---|
| Evaporator pressure | bar abs | 3.626 | 3.731 | +2.9% |
| Condenser pressure | bar abs | 13.189 | 13.023 | −1.3% |
| Pressure ratio | — | 3.64 | 3.49 | −4.1% |
| Refrigeration effect | kJ/kg | 129.20 | 96.67 | −25.2% |
| Refrigerant mass flow rate | kg/s | 0.05031 | 0.06724 | +33.6% |
| Compressor discharge enthalpy | kJ/kg | 286.22 | 395.94 | n/a* |
| Compressor power | kW | 1.79 | 1.98 | +10.5% |
| Cooling COP | — | 3.63 | 3.29 | −9.5% |
| Condenser heat rejection | kW | 8.29 | 8.48 | +2.3% |
| Compressor inlet volume flow | m³/h | 10.19 | 11.68 | +14.6% |
| Required compressor displacement | — | 1.00 (ref.) | 1.146 | +14.6% |

*Enthalpies use different reference states for each refrigerant, so absolute values aren't directly comparable.

**Displacement.** With the same speed and volumetric efficiency:

```
Vd,yf      V1,yf      11.68
------- = -------- = ------- = 1.146   (about 14.6% more displacement)
Vd,134a   V1,134a     10.19
```

## Discussion: Why the Hardware Has to Change

Even with the same cooling capacity and evaporator temperature, each kilogram of R-1234yf absorbs about 25% less heat (96.67 vs 129.20 kJ/kg). The system must circulate about 34% more mass, and the compressor inlet volume flow rises about 14.6%. At the same speed and volumetric efficiency, the compressor needs roughly 14.6% more displacement, or it must run faster. It also uses about 10.5% more power, and the COP falls about 9.5%.

The expansion valve must pass 34% more mass flow across a slightly different pressure drop (13.023 to 3.731 bar rather than 13.189 to 3.626 bar), and the flash quality at its outlet rises from 0.329 to 0.396. Its sizing and control have to be re-matched. The condenser also rejects about 2.3% more heat.

For R-1234yf, s1 is below sg at the condenser pressure, so ideal compression ends inside the saturation dome. The real compressor, with losses, discharges slightly superheated vapor at about 53 °C.

## Assumptions

- Steady-state operation, negligible pressure losses, and negligible kinetic and potential energy changes.
- Saturated vapor enters the compressor and saturated liquid leaves the condenser.
- Isenthalpic expansion valve and 75% compressor isentropic efficiency for both refrigerants.
- Evaporator and condenser saturation temperatures held fixed during the conversion.

