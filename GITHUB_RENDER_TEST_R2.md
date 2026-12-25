# GitHub Markdown & MathJax Rendering Calibration — Round 2 (Task 5B)

Round 1 proved that standard `$...$` and table `$$...$$` fail whenever `\mathbf{...}_{...}` introduces punctuation-adjacent underscores (`}_` / `_{`), and that `\|` unescapes to `|` in `> $$...$$`. Round 2 tests our candidate bulletproof patterns (`R01`–`R08`): backtick-dollar `` $`...`$ ``, `\lVert`/`\rVert`/`\lvert`/`\rvert`, `\displaystyle`, `<br>` in tables, and blockquote-wrapped ```` ```math ```` blocks.

---

## R01 — Backtick-Dollar `` $`...`$ `` in Prose, Emphasis, and `**Symbols:**` Bullet Lists

- **R01a (Prose with multiple `\mathbf{...}_{...}`):**
  The lever arms $`\mathbf{r}_{AP}`$ and $`\mathbf{r}_{BP}`$ connect the centers of mass of bodies $`A`$ and $`B`$ (masses $`M_A, M_B`$, inertias $`I_A, I_B`$) to contact point $`P`$, changing velocities $`\mathbf{v}_{A,1} \to \mathbf{v}_{A,2}`$ and $`\mathbf{v}_{B,1} \to \mathbf{v}_{B,2}`$.

- **R01b (Multiple underscores in one expression + adjacent `*italics*` and `**bold**`):**
  The *incoming velocity* $`\mathbf{v}_{\text{rel},1} = \mathbf{v}_{AP,1} - \mathbf{v}_{BP,1}`$ and **total angular momentum** $`L_{A,\text{tot}} = \sum_{i} \mathbf{r}_{Ai}^{\perp} \cdot m_i \mathbf{v}_i`$ pair with *center-of-mass acceleration* $`\mathbf{a}_{\text{cm}}`$ and **total force** $`\mathbf{F}_{\text{tot}}`$.

- **R01c (`**Symbols:**` bullet list format with norms, dots, hat, `\Delta t`, fractions):**
  * $`\mathbf{r}_{AP}^{\perp}`$: Perpendicular lever-arm vector from body $`A`$'s center of mass ($`\text{cm}`$) to contact point $`P`$, with $`\lVert \mathbf{r}_{AP}^{\perp} \rVert = \lVert \mathbf{r}_{AP} \rVert`$.
  * $`\mathbf{v}_{\text{rel},1} \cdot \mathbf{n}`$: Pre-collision relative normal velocity factor computed from $`\mathbf{v}_{AP,1} - \mathbf{v}_{BP,1}`$.
  * $`\dot{\mathbf{r}}, \ddot{\mathbf{r}}, \dot{\mathbf{p}}, \hat{\mathbf{n}}`$: Time derivatives and unit normal, with Euler step $`\mathbf{v}_{n+1} \approx \mathbf{v}_n + \Delta t \, \frac{\mathbf{F}_n}{M}`$.

---

## R02 — Backtick-Dollar `` $`...`$ `` Inside `[!NOTE]` and `[!IMPORTANT]` Callouts

> [!NOTE]
> **Supplemental Detail — R02a Inline + Fenced `math` in `[!NOTE]`:**
> Starting from $`\mathbf{v}_{AP,2} = \mathbf{v}_{A,2} + \omega_{A,2}\mathbf{r}_{AP}^{\perp}`$ and $`\mathbf{v}_{BP,2} = \mathbf{v}_{B,2} + \omega_{B,2}\mathbf{r}_{BP}^{\perp}`$, with $`\lVert \mathbf{r}_{Ai}^{\perp} \rVert^2 = \lVert \mathbf{r}_{Ai} \rVert^2`$:
> ```math
> \begin{aligned}
> (\mathbf{v}_{AP,2} - \mathbf{v}_{BP,2}) \cdot \mathbf{n} &= \mathbf{v}_{\text{rel},1} \cdot \mathbf{n} + j(\mathbf{n}\cdot\mathbf{n})\left(\frac{1}{M_A} + \frac{1}{M_B}\right) \\
> &\quad + j\frac{(\mathbf{r}_{AP}^{\perp} \cdot \mathbf{n})^2}{I_A} + j\frac{(\mathbf{r}_{BP}^{\perp} \cdot \mathbf{n})^2}{I_B}
> \end{aligned}
> ```

> [!IMPORTANT]
> **Erratum — R02b Inline in `[!IMPORTANT]`:**
> Swapped $`x_w`$ and $`y_w`$ fixed so orientation $`\theta`$ runs counterclockwise from $`x_w`$ to $`x_b`$, matching $`\mathbf{v}_B = \omega \mathbf{r}_{OB}^{\perp}`$.

---

## R03 — Markdown Tables Using Backtick-Dollar `` $`...`$ ``, `\displaystyle`, `<br>`, `aligned`, `pmatrix`, and Norms

| Test ID | Description | Cell A | Cell B |
| :--- | :--- | :--- | :--- |
| **R03a** | Standard `` $`...`$ `` with `\mathbf{...}_{...}` | $`\mathbf{F}_{\text{tot}} = M\mathbf{a}_{\text{cm}}`$ | $`\tau_{\text{cm},\text{tot}} = I_{\text{cm}}\alpha`$ |
| **R03b** | `` $`\displaystyle ...`$ `` full-size fractions | $`\displaystyle \mathbf{v}_{A,2} = \mathbf{v}_{A,1} + \frac{j}{M_A}\mathbf{n}`$ | $`\displaystyle \omega_{A,2} = \omega_{A,1} + \frac{\mathbf{r}_{AP}^{\perp} \cdot (j\mathbf{n})}{I_A}`$ |
| **R03c** | `` $`\displaystyle ...`$ `` + trailing italic text | $`\displaystyle \mathbf{F}_{\text{tot}} = M\mathbf{a}_{\text{cm}}`$ *(Total force)* | $`\displaystyle \tau_{\text{cm},\text{tot}} = I_{\text{cm}}\alpha`$ *(Total torque)* |
| **R03d** | Two `` $`...`$ `` separated by `<br>` | $`\mathbf{v}_{n+1} \approx \mathbf{v}_n + \Delta t\,\mathbf{a}_n`$<br>$`\mathbf{r}_{n+1} \approx \mathbf{r}_n + \Delta t\,\mathbf{v}_n`$ | $`\omega_{n+1} \approx \omega_n + \Delta t\,\alpha_n`$<br>$`\theta_{n+1} \approx \theta_n + \Delta t\,\omega_n`$ |
| **R03e** | Text + `<br>` + `` $`\displaystyle ...`$ `` | **Euler velocity step:**<br>$`\displaystyle \mathbf{v}_{n+1} \approx \mathbf{v}_n + \Delta t\,\frac{\mathbf{F}_n}{M}`$ | **Euler position step:**<br>$`\displaystyle \mathbf{r}_{n+1} \approx \mathbf{r}_n + \Delta t\,\mathbf{v}_n`$ |
| **R03f** | `aligned` inside `` $`...`$ `` (single `\\`) | $`\begin{aligned}\mathbf{v}_{A,2} &= \mathbf{v}_{A,1} + \frac{j}{M_A}\mathbf{n} \\ \mathbf{v}_{B,2} &= \mathbf{v}_{B,1} - \frac{j}{M_B}\mathbf{n}\end{aligned}`$ | $`\begin{aligned}\omega_{A,2} &= \omega_{A,1} + \frac{\mathbf{r}_{AP}^{\perp}\cdot(j\mathbf{n})}{I_A} \\ \omega_{B,2} &= \omega_{B,1} - \frac{\mathbf{r}_{BP}^{\perp}\cdot(j\mathbf{n})}{I_B}\end{aligned}`$ |
| **R03g** | `pmatrix` (`\\`) & Eq. 9 (`\displaystyle`) in table | $`\mathbf{r}^{\perp} = \begin{pmatrix} -y \\ x \end{pmatrix}`$ | $`\displaystyle j = \frac{-(1 + e)(\mathbf{v}_{\text{rel},1} \cdot \mathbf{n})}{(\mathbf{n} \cdot \mathbf{n})\left(\frac{1}{M_A} + \frac{1}{M_B}\right) + \frac{(\mathbf{r}_{AP}^{\perp} \cdot \mathbf{n})^2}{I_A} + \frac{(\mathbf{r}_{BP}^{\perp} \cdot \mathbf{n})^2}{I_B}}`$ |
| **R03h** | Norms in table: `\lVert`/`\rVert` vs `\lvert`/`\rvert` (NO `|` char!) | $`\displaystyle I_A = \sum_{i} m_i \lVert \mathbf{r}_{Ai}^{\perp} \rVert^2 = \sum_{i} m_i \lVert \mathbf{r}_{Ai} \rVert^2`$ | $`\lVert \mathbf{J} \rVert = \lvert j \rvert \lVert \mathbf{n} \rVert`$ |

---

## R04 — Blockquote `> $$...$$` Norm Bars (`\lVert \rVert` vs `\\|` vs `\|`)

### R04a — `> $$...$$` with `\lVert ... \rVert` (single line)

> $$L_{A,\text{tot}} = \sum_{i} \mathbf{r}_{Ai}^{\perp} \cdot (m_i \omega \mathbf{r}_{Ai}^{\perp}) = \omega \sum_{i} m_i (\mathbf{r}_{Ai}^{\perp} \cdot \mathbf{r}_{Ai}^{\perp}) = \omega \sum_{i} m_i \lVert \mathbf{r}_{Ai}^{\perp} \rVert^2 = \omega I_A$$

### R04b — Multi-line `> $$` `aligned` with `\lVert ... \rVert` and single `\\`

> $$
> \begin{aligned}
> L_{A,\text{tot}} &= \sum_{i} \mathbf{r}_{Ai}^{\perp} \cdot (m_i \omega \mathbf{r}_{Ai}^{\perp}) = \omega \sum_{i} m_i (\mathbf{r}_{Ai}^{\perp} \cdot \mathbf{r}_{Ai}^{\perp}) \\
> &= \omega \sum_{i} m_i \lVert \mathbf{r}_{Ai}^{\perp} \rVert^2 = \omega I_A
> \end{aligned}
> $$

---

## R05 — Fenced `math` Block Inside a Plain Blockquote (`> ```math `)

