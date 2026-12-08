---
layout: project
title: Lightweight Pedestrian Truss Bridge (12 m Span)
description: "Statics-based design of a 12 m steel Parker truss pedestrian bridge: method of joints, buckling and yield checks, unit-load deflection, and a three-iteration mass comparison ending at 123 kg."
technologies: Statics, Method of joints and sections, Unit-load (virtual work) deflection, Euler buckling, Steel tube sizing
image: /assets/images/dimensions.png
imagealt: "Dimensioned drawing of a 12 m Parker truss with a polygonal top chord and a tube schedule"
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

**Course:** ENGRD 2020

## 1. Executive summary

A pedestrian bridge must span 12 m and carry 30 kN while using as little steel as possible. The bridge has two identical side trusses, so each truss carries 15 kN. I screened four statically determinate layouts (Pratt, Howe, Warren with verticals, Parker), chose the **Parker truss**, and analyzed it by hand: method of joints, a method-of-sections check, yield and buckling checks, and a unit-load deflection calculation. I then compared three sizing strategies to see how much material each one needs.

**Final design:** a 6-panel Parker truss (2.0 m panels, top chord rising from 2.0 m to 3.0 m) built from three round steel tube sizes, 20 x 2, 40 x 2 and 50 x 2 mm (OD x wall).

| Requirement | Limit | Result |
|---|---|---|
| Minimum factor of safety | at least 2.0 | **2.32** (U1-U2, buckling) |
| Midspan deflection | at most 25 mm | **4.20 mm** |
| Truss height | 2.0 to 3.0 m | 2.0 to 3.0 m |
| Bridge mass | minimize | **123.1 kg** (61.6 kg per truss) |

## 2. Design objectives and requirements

| Parameter | Specification | How it is met |
|---|---|---|
| Span | 12 m | 6 panels of 2.0 m |
| Truss height | 2.0 to 3.0 m | Top chord rises from 2.0 m (first top joint) to 3.0 m at midspan |
| Bridge width | 2.0 m | Two identical trusses, one per edge |
| Vertical load | 30 kN total | 15 kN per truss |
| Factor of safety | at least 2.0 | Checked on every member (Section 9) |
| Deflection | at most 25 mm | Unit-load method (Section 10) |
| Supports | pin and roller | Pin at L0, roller at L6 |
| Configuration | planar, pin-jointed, rigid, symmetric | 21 members, 12 joints: m + 3 = 2j |

## 3. Modeling assumptions

- The 30 kN is a distributed pedestrian load, delivered to the bottom-chord joints of the two trusses (**15 kN per truss**: 2.5 kN at each interior joint, 1.25 kN at each end).
- Members are two-force members joined by frictionless pins.
- **Self-weight** is included: half of each member's weight goes to each of its end joints.
- Material: A36 structural steel, E = 200 GPa, yield strength 250 MPa, density 7850 kg/m\(^3\).
- Members are round hollow tubes. The three sizes are **trial sizes chosen for this analysis**, not catalog sizes.
- Compression members are pinned at both ends (K = 1) and braced against sideways buckling at the joints by the deck cross-beams.
- The deck, railings and joint hardware are not modeled.

## 4. Choosing the layout

| Layout | Why consider it | Result |
|---|---|---|
| Pratt | Long diagonals in tension; simple baseline | 129.0 kg |
| Howe | Mirror of the Pratt; long diagonals in compression | 159.3 kg |
| Warren with verticals | Alternating diagonals | 142.3 kg |
| **Parker** | Pratt web with a top chord that is deepest at midspan, where bending moment peaks | **123.1 kg** |

Masses are for the whole bridge, with every member sized individually from the same tube list and the same safety factor, so the differences come from the layout alone. All four have 21 members. The Parker is lightest because the deeper midspan section lowers the chord forces where the moment is largest, and its diagonals are in tension, so they can be thin. The Howe is heaviest because its long diagonals are in compression and are sized by buckling.

## 5. Geometry and dimensioned drawing

![Dimensioned Parker truss with tube schedule]({{ "/assets/images/dimensions.png" | relative_url }})

