# GitHub Markdown & MathJax Rendering Calibration Test Sheet (Task 5B)

This temporary calibration sheet empirically tests every Markdown + MathJax construct planned for `Revised/` using the approved notation from `Workspace/NOTATION_SPEC.md`. Every test case has a unique ID (`T01`–`T25`) for exact `PASS` / `FAIL` / `QUIRK` inspection on live GitHub preview.

---

## Section A — Inline Math, Subscripts & Underscore Sensitivity

- **T01 (Multiple single-underscore & braced subscripts in one sentence, NO spaces around `_`):**
  The lever arms $\mathbf{r}_{AP}$ and $\mathbf{r}_{BP}$ connect the centers of mass of bodies $A$ and $B$ (masses $M_A, M_B$, inertias $I_A, I_B$) to contact point $P$, changing velocities $\mathbf{v}_{A,1} \to \mathbf{v}_{A,2}$ and $\mathbf{v}_{B,1} \to \mathbf{v}_{B,2}$.

- **T02 (Multiple underscores inside ONE inline `$...$` expression, NO spaces around `_`):**
  Pre-collision relative velocity is $\mathbf{v}_{\text{rel},1} = \mathbf{v}_{AP,1} - \mathbf{v}_{BP,1}$, and total angular momentum is $L_{A,\text{tot}} = \sum_{i} \mathbf{r}_{Ai}^{\perp} \cdot m_i \mathbf{v}_i$.

- **T03 (Inline math with underscores mixed with Markdown `*italics*` and `**bold**` on the same line):**
  The *incoming velocity* $\mathbf{v}_{A,1}$ and **center-of-mass acceleration** $\mathbf{a}_{\text{cm}}$ combine with the *perpendicular lever arm* $\mathbf{r}_{AP}^{\perp} \cdot \mathbf{n}$ and **total force** $\mathbf{F}_{\text{tot}}$.

- **T04 (Dots on bold vectors, unit hat, double-bar norms, `\Delta t`, `\approx`, fractions inline):**
  Derivatives $\dot{\mathbf{r}}, \ddot{\mathbf{r}}, \dot{\mathbf{p}}, \dot{\omega}$, unit normal $\hat{\mathbf{n}}$, squared norm $\|\mathbf{r}_{Ai}^{\perp}\|^2 = \|\mathbf{r}_{Ai}\|^2$, and Euler step $\mathbf{v}_{n+1} \approx \mathbf{v}_n + \Delta t \, \frac{\mathbf{F}_n}{M}$.

- **T05 (Equations Reference `**Symbols:**` bullet list format with underscores, primes, norms):**
  * $\mathbf{r}_{AP}^{\perp}$: Perpendicular lever-arm vector from body $A$'s center of mass ($\text{cm}$) to contact point $P$, with $\|\mathbf{r}_{AP}^{\perp}\| = \|\mathbf{r}_{AP}\|$.
  * $\mathbf{v}_{\text{rel},1} \cdot \mathbf{n}$: Pre-collision relative normal velocity factor computed from $\mathbf{v}_{AP,1} - \mathbf{v}_{BP,1}$.
  * $\frac{d^2\mathbf{r}}{dt^2} = \ddot{\mathbf{r}} = \frac{d\dot{\mathbf{r}}}{dt}$: Second time derivative of position $\mathbf{r}$.

- **T06 (GitHub backtick-dollar `` $`...`$ `` inline delimiter fallback test):**
  Relative velocity $`\mathbf{v}_{\text{rel},1} = \mathbf{v}_{AP,1} - \mathbf{v}_{BP,1}`$ and norm $`\|\mathbf{r}_{Ai}^{\perp}\|^2 = \|\mathbf{r}_{Ai}\|^2`$ next to *italics* and **bold**.

---

## Section B — Blockquote Display Equations (`> $$...$$`, Rule 3 Layout)

### T07 — Single-line blockquote equations (NO spaces around `_`)

> $$\frac{d^2\mathbf{r}}{dt^2} = \ddot{\mathbf{r}} = \frac{d\dot{\mathbf{r}}}{dt} = \frac{d\mathbf{v}}{dt} = \dot{\mathbf{v}} = \mathbf{a}$$

> $$\mathbf{F} = \dot{\mathbf{p}} = \frac{d\mathbf{p}}{dt} = \frac{d(m\mathbf{v})}{dt} = m\dot{\mathbf{v}} = m\mathbf{a}$$

