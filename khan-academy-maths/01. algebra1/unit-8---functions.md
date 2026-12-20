# Unit 8: Functions

## 1. What is a Function?

A **function** is a special relationship (a "machine") that assigns **each input ($x$)** to **exactly one output ($y$)**.

* **Allowed:** Two different inputs producing the same output (e.g., $f(3) = 9$ and $f(-3) = 9$).
* **NOT Allowed:** One input producing two different outputs (e.g., $(2, 5)$ and $(2, 8)$ in the same relation).

### Recognizing Functions

* **From a Table / Set of Points:** Check if any $x$-value repeats with a *different* $y$-value. If it does, it is **not** a function.
* **From a Graph (Vertical Line Test):** Imagine sweeping a vertical line across the graph from left to right. If the vertical line ever hits the graph in **more than one point** at the same time, it is **not** a function.

---

* $f(x)$ is read **"$f$ of $x$"** (it does **NOT** mean $f$ multiplied by $x$!).
* $x$ is the **input** (independent variable); $f(x)$ is the **output** (dependent variable, same as $y$).
* **Evaluating:** If $f(x) = 3x - 5$, then $f(4) = 3(4) - 5 = 7$.
* **Finding Inputs from Outputs:** If $f(x) = 10$, solve $3x - 5 = 10 \implies 3x = 15 \implies x = 5$.

---

## 3. Domain and Range

* **Domain:** The set of all possible **input ($x$)** values.
  * *From a graph:* Scan from **left to right**.
  * *From a formula (Algebraic Restrictions):*
    1. **No division by zero:** For $f(x) = \frac{1}{x - 4}$, $x - 4 \ne 0 \implies x \ne 4$.
    2. **No square roots of negative numbers (in reals):** For $g(x) = \sqrt{x + 2}$, $x + 2 \ge 0 \implies x \ge -2$.
  * *From a word problem:* Real-world limits (e.g., time $t \ge 0$, number of people must be a non-negative integer).
* **Range:** The set of all possible **output ($y$)** values.
  * *From a graph:* Scan from **bottom to top**.

---

## 4. Key Features of Function Graphs

* **Increasing Interval:** The $x$-values where the graph goes **up** as you move left to right.
* **Decreasing Interval:** The $x$-values where the graph goes **down** as you move left to right.
* **Positive Interval:** The $x$-values where $f(x) > 0$ (graph is **above** the $x$-axis).
* **Negative Interval:** The $x$-values where $f(x) < 0$ (graph is **below** the $x$-axis).
* **Relative (Local) Maximum / Minimum:** A peak or valley compared to the points immediately next to it.
* **Absolute (Global) Maximum / Minimum:** The highest or lowest point on the *entire* graph.

---

## 5. Average Rate of Change

For a non-linear function, the slope constantly changes. The **average rate of change** of $f(x)$ over the interval $[a, b]$ is simply the slope of the straight line (secant line) connecting $(a, f(a))$ and $(b, f(b))$:

$$
\text{Average Rate of Change} = \frac{f(b) - f(a)}{b - a}
$$

**Worked Example:** Find the average rate of change of $f(x) = x^2 + 1$ over $[1, 4]$.

* $f(1) = 1^2 + 1 = 2$
* $f(4) = 4^2 + 1 = 17$
* $\text{Rate} = \frac{17 - 2}{4 - 1} = \frac{15}{3} = 5$.

---

An **inverse function** reverses what $f$ does: if $f(a) = b$, then $f^{-1}(b) = a$.

* **Notation Warning:** $f^{-1}(x)$ does **NOT** mean $\frac{1}{f(x)}$. The $-1$ is a label for "inverse".
* **Graphically:** $f^{-1}(x)$ is the mirror reflection of $f(x)$ across the line $y = x$.

### Finding the Inverse of a Linear Function (4 Steps)

1. Replace $f(x)$ with $y$.
2. Swap $x$ and $y$.
3. Solve for $y$.
4. Replace $y$ with $f^{-1}(x)$.

**Worked Example:** Find the inverse of $f(x) = 2x - 8$.

1. $y = 2x - 8$
2. $x = 2y - 8$
3. $x + 8 = 2y \implies y = \frac{1}{2}x + 4$
4. $f^{-1}(x) = \frac{1}{2}x + 4$.