> ```math
> \begin{aligned}
> L_{A,\text{tot}} &= \sum_{i} \mathbf{r}_{Ai}^{\perp} \cdot (m_i \omega \mathbf{r}_{Ai}^{\perp}) = \omega \sum_{i} m_i (\mathbf{r}_{Ai}^{\perp} \cdot \mathbf{r}_{Ai}^{\perp}) \\
> &= \omega \sum_{i} m_i \lVert \mathbf{r}_{Ai}^{\perp} \rVert^2 = \omega I_A
> \end{aligned}
> ```

---

## R06 — Multi-line `> $$` with `pmatrix` and `cases` (using single `\\` inside multi-line `> $$` block)

> $$
> \mathbf{r}^{\perp} = \begin{pmatrix} x \\ y \end{pmatrix}^{\perp} = \begin{pmatrix} -y \\ x \end{pmatrix}, \qquad
> \mathbf{v}_{\text{rel}} \cdot \mathbf{n} \begin{cases}
> < 0 & \text{colliding} \\
> = 0 & \text{resting contact} \\
> > 0 & \text{separating}
> \end{cases}
> $$

---

## R07 — Norm Bar Check in `` $`...`$ `` (`\|` vs `\lVert \rVert`)

Compare inline double-bar norms: $`\|\mathbf{r}_{Ai}^{\perp}\|^2`$ vs $`\lVert \mathbf{r}_{Ai}^{\perp} \rVert^2`$, and absolute value $`|j|`$ vs $`\lvert j \rvert`$.

---

## R08 — Pipe Character `|` Safety Check Inside Table Cells (`\|` vs `\lVert \rVert` inside `` $`...`$ ``)

| Test ID | Syntax Tested | Rendered Cell |
| :--- | :--- | :--- |
| **R08a** | `` $`\lVert \mathbf{r} \rVert`$ `` and `` $`\lvert j \rvert`$ `` | $`\lVert \mathbf{r}_{Ai}^{\perp} \rVert^2`$ and $`\lvert j \rvert`$ |
| **R08b** | Escaped `\|` inside `` $`...`$ `` in table | $`\|\mathbf{r}_{Ai}^{\perp}\|^2`$ |