### T08 — Long complex fraction in blockquote (Part 3 Eq. 9, NO spaces around `_`)

> $$j = \frac{-(1 + e)(\mathbf{v}_{\text{rel},1} \cdot \mathbf{n})}{(\mathbf{n} \cdot \mathbf{n})\left(\frac{1}{M_A} + \frac{1}{M_B}\right) + \frac{(\mathbf{r}_{AP}^{\perp} \cdot \mathbf{n})^2}{I_A} + \frac{(\mathbf{r}_{BP}^{\perp} \cdot \mathbf{n})^2}{I_B}}$$

### T09 — Multi-line `aligned` inside `> $$...$$` with SINGLE `\\`

> $$
> \begin{aligned}
> L_{A,\text{tot}} &= \sum_{i} \mathbf{r}_{Ai}^{\perp} \cdot (m_i \omega \mathbf{r}_{Ai}^{\perp}) = \omega \sum_{i} m_i (\mathbf{r}_{Ai}^{\perp} \cdot \mathbf{r}_{Ai}^{\perp}) \\
> &= \omega \sum_{i} m_i \|\mathbf{r}_{Ai}^{\perp}\|^2 = \omega I_A
> \end{aligned}
> $$

### T10 — Multi-line `aligned` inside `> $$...$$` with DOUBLE `\\\\`

> $$
> \begin{aligned}
> L_{A,\text{tot}} &= \sum_{i} \mathbf{r}_{Ai}^{\perp} \cdot (m_i \omega \mathbf{r}_{Ai}^{\perp}) = \omega \sum_{i} m_i (\mathbf{r}_{Ai}^{\perp} \cdot \mathbf{r}_{Ai}^{\perp}) \\\\
> &= \omega \sum_{i} m_i \|\mathbf{r}_{Ai}^{\perp}\|^2 = \omega I_A
> \end{aligned}
> $$

### T11 — Consecutive single-line `> $$...$$` lines (Part 1 Eq. 4 / Coupled Euler style)

> $$\mathbf{v}_{n+1} \approx \mathbf{v}_n + \Delta t \, \dot{\mathbf{v}}_n = \mathbf{v}_n + \Delta t \, \frac{\mathbf{F}_n}{M}$$
> $$\mathbf{r}_{n+1} \approx \mathbf{r}_n + \Delta t \, \dot{\mathbf{r}}_n = \mathbf{r}_n + \Delta t \, \mathbf{v}_n$$

### T12 — 2D column vectors (`pmatrix`) and `cases` in `> $$...$$` (`\\` vs `\\\\`)

Test T12a (single `\\`):

> $$\mathbf{r}^{\perp} = \begin{pmatrix} x \\ y \end{pmatrix}^{\perp} = \begin{pmatrix} -y \\ x \end{pmatrix}, \qquad \mathbf{v}_{\text{rel}} \cdot \mathbf{n} \begin{cases} < 0 & \text{colliding} \\ = 0 & \text{resting contact} \\ > 0 & \text{separating} \end{cases}$$

Test T12b (double `\\\\`):

> $$\mathbf{r}^{\perp} = \begin{pmatrix} x \\\\ y \end{pmatrix}^{\perp} = \begin{pmatrix} -y \\\\ x \end{pmatrix}, \qquad \mathbf{v}_{\text{rel}} \cdot \mathbf{n} \begin{cases} < 0 & \text{colliding} \\\\ = 0 & \text{resting contact} \\\\ > 0 & \text{separating} \end{cases}$$

---

## Section C — GitHub Alert Callouts (`[!NOTE]` & `[!IMPORTANT]`) with Math

### T13 — `[!NOTE]` with inline math & multiple underscores

> [!NOTE]
> **Supplemental Detail — Non-Unit Normal Scaling:** In Part 3 Eqs. 6 and 9, scaling $\mathbf{n} \to k\mathbf{n}$ ($k > 0$) scales the numerator by $k$ and the denominator by $k^2$, so $j \to j/k$ while the physical impulse vector $\mathbf{J} = j\mathbf{n}$ and angular impulse $\mathbf{r}_{AP}^{\perp} \cdot (j\mathbf{n})$ remain unchanged.

### T14 — `[!NOTE]` with display math (`$$` single-line and multi-line `aligned`)

