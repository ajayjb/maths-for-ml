# Unit 5: Forms of Linear Equations

There are three standard ways to write the equation of a line. All three describe the **exact same line**, but each makes different information immediately visible.

---

* **$m$** = slope
* **$b$** = $y$-intercept, located at $(0, b)$

### Graphing from Slope-Intercept Form

**Example:** Graph $y = -\frac{2}{3}x + 4$.

1. Plot the $y$-intercept at $(0, 4)$.
2. Use the slope $m = \frac{-2}{3}$: move **down $2$** and **right $3$** to reach $(3, 2)$.
3. Repeat to get $(6, 0)$, then draw a straight line through the points.

### Writing Slope-Intercept Form

* **Given slope $m$ and a point $(x_1, y_1)$:** Plug $m$, $x_1$, and $y_1$ into $y = mx + b$ and solve for $b$.
* **Given two points $(x_1, y_1)$ and $(x_2, y_2)$:**
  1. Calculate $m = \frac{y_2 - y_1}{x_2 - x_1}$.
  2. Plug $m$ and *either* point into $y = mx + b$ to solve for $b$.

**Worked Example:** Find the equation of the line through $(-2, 7)$ and $(4, -5)$.

1. Slope: $m = \frac{-5 - 7}{4 - (-2)} = \frac{-12}{6} = -2$.
2. Solve for $b$ using $(4, -5)$: $-5 = -2(4) + b \implies -5 = -8 + b \implies b = 3$.
3. Equation: $y = -2x + 3$.

---

### Where It Comes From

Start with the slope formula using a known point $(x_1, y_1)$ and any general point $(x, y)$ on the line:

$$
m = \frac{y - y_1}{x - x_1}
$$

Multiply both sides by $(x - x_1)$:

$$
y - y_1 = m(x - x_1)
$$

### Using Point-Slope Form

* **Example:** Write the equation of a line with slope $m = \frac{1}{2}$ passing through $(-4, 3)$.

  $$
  y - 3 = \frac{1}{2}(x - (-4)) \implies y - 3 = \frac{1}{2}(x + 4)
  $$
* **Watch the signs!** In $y - y_1 = m(x - x_1)$, the signs inside are **opposite** the coordinates of the point:
  * $y + 5 = 3(x - 2)$ has slope $3$ and passes through $(2, -5)$.

---

* $A$, $B$, and $C$ are integers (no fractions/decimals), $A \ge 0$, and $A, B$ are not both $0$.
* **Best for:** Finding $x$- and $y$-intercepts quickly (using the cover-up method) and modeling budget/resource constraints (e.g., $\$3$ per apple and $\$5$ per melon for a total of $\$30$: $3a + 5m = 30$).

### Converting Between Forms

**Example 1 (Standard $\to$ Slope-Intercept):** Convert $3x - 4y = 12$ to $y = mx + b$.

1. Subtract $3x$: $-4y = -3x + 12$
2. Divide by $-4$: $y = \frac{3}{4}x - 3$ (Slope is $\frac{3}{4}$, $y$-intercept is $-3$).

**Example 2 (Point-Slope $\to$ Standard):** Convert $y - 2 = \frac{2}{3}(x + 1)$ to Standard Form.

1. Multiply everything by $3$ to clear the fraction: $3y - 6 = 2(x + 1)$
2. Distribute: $3y - 6 = 2x + 2$
3. Move $x$ and $y$ to one side, constants to the other: $-2x + 3y = 8$
4. Multiply by $-1$ so $A > 0$: $2x - 3y = -8$.

---

## 4. Summary: Which Form Should I Use?

| If you are given... | Best Form to Start With |
| :--- | :--- |
| Slope and $y$-intercept | **Slope-Intercept** ($y = mx + b$) |
| Slope and *any* point (or two points) | **Point-Slope** ($y - y_1 = m(x - x_1)$) |
| A word problem about two items adding to a total | **Standard Form** ($Ax + By = C$) |