Setup: 12 m span, 6 panels of 2.0 m. One side truss carries 15 kN (30 kN split between 2 trusses). Top-chord joints U1, U2, U3 are 2.0, 2.7, 3.0 m high. Steel: E = 200 GPa, yield 250 MPa, density 7850 kg/m\(^3\). Tension is positive, compression negative. The truss is symmetric, so only L0, L1, L2, L3, U1, U2, U3 are solved.


| Member | Qty | dx (m) | dy (m) | Length L (m) | cos | sin |
|---|---|---|---|---|---|---|
| L0-L1 | 2 | 2.00 | 0.00 | 2.0000 | 1.0000 | 0.0000 |
| L1-L2 | 2 | 2.00 | 0.00 | 2.0000 | 1.0000 | 0.0000 |
| L2-L3 | 2 | 2.00 | 0.00 | 2.0000 | 1.0000 | 0.0000 |
| L0-U1 | 2 | 2.00 | 2.00 | 2.8284 | 0.7071 | 0.7071 |
| U1-U2 | 2 | 2.00 | 0.70 | 2.1190 | 0.9439 | 0.3304 |
| U2-U3 | 2 | 2.00 | 0.30 | 2.0224 | 0.9889 | 0.1483 |
| L1-U1 | 2 | 0.00 | 2.00 | 2.0000 | 0.0000 | 1.0000 |
| L2-U2 | 2 | 0.00 | 2.70 | 2.7000 | 0.0000 | 1.0000 |
| L3-U3 | 1 | 0.00 | 3.00 | 3.0000 | 0.0000 | 1.0000 |
| U1-L2 | 2 | 2.00 | -2.00 | 2.8284 | 0.7071 | -0.7071 |
| U2-L3 | 2 | 2.00 | -2.70 | 3.3601 | 0.5952 | -0.8036 |

Example (member U1-U2, from U1 at (2, 2.0) to U2 at (4, 2.7)):

$$L = \sqrt{2.0^2 + 0.7^2} = 2.1190\ \text{m}$$

$$\cos\theta = \frac{2.0}{2.1190} = 0.9439 \qquad \sin\theta = \frac{0.7}{2.1190} = 0.3304$$

## 6. Sections and member weights

| Group | Pipe (OD x wall, mm) | A (mm²) | I (mm⁴) |
|---|---|---|---|
| bottom | 20 x 2 | 113.1 | 4,637 |
| endpost | 50 x 2 | 301.6 | 87,010 |
| top | 40 x 2 | 238.8 | 43,216 |
| vertical | 20 x 2 | 113.1 | 4,637 |
| diagonal | 20 x 2 | 113.1 | 4,637 |

Section formulas:

$$A = \frac{\pi\,(D^2 - d^2)}{4} \qquad I = \frac{\pi\,(D^4 - d^4)}{64} \qquad d = D - 2t$$

Weight of one member:

$$W = \rho\,A\,L\,g$$

| Member | Weight (kN) |
|---|---|
| L0-L1 | 0.0174 |
| L1-L2 | 0.0174 |
| L2-L3 | 0.0174 |
| L0-U1 | 0.0657 |
| U1-U2 | 0.0390 |
| U2-U3 | 0.0372 |
| L1-U1 | 0.0174 |
| L2-U2 | 0.0235 |
| L3-U3 | 0.0261 |
| U1-L2 | 0.0246 |
| U2-L3 | 0.0293 |

## 7. Joint loads and reactions

![Free-body diagram of one truss]({{ "/assets/images/bigfbd.png" | relative_url }})

The diagram shows the deck load only; the table below adds self-weight.

Deck load: 15 kN ÷ 6 panels = 2.5 kN at each interior bottom joint, 1.25 kN at the ends. Self-weight: half of each connected member's weight goes to each of its end joints.

