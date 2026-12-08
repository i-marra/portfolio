---
layout: project
title: Automobile A/C Refrigerant Conversion (R-134a to R-1234yf)
description: Thermodynamic comparison of a vapor-compression A/C cycle before and after switching refrigerants, holding cooling capacity and saturation temperatures fixed.
technologies: Thermodynamics, Refrigeration Cycles, Property Tables
image: /assets/images/Screenshot2.png
imagealt: Figure 1: Vapor-compression refrigeration cycle for the automobile A/C system (states 1 to 4).
featured: false
---

<script>
window.MathJax = {
  tex: {
    inlineMath: [['\\(', '\\)']],
    displayMath: [['$$', '$$'], ['\\[', '\\]']]
  },
  startup: {
    ready: () => {
      document.querySelectorAll('script[type^="math/tex"]').forEach(s => {
        const display = s.type.includes('display');
        const el = document.createElement(display ? 'div' : 'span');
        el.textContent = display ? '\\[' + s.textContent + '\\]' : '\\(' + s.textContent + '\\)';
        s.replaceWith(el);
      });
      MathJax.startup.defaultReady();
    }
  }
};
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-chtml.js"></script>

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
| Expansion valve | Isenthalpic ($$h_4 = h_3$$) |

All R-1234yf properties come from the supplied course property tables. Absolute pressures are used throughout.

## Part A: Operating Pressures

$$P_1 = P_4 = P_{sat}(5^\circ\text{C}) = 3.731\ \text{bar}$$

$$P_2 = P_3 = P_{sat}(50^\circ\text{C}) = 13.023\ \text{bar}$$

$$r_p = \frac{P_2}{P_1} = \frac{13.023\ \text{bar}}{3.731\ \text{bar}} = 3.49$$

The R-134a pressure ratio is 3.64, so the change is:

$$\frac{3.49 - 3.64}{3.64} \times 100\% = -4.1\%$$

## Part B: The Four States

### State 1: saturated vapor at 5 °C

Read directly from the table:

$$h_1 = 366.52\ \text{kJ/kg}, \qquad s_1 = 1.5987\ \text{kJ/(kg}\cdot\text{K)}, \qquad v_1 = 0.048235\ \text{m}^3\text{/kg}$$

### State 3: saturated liquid at 50 °C

$$h_3 = h_f(50^\circ\text{C}) = 269.85\ \text{kJ/kg}$$

### State 4: after the expansion valve

The valve is isenthalpic, so $$h_4 = h_3 = 269.85\ \text{kJ/kg}$$ at $$P_4 = 3.731\ \text{bar}$$. At 5 °C, $$h_f = 206.51$$ and $$h_g = 366.52\ \text{kJ/kg}$$.

$$h_{fg} = h_g - h_f = 366.52 - 206.51 = 160.01\ \text{kJ/kg}$$

$$x_4 = \frac{h_4 - h_f}{h_{fg}} = \frac{269.85 - 206.51}{160.01} = 0.396$$

State 4 is a two-phase mixture, about 39.6% vapor by mass (R-134a: 32.9%).

### State 2s: isentropic compressor discharge

Here $$s_{2s} = s_1 = 1.5987\ \text{kJ/(kg}\cdot\text{K)}$$ at $$P_2 = 13.023\ \text{bar}$$.

**First check the region.** At 50 °C the table gives $$s_f = 1.2312$$ and $$s_g = 1.6092\ \text{kJ/(kg}\cdot\text{K)}$$:

$$s_1 = 1.5987 < s_g(50^\circ\text{C}) = 1.6092$$

Because $$s_1 < s_g$$, **state 2s is inside the saturation dome** (a two-phase mixture), so the superheated table can't be used. Find the quality from entropy instead. At 50 °C, $$h_f = 269.85$$, $$h_g = 391.98$$ and $$h_{fg} = 122.13\ \text{kJ/kg}$$.