> [!NOTE]
> **Supplemental Detail — Intermediate Algebra for Eq. 9 (Single-line + `aligned` with `\\`):**
> First expand the post-collision contact velocities of $A$ and $B$:
> $$\mathbf{v}_{AP,2} = \mathbf{v}_{AP,1} + \frac{j}{M_A}\mathbf{n} + j\frac{\mathbf{r}_{AP}^{\perp} \cdot \mathbf{n}}{I_A}\mathbf{r}_{AP}^{\perp}$$
> Subtracting $\mathbf{v}_{BP,2}$ and dotting with $\mathbf{n}$ yields:
> $$
> \begin{aligned}
> (\mathbf{v}_{AP,2} - \mathbf{v}_{BP,2}) \cdot \mathbf{n} &= \mathbf{v}_{\text{rel},1} \cdot \mathbf{n} + j(\mathbf{n}\cdot\mathbf{n})\left(\frac{1}{M_A} + \frac{1}{M_B}\right) \\
> &\quad + j\frac{(\mathbf{r}_{AP}^{\perp} \cdot \mathbf{n})^2}{I_A} + j\frac{(\mathbf{r}_{BP}^{\perp} \cdot \mathbf{n})^2}{I_B}
> \end{aligned}
> $$

### T15 — `[!IMPORTANT]` Erratum callout with inline math

> [!IMPORTANT]
> **Erratum (Original 1996 Publication) — Figure 1 Axis Labels:** The grey translated reference axes centered on the body in the 1996 print swapped $x_w$ (vertical) and $y_w$ (horizontal). Our SVG restores $x_w$ horizontal and $y_w$ vertical so $\theta$ measures counterclockwise from $x_w$ to $x_b$.

---

## Section D — Markdown Tables with Equations & `<br>`

### T16 & T17 — Single-line `$$...$$` in table cells (NO `_` spaces, and with trailing italic note)

| Test ID | Linear Aspect | Angular Aspect |
| :--- | :--- | :--- |
| **T16a (Simple)** | $$\mathbf{F}_{\text{tot}} = M\mathbf{a}_{\text{cm}}$$ | $$\tau_{\text{cm},\text{tot}} = I_{\text{cm}}\alpha$$ |
| **T16b (Fractions + Subscripts)** | $$\mathbf{v}_{A,2} = \mathbf{v}_{A,1} + \frac{j}{M_A}\mathbf{n}$$ | $$\omega_{A,2} = \omega_{A,1} + \frac{\mathbf{r}_{AP}^{\perp} \cdot (j\mathbf{n})}{I_A}$$ |
| **T17 (`$$` + trailing text)** | $$\mathbf{F}_{\text{tot}} = M\mathbf{a}_{\text{cm}}$$ *(Total force = mass × CM accel.)* | $$\tau_{\text{cm},\text{tot}} = I_{\text{cm}}\alpha$$ *(Total torque = inertia × ang. accel.)* |

### T18–T23 — Inline math, `<br>`, multi-line `aligned`, `pmatrix`, and complex fractions in tables