| Joint | Deck (kN) | Self-weight (kN) | Total P (kN) | Self-weight made of |
|---|---|---|---|---|
| L0 | 1.25 | 0.0416 | 1.2916 | a/2 + e/2 |
| L1 | 2.50 | 0.0261 | 2.5261 | a/2 + b/2 + v1/2 |
| L2 | 2.50 | 0.0415 | 2.5415 | b/2 + c/2 + v2/2 + d1/2 |
| L3 | 2.50 | 0.0597 | 2.5597 | c + v3/2 + d2 |
| U1 | 0.00 | 0.0734 | 0.0734 | e/2 + t1/2 + v1/2 + d1/2 |
| U2 | 0.00 | 0.0645 | 0.0645 | t1/2 + t2/2 + v2/2 + d2/2 |
| U3 | 0.00 | 0.0502 | 0.0502 | t2 + v3/2 |

Joints L4, L5, L6, U4, U5 mirror L2, L1, L0, U2, U1.

$$\text{Total load} = 15.6040\ \text{kN}$$

$$\sum M_{L0} = 0:\quad B_y(12) = \sum P\,x = 93.624 \quad\Rightarrow\quad B_y = 7.8020\ \text{kN}$$

$$\sum F_y = 0:\quad A_y = 15.6040 - 7.8020 = 7.8020\ \text{kN} \qquad A_x = 0$$

## 8. Member forces (method of joints)

![Parker truss member forces]({{ "/assets/images/weights.png" | relative_url }})

![Individual FBDs]({{ "/assets/images/fbds.png" | relative_url }})

### Joint L0

$$\sum F_y = 0:\quad A_y - P + e\sin\theta = 0 \;\Rightarrow\; e = \frac{P - A_y}{\sin\theta} = \frac{1.2916 - 7.8020}{0.7071} = -9.207\ \text{kN}\ \text{(compression)}$$

$$\sum F_x = 0:\quad a + e\cos\theta = 0 \;\Rightarrow\; a = -(-9.207)(0.7071) = 6.510\ \text{kN}\ \text{(tension)}$$

### Joint L1

$$\sum F_x = 0:\quad -a + b = 0 \;\Rightarrow\; b = 6.510\ \text{kN}\ \text{(tension)}$$

$$\sum F_y = 0:\quad v_1 - P = 0 \;\Rightarrow\; v_1 = 2.526\ \text{kN}\ \text{(tension)}$$

### Joint U1 (two unknowns, t1 and d1)

$$\sum F_x:\quad t_1\cos\theta_{t1} + d_1\cos\theta_{d1} = e\cos\theta_e$$

$$\sum F_y:\quad t_1\sin\theta_{t1} + d_1\sin\theta_{d1} = e\sin\theta_e + v_1 + P$$

$$0.9439\,t_1 + 0.7071\,d_1 = -6.5104$$

$$0.3304\,t_1 - 0.7071\,d_1 = -3.9110$$

$$t_1 = -8.179\ \text{kN}\ \text{(compression)} \qquad d_1 = 1.710\ \text{kN}\ \text{(tension)}$$

### Joint L2

$$\sum F_x = 0:\quad -b + c - d_1\cos\theta = 0 \;\Rightarrow\; c = 6.510 + (1.710)(0.7071) = 7.720\ \text{kN}\ \text{(tension)}$$

$$\sum F_y = 0:\quad v_2 - d_1\sin\theta - P = 0 \;\Rightarrow\; v_2 = 2.5415 + (1.710)(-0.7071) = 1.332\ \text{kN}\ \text{(tension)}$$

### Joint U2 (two unknowns, t2 and d2)

$$\sum F_x:\quad t_2\cos\theta_{t2} + d_2\cos\theta_{d2} = t_1\cos\theta_{t1}$$

$$\sum F_y:\quad t_2\sin\theta_{t2} + d_2\sin\theta_{d2} = t_1\sin\theta_{t1} + v_2 + P$$

$$0.9889\,t_2 + 0.5952\,d_2 = -7.7195$$

$$0.1483\,t_2 - 0.8036\,d_2 = -1.3050$$

$$t_2 = -7.905\ \text{kN}\ \text{(compression)} \qquad d_2 = 0.165\ \text{kN}\ \text{(tension)}$$

