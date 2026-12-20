# Unit 10: Absolute Value & Piecewise Functions

## 1. Graphs of Absolute Value Functions

The parent function is $f(x) = |x|$.

* **Why is it V-shaped?**
  * When $x \ge 0$, $|x| = x$ (a line with slope $+1$).
  * When $x < 0$, $|x| = -x$ (a line with slope $-1$).
  * These two rays meet at a sharp corner called the **vertex** at $(0, 0)$.

Every absolute value graph can be understood by transforming $f(x) = |x|$:

1. **Horizontal Shift ($h$):** Moves the vertex left or right to $x = h$.
   * **Watch the sign!** $|x - 3|$ shifts **right $3$** (because $x = 3$ makes the inside equal $0$).
   * $|x + 3| = |x - (-3)|$ shifts **left $3$**.
2. **Vertical Shift ($k$):** Moves the vertex up ($+k$) or down ($-k$).
   * Together, the **vertex** is always at **$(h, k)$**.
3. **Vertical Stretch/Compression & Reflection ($a$):**
   * If $a > 0$: opens **upward** ($\vee$).
   * If $a < 0$: opens **downward** ($\wedge$, reflected across the $x$-axis).
   * If $|a| > 1$: vertically stretched (narrower/steeper V).
   * If $0 < |a| < 1$: vertically compressed (wider/flatter V).
   * **Quick Graphing Trick:** Plot the vertex $(h, k)$, then draw two rays going out from the vertex with slopes $+a$ (to the right) and $-a$ (to the left).

**Worked Example:** Graph $f(x) = -2|x + 1| + 4$.

* Vertex: $(-1, 4)$.
* $a = -2$: opens **downward** with ray slopes of $-2$ (going right) and $+2$ (going left).
* Points: $(-1, 4)$, $(0, 2)$, $(-2, 2)$, $(1, 0)$, $(-3, 0)$.

---

## 2. Piecewise Functions

A **piecewise function** is defined by different formulas on different intervals of the domain.

$$
f(x) = \begin{cases} x + 3 & \text{if } x < 1 \\ 2x - 5 & \text{if } x \ge 1 \end{cases}
$$

### Evaluating a Piecewise Function

1. Look at the **input $x$** and check which `if` condition it satisfies.
2. Plug $x$ into **only** that matching formula.

* Find $f(-2)$: Since $-2 < 1$, use $x + 3 \implies -2 + 3 = 1$.
* Find $f(1)$: Since $1 \ge 1$, use $2x - 5 \implies 2(1) - 5 = -3$.

### Graphing a Piecewise Function

* Graph each piece **only** over its specified $x$-interval.
* Use an **open circle ($\circ$)** at endpoints with $<$ or $>$.
* Use a **closed circle ($\bullet$)** at endpoints with $\le$ or $\ge$.
* *Double-check:* At any boundary $x$-value, you can never have two closed circles stacked vertically (that would violate the Vertical Line Test!).

---

## 3. Step Functions

A **step function** is a piecewise function whose pieces are horizontal constant segments (like shipping rates by weight or parking garage fees by hour).

* Each step has a constant $y$-value over an interval, creating a staircase appearance on the graph.