$$x_{2s} = \frac{s_1 - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = \frac{0.3675}{0.3780} = 0.972$$

$$h_{2s} = h_f + x_{2s}\,h_{fg} = 269.85 + (0.972)(122.13) = 388.59\ \text{kJ/kg}$$

### State 2: actual compressor discharge

Solve $$\eta_c = \dfrac{h_{2s} - h_1}{h_2 - h_1}$$ for $$h_2$$:

$$h_2 = h_1 + \frac{h_{2s} - h_1}{\eta_c} = 366.52 + \frac{388.59 - 366.52}{0.75} = 366.52 + \frac{22.07}{0.75}$$

$$h_2 = 366.52 + 29.42 = 395.94\ \text{kJ/kg}$$

Since $$h_2 = 395.94 > h_g(50^\circ\text{C}) = 391.98\ \text{kJ/kg}$$, the actual discharge is slightly superheated. Interpolating in the 13 bar superheated block ($$h = 392.0$$ at 50 °C and $$398.3$$ at 55 °C):

$$T_2 \approx 50 + \frac{395.94 - 392.0}{398.3 - 392.0}(55 - 50) = 50 + \frac{3.94}{6.30}(5) \approx 53^\circ\text{C}$$

### R-1234yf state table

| State | Description | P (bar) | T (°C) | Phase | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|:---:|:---|:---:|:---:|:---|:---:|:---:|:---:|
| 1 | Sat. vapor, compressor inlet | 3.731 | 5 | Saturated vapor | 366.52 | 1.5987 | 0.048235 |
| 2s | Isentropic discharge | 13.023 | 50 | Two-phase, x = 0.972 | 388.59 | 1.5987 | — |
| 2 | Actual discharge | 13.023 | ≈ 53 | Superheated vapor | 395.94 | — | — |
| 3 | Sat. liquid, condenser outlet | 13.023 | 50 | Saturated liquid | 269.85 | 1.2312 | 0.001010 |
| 4 | Expansion-valve outlet | 3.731 | 5 | Two-phase, x = 0.396 | 269.85 | — | — |


## Part C: System Performance

**Refrigeration effect**

$$q_e = h_1 - h_4 = 366.52 - 269.85 = 96.67\ \text{kJ/kg}$$

**Mass flow rate**

$$\dot{m} = \frac{\dot{Q}_e}{q_e} = \frac{6.50\ \text{kW}}{96.67\ \text{kJ/kg}} = 0.06724\ \text{kg/s}$$

**Compressor power**

$$\dot{W}_c = \dot{m}\,(h_2 - h_1) = (0.06724\ \text{kg/s})(29.42\ \text{kJ/kg}) = 1.978\ \text{kW}$$

**Cooling COP**

$$\text{COP}_R = \frac{\dot{Q}_e}{\dot{W}_c} = \frac{6.50\ \text{kW}}{1.978\ \text{kW}} = 3.29$$

**Condenser heat rejection**

$$\dot{Q}_c = \dot{Q}_e + \dot{W}_c = 6.50 + 1.978 = 8.48\ \text{kW}$$

**Compressor inlet volume flow**

$$\dot{V}_1 = \dot{m}\,v_1 = (0.06724\ \text{kg/s})(0.048235\ \text{m}^3\text{/kg}) = 0.003243\ \text{m}^3\text{/s} = 11.68\ \text{m}^3\text{/h}$$

## Part D: Comparison with R-134a

Percent change is (R-1234yf − R-134a) / R-134a × 100%.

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

**Mass flow change**

$$\Delta\dot{m} = \frac{0.06724 - 0.05031}{0.05031} \times 100\% = +33.6\%$$

**Volume flow change**

$$\Delta\dot{V}_1 = \frac{11.68 - 10.19}{10.19} \times 100\% = +14.6\%$$

**Compressor displacement** (same speed and volumetric efficiency):

$$\frac{V_{d,yf}}{V_{d,134a}} = \frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}} = \frac{11.68}{10.19} = 1.146$$

The compressor needs about 14.6% more displacement.

**Compressor power**

$$\frac{1.978 - 1.79}{1.79} \times 100\% = +10.5\%$$

**Cooling COP**

$$\frac{3.29 - 3.63}{3.63} \times 100\% = -9.5\%$$

**Condenser heat rejection**

$$\frac{8.48 - 8.29}{8.29} \times 100\% = +2.3\%$$

**Operating pressures**

$$\Delta P_{evap} = 3.731 - 3.626 = +0.105\ \text{bar}\ (+2.9\%)$$

$$\Delta P_{cond} = 13.023 - 13.189 = -0.166\ \text{bar}\ (-1.3\%)$$

## Discussion: Why the Hardware Has to Change

Even with the same cooling capacity and evaporator temperature, each kilogram of R-1234yf absorbs about 25% less heat (96.67 vs 129.20 kJ/kg). The system must circulate about 34% more mass, and the compressor inlet volume flow rises about 14.6%. At the same speed and volumetric efficiency, the compressor needs roughly 14.6% more displacement, or it must run faster. It also uses about 10.5% more power, and the COP falls about 9.5%.

The expansion valve must pass 34% more mass flow across a slightly different pressure drop (13.023 to 3.731 bar rather than 13.189 to 3.626 bar), and the flash quality at its outlet rises from 0.329 to 0.396. Its sizing and control have to be re-matched. The condenser also rejects about 2.3% more heat.

For R-1234yf, $$s_1$$ is below $$s_g$$ at the condenser pressure, so ideal compression ends inside the saturation dome. The real compressor, with losses, discharges slightly superheated vapor at about 53 °C.

## Assumptions

- Steady-state operation, negligible pressure losses, and negligible kinetic and potential energy changes.
- Saturated vapor enters the compressor and saturated liquid leaves the condenser.
- Isenthalpic expansion valve and 75% compressor isentropic efficiency for both refrigerants.
- Evaporator and condenser saturation temperatures held fixed during the conversion.