### Joint L3 (midspan, symmetric)
\(\sum F_x = 0\) is satisfied by symmetry.

$$\sum F_y = 0:\quad v_3 - 2\,d_2\sin\theta - P = 0 \;\Rightarrow\; v_3 = 2.5597 + 2(0.165)(-0.8036) = 2.295\ \text{kN}\ \text{(tension)}$$

### Joint U3 (check)

$$\sum F_y = -2\,t_2\sin\theta - v_3 - P = -2(-7.905)(0.1483) - 2.295 - 0.0502 \approx 0 \quad\checkmark$$

Check by the method of sections (cut through U2-U3, U2-L3, L2-L3, moments about L3):

$$M_{L3} = A_y(6) - \left[P_{L0}(6) + P_{L1}(4) + P_{L2}(2) + P_{U1}(4) + P_{U2}(2)\right] = 23.453\ \text{kN·m}$$

$$d = \left|\cos\theta\,(y_{U2} - 0) - (x_{U2} - 6)\sin\theta\right| = 2.9668\ \text{m}$$

$$F_{U2\text{-}U3} = -\frac{M}{d} = -\frac{23.453}{2.9668} = -7.905\ \text{kN} \quad\checkmark \text{ matches the joint result}$$

### Member forces

| Member | Qty | Force (kN) | Type |
|---|---|---|---|
| L0-L1 | 2 | 6.510 | Tension |
| L1-L2 | 2 | 6.510 | Tension |
| L2-L3 | 2 | 7.720 | Tension |
| L0-U1 | 2 | 9.207 | Compression |
| U1-U2 | 2 | 8.179 | Compression |
| U2-U3 | 2 | 7.905 | Compression |
| L1-U1 | 2 | 2.526 | Tension |
| L2-U2 | 2 | 1.332 | Tension |
| L3-U3 | 1 | 2.295 | Tension |
| U1-L2 | 2 | 1.710 | Tension |
| U2-L3 | 2 | 0.165 | Tension |

## 9. Material, cross-section selection and stress analysis

### 9.1 Material

I used **A36 structural steel** (E = 200 GPa, yield strength 250 MPa, density 7850 kg/m\(^3\)). It is stiff, ductile (it yields and gives warning before it fails), weldable, and standard for bridges. Aluminum is lighter, but its modulus is only about one third of steel's (roughly 70 GPa), so it deflects about three times as much and the long compression members buckle at much lower loads.

### 9.2 Cross-section

I used **round hollow tubes**. For a compression member, the buckling load depends on the second moment of area \(I\), and a tube puts its material far from the centerline, so it has a much larger \(I\) for the same area than a solid rod. A round section also buckles equally in every direction. The iteration comparison in Section 12 shows the effect: a solid rod needs 903 kg of steel, while a single tube size needs 240 kg.

### 9.3 Why three sizes

The members fall into two groups by how they fail:

- **Tension members** (bottom chord, verticals, diagonals) only need enough area to avoid yielding. They carry at most 7.72 kN, so a **20 x 2 mm** tube has a factor of safety of at least 3.66.
- **Compression members** (top chord, end posts) are sized by buckling. The top chord uses **40 x 2 mm** tubes. The end posts are the longest compression members (2.83 m) and carry the largest force (9.21 kN), so they use **50 x 2 mm** tubes.

Using three sizes by member group, rather than a different size for every member, keeps the design simple to build and order while still removing most of the wasted material.

### 9.4 Stress and buckling checks


$$FS_y = \frac{\sigma_y\,A}{|F|} \qquad P_{cr} = \frac{\pi^2 E I}{L^2} \qquad FS_b = \frac{P_{cr}}{|F|} \quad (\text{pinned ends, } K = 1)$$