| Test ID | Description | Cell A | Cell B |
| :--- | :--- | :--- | :--- |
| **T18** | Inline `$...$` with underscores & norms | $I_A = \sum_{i} m_i \|\mathbf{r}_{Ai}^{\perp}\|^2$ | $\mathbf{v}_{B,2} = \mathbf{v}_{B,1} - \frac{j}{M_B}\mathbf{n}$ |
| **T19** | Two inline `$...$` separated by `<br>` | $\mathbf{v}_{n+1} \approx \mathbf{v}_n + \Delta t\,\mathbf{a}_n$<br>$\mathbf{r}_{n+1} \approx \mathbf{r}_n + \Delta t\,\mathbf{v}_n$ | $\omega_{n+1} \approx \omega_n + \Delta t\,\alpha_n$<br>$\theta_{n+1} \approx \theta_n + \Delta t\,\omega_n$ |
| **T20** | Two display `$$...$$` separated by `<br>` | $$\mathbf{v}_{n+1} \approx \mathbf{v}_n + \Delta t\,\mathbf{a}_n$$<br>$$\mathbf{r}_{n+1} \approx \mathbf{r}_n + \Delta t\,\mathbf{v}_n$$ | $$\omega_{n+1} \approx \omega_n + \Delta t\,\alpha_n$$<br>$$\theta_{n+1} \approx \theta_n + \Delta t\,\omega_n$$ |
| **T21** | Text + `<br>` + inline vs. display math | **Euler velocity step:**<br>$\mathbf{v}_{n+1} \approx \mathbf{v}_n + \Delta t\,\mathbf{a}_n$ | **Euler velocity step:**<br>$$\mathbf{v}_{n+1} \approx \mathbf{v}_n + \Delta t\,\mathbf{a}_n$$ |
| **T22a** | `aligned` in table cell (single `\\`) | $$\begin{aligned}\mathbf{v}_{A,2} &= \mathbf{v}_{A,1} + \frac{j}{M_A}\mathbf{n} \\ \mathbf{v}_{B,2} &= \mathbf{v}_{B,1} - \frac{j}{M_B}\mathbf{n}\end{aligned}$$ | $$\begin{aligned}\omega_{A,2} &= \omega_{A,1} + \frac{\mathbf{r}_{AP}^{\perp}\cdot(j\mathbf{n})}{I_A} \\ \omega_{B,2} &= \omega_{B,1} - \frac{\mathbf{r}_{BP}^{\perp}\cdot(j\mathbf{n})}{I_B}\end{aligned}$$ |
| **T22b** | `aligned` in table cell (double `\\\\`) | $$\begin{aligned}\mathbf{v}_{A,2} &= \mathbf{v}_{A,1} + \frac{j}{M_A}\mathbf{n} \\\\ \mathbf{v}_{B,2} &= \mathbf{v}_{B,1} - \frac{j}{M_B}\mathbf{n}\end{aligned}$$ | $$\begin{aligned}\omega_{A,2} &= \omega_{A,1} + \frac{\mathbf{r}_{AP}^{\perp}\cdot(j\mathbf{n})}{I_A} \\\\ \omega_{B,2} &= \omega_{B,1} - \frac{\mathbf{r}_{BP}^{\perp}\cdot(j\mathbf{n})}{I_B}\end{aligned}$$ |
| **T23** | `pmatrix` (`\\` vs `\\\\`) & long fraction | $\mathbf{r}^{\perp} = \begin{pmatrix}-y \\ x\end{pmatrix}$ vs $\begin{pmatrix}-y \\\\ x\end{pmatrix}$ | $$j = \frac{-(1 + e)(\mathbf{v}_{\text{rel},1} \cdot \mathbf{n})}{(\mathbf{n} \cdot \mathbf{n})\left(\frac{1}{M_A} + \frac{1}{M_B}\right) + \frac{(\mathbf{r}_{AP}^{\perp} \cdot \mathbf{n})^2}{I_A} + \frac{(\mathbf{r}_{BP}^{\perp} \cdot \mathbf{n})^2}{I_B}}$$ |

---

## Section E — Standalone Fenced `math` Code Block Fallback

### T24 — Fenced `math` block (`aligned` + `pmatrix` with standard single `\\`)

```math
\begin{aligned}
\mathbf{r}^{\perp} &= \begin{pmatrix} x \\ y \end{pmatrix}^{\perp} = \begin{pmatrix} -y \\ x \end{pmatrix} \\
L_{A,\text{tot}} &= \sum_{i} \mathbf{r}_{Ai}^{\perp} \cdot (m_i \omega \mathbf{r}_{Ai}^{\perp}) = \omega \sum_{i} m_i \|\mathbf{r}_{Ai}^{\perp}\|^2 = \omega I_A
\end{aligned}
```

### T25 — Fenced `math` block inside a `> [!NOTE]` callout

> [!NOTE]
> **Supplemental Detail — Fenced `math` Inside Callout:**
> ```math
> \begin{aligned}
> \mathbf{v}_{AP,2} &= \mathbf{v}_{AP,1} + \frac{j}{M_A}\mathbf{n} + j\frac{\mathbf{r}_{AP}^{\perp} \cdot \mathbf{n}}{I_A}\mathbf{r}_{AP}^{\perp} \\
> \mathbf{v}_{BP,2} &= \mathbf{v}_{BP,1} - \frac{j}{M_B}\mathbf{n} - j\frac{\mathbf{r}_{BP}^{\perp} \cdot \mathbf{n}}{I_B}\mathbf{r}_{BP}^{\perp}
> \end{aligned}
> ```
