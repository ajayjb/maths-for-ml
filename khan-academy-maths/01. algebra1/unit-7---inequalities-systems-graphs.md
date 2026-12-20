# Unit 7: Inequalities (Systems & Graphs)

## 1. Checking Solutions of Two-Variable Inequalities

A two-variable linear inequality (such as $y > 2x - 3$ or $3x + 4y \le 12$) has an entire **region** of ordered pairs $(x, y)$ as its solutions.

* To check if $(2, 5)$ is a solution to $y > 2x - 3$:

  $$
  5 > 2(2) - 3 \implies 5 > 1 \quad (\text{True!})
  $$
* To check if $(2, 1)$ is a solution to $y > 2x - 3$:

  $$
  1 > 2(2) - 3 \implies 1 > 1 \quad (\text{False! } 1 \text{ is not strictly greater than } 1.)
  $$

---

## 2. Graphing Two-Variable Linear Inequalities

Graphing an inequality splits the entire coordinate plane into two **half-planes** separated by a **boundary line**.

### Step-by-Step Method

1. **Graph the Boundary Line:** Treat the inequality as an equation ($=$) and graph the line.
   * **Dashed line (`- - -`)** for $<$ or $>$ (points *on* the line are **NOT** solutions).
   * **Solid line (`_____`)** for $\le$ or $\ge$ (points *on* the line **ARE** solutions).
2. **Shade the Correct Half-Plane:**
   * **Test Point Method (100% foolproof):** Pick any point **not** on the boundary line—$(0, 0)$ is the easiest!
     * Plug it into the original inequality.
     * If **True**, shade the side containing $(0, 0)$.
     * If **False**, shade the opposite side.
   * **Slope-Intercept Shortcut:** If the inequality is solved for $y$:
     * $y > mx + b$ or $y \ge mx + b \implies$ shade **above** the line.
     * $y < mx + b$ or $y \le mx + b \implies$ shade **below** the line. *(Remember: if you divide by a negative to isolate $y$, flip the inequality sign first!)*

---

## 3. Systems of Linear Inequalities

A **system of linear inequalities** consists of two or more inequalities graphed on the same coordinate plane.

* **Solution Set:** The **overlapping (double-shaded) region** where *every* inequality in the system is true simultaneously.

### Checking Boundary Points on a System

* A point inside the overlapping region $\implies$ **Solution**.
* A point on a **solid** boundary of the overlapping region $\implies$ **Solution**.
* A point on a **dashed** boundary of the overlapping region $\implies$ **NOT a solution**.
* The intersection point of a **solid** line and a **dashed** line $\implies$ **NOT a solution** (it fails the strict inequality).

---

## 4. Modeling with Systems of Inequalities

Real-world constraints often use phrases like:

* "at least" $\implies \ge$
* "at most" / "no more than" / "budget of" $\implies \le$
* "more than" $\implies >$
* "fewer than" / "less than" $\implies <$

**Worked Example:** You can work at most $20$ hours a week between two jobs: tutoring ($t$, pays $\$15/\text{hr}$) and lifeguarding ($l$, pays $\$12/\text{hr}$). You need to earn at least $\$270$ per week.

* Time constraint: $t + l \le 20$
* Earnings constraint: $15t + 12l \ge 270$
* Non-negativity constraints (you can't work negative hours): $t \ge 0, l \ge 0$.