| Member | Force (kN) | Yield force (kN) | P_cr (kN) | FS (yield) | FS (buckling) | Governing FS |
|---|---|---|---|---|---|---|
| L0-L1 | 6.510 | 28.3 | - | 4.34 | - | 4.34 |
| L1-L2 | 6.510 | 28.3 | - | 4.34 | - | 4.34 |
| L2-L3 | 7.720 | 28.3 | - | 3.66 | - | 3.66 |
| L0-U1 | -9.207 | 75.4 | 21.47 | 8.19 | 2.33 | 2.33 |
| U1-U2 | -8.179 | 59.7 | 19.00 | 7.30 | 2.32 | 2.32 |
| U2-U3 | -7.905 | 59.7 | 20.86 | 7.55 | 2.64 | 2.64 |
| L1-U1 | 2.526 | 28.3 | - | 11.19 | - | 11.19 |
| L2-U2 | 1.332 | 28.3 | - | 21.22 | - | 21.22 |
| L3-U3 | 2.295 | 28.3 | - | 12.32 | - | 12.32 |
| U1-L2 | 1.710 | 28.3 | - | 16.54 | - | 16.54 |
| U2-L3 | 0.165 | 28.3 | - | 171.65 | - | 171.65 |

**Minimum factor of safety = 2.32** (required 2.0): the governing member is U1-U2 in buckling. D/t is at most 25, well under the local-buckling limit \(0.11\,E/\sigma_y = 88\).

Worked example, U1-U2 (40 x 2 mm pipe):

$$A = \frac{\pi\,(40^2 - 36^2)}{4} = 238.8\ \text{mm}^2 \qquad I = \frac{\pi\,(40^4 - 36^4)}{64} = 43{,}216\ \text{mm}^4$$

$$\text{Yield force} = 250 \times 238.8 = 59.7\ \text{kN}$$

$$P_{cr} = \frac{\pi^2\,(200{,}000)(43{,}216)}{(2119)^2} = 19.00\ \text{kN}$$

$$FS_b = \frac{19.00}{8.179} = 2.32 \quad\checkmark\ > 2.0$$


## 10. Vertical deflection (unit-load method)

Remove the real loads and apply 1 kN down at L3. Reactions are 0.5 kN each. Solve the joints exactly as in Section 8, with P = 1 at L3 and 0 elsewhere, to get f (kN per kN):

$$\delta = \sum \frac{F\,f\,L}{A\,E} \qquad (\text{qty} \times \text{the term for each unique member})$$

| Member | Qty | F (kN) | f | L (mm) | A (mm²) | Contribution (mm) |
|---|---|---|---|---|---|---|
| L0-L1 | 2 | 6.510 | 0.5000 | 2,000 | 113.1 | 0.5756 |
| L1-L2 | 2 | 6.510 | 0.5000 | 2,000 | 113.1 | 0.5756 |
| L2-L3 | 2 | 7.720 | 0.7407 | 2,000 | 113.1 | 1.0112 |
| L0-U1 | 2 | -9.207 | -0.7071 | 2,828 | 301.6 | 0.6106 |
| U1-U2 | 2 | -8.179 | -0.7848 | 2,119 | 238.8 | 0.5696 |
| U2-U3 | 2 | -7.905 | -1.0112 | 2,022 | 238.8 | 0.6771 |
| L1-U1 | 2 | 2.526 | 0.0000 | 2,000 | 113.1 | 0.0000 |
| L2-U2 | 2 | 1.332 | -0.2407 | 2,700 | 113.1 | -0.0766 |
| L3-U3 | 1 | 2.295 | 0.3000 | 3,000 | 113.1 | 0.0913 |
| U1-L2 | 2 | 1.710 | 0.3405 | 2,828 | 113.1 | 0.1456 |
| U2-L3 | 2 | 0.165 | 0.4356 | 3,360 | 113.1 | 0.0213 |
| **Total** | | | | | | **4.20** |

Midspan deflection = **4.20 mm**, below the 25 mm limit. (Units: \(F\) in kN, \(L\) in mm, \(A\) in mm\(^2\), \(E = 200\) kN/mm\(^2\), so each term comes out in mm.)

## 11. Mass

| Group | Qty | Tube (mm) | Total length (m) | Mass (kg) |
|---|---|---|---|---|
| bottom | 6 | 20 x 2 | 12.00 | 10.65 |
| top | 4 | 40 x 2 | 8.28 | 15.52 |
| endpost | 2 | 50 x 2 | 5.66 | 13.39 |
| vertical | 5 | 20 x 2 | 12.40 | 11.01 |
| diagonal | 4 | 20 x 2 | 12.38 | 10.99 |
| **One truss** | 21 | | | **61.57** |
| **Bridge (2 trusses)** | 42 | | | **123.1** |

Self-weight per truss:

$$W = \frac{61.57 \times 9.81}{1000} = 0.604\ \text{kN}$$

This is already included in the joint loads of Section 7.

## 12. Design iterations

![Bridge mass by design iteration]({{ "/assets/images/iteration-mass.png" | relative_url }})

The same Parker geometry and loading were analyzed with three sizing strategies. Each one was checked for yielding and buckling with self-weight included.

| Iteration | Members | Bridge mass (kg) | Min FS | Governing member | Midspan deflection (mm) |
|---|---|---|---|---|---|
| 1. Solid steel rod, one diameter for all members | 38 mm diameter | 903 | 2.16 | L0-U1 | 0.84 |
| 2. Hollow tube, one size for all members | 50 x 2 mm | 240 | 2.24 | L0-U1 | 2.59 |
| 3. Hollow tube, three sizes by group (final) | 20 x 2, 40 x 2, 50 x 2 mm | 123 | 2.32 | U1-U2 | 4.20 |

Iteration 1 needs a 38 mm solid rod everywhere because the longest compression members (the 2.83 m end posts) must resist buckling, and a solid rod gives little stiffness for its weight. Iteration 2 puts the same steel farther from the centerline, which raises I while cutting mass by about 73%. Iteration 3 notices that only the compression members (top chord and end posts) need the larger tubes: the bottom chord, verticals and diagonals are in tension and carry under 8 kN, so a 20 x 2 mm tube is enough for them. That cuts the mass another 49% from iteration 2, or 86% from iteration 1.

Limits of these results: the sizes are trial sizes rather than catalog sizes, so a real design would have to confirm availability and the steel grade. The 20 x 2 mm tubes are also very slender for their length (L/r above 500 for the longest diagonals), which is fine for the analysis but would call for stiffer members in practice. Joints, lateral bracing and the deck are not included.

## 13. Conclusion

### Engineering recommendations

1. **Build the Parker truss as designed:** 6 panels of 2.0 m, top chord 2.0 to 3.0 m high, with tubes of 20 x 2 mm (bottom chord, verticals, diagonals), 40 x 2 mm (top chord) and 50 x 2 mm (end posts). It meets every requirement with a minimum factor of safety of 2.32, a deflection of 4.20 mm and a mass of 123.1 kg.
2. **Confirm real tubing before building.** The three sizes are trial sizes, so check that steel tubes close to these dimensions are available in A36 or an equivalent grade, and recheck the factor of safety with the real sizes.
3. **Stiffen the longest light members.** The 20 x 2 mm tubes are very slender over their longest lengths, so I would use a slightly larger tube there, or add bracing, to prevent bending and vibration under foot traffic.
4. **Design the joints and bracing.** The analysis assumes ideal pins. The real welded or bolted joints, the deck cross-beams that brace the compression members, and the railings still need to be designed and checked.
5. **Keep the governing member in mind.** The top chord member U1-U2 controls the design (buckling, factor of safety 2.32), so check it first if the loads or sizes change.

**What I learned.** The layout and the sizing strategy both matter. Moving the long diagonals from compression to tension (Howe to Pratt/Parker) saved about 20% of the mass, and giving each member group its own tube size saved another 49% over a single tube size. Buckling, not yielding, governs every compression member, so compression members are the ones worth making stiffer.

**Limitations.** The tube sizes are trial sizes, not catalog sizes, so a real build would need to confirm available tubing and steel grade. The 20 x 2 mm tubes are very slender over their longest lengths (L/r above 500), so they would need stiffer sections in practice. Joints, bracing and the deck are not modeled, and the analysis assumes ideal pinned joints.


Material properties come from standard A36 values.
