# Unit 2: Solving Equations & Inequalities

## 1. Linear Equations with Variables on Both Sides

### The Balance Scale Intuition

Think of an equation as a balanced scale. The equals sign ($=$) is the center pivot. Whatever operation you perform on one side, you **must** perform on the exact same way on the other side to keep it balanced.

### General 5-Step Strategy

1. **Clear fractions/decimals (optional):** Multiply every term on both sides by the Least Common Denominator (LCD).
2. **Distribute** to remove all parentheses.
3. **Combine like terms** on each side separately.
4. **Collect variables on one side** and **constants on the other** using addition/subtraction.
5. **Isolate the variable** by multiplying or dividing by its coefficient.

**Worked Example 1 (Variables on Both Sides with Parentheses):** Solve $4(2x - 3) + 5 = 3(x + 1) + 2x$.

1. Distribute: $8x - 12 + 5 = 3x + 3 + 2x$
2. Combine like terms on each side: $8x - 7 = 5x + 3$
3. Subtract $5x$ from both sides: $3x - 7 = 3$
4. Add $7$ to both sides: $3x = 10$
5. Divide by $3$: $x = \frac{10}{3}$

**Worked Example 2 (Clearing Fractions):** Solve $\frac{1}{2}x + \frac{1}{3} = \frac{2}{3}x - 1$.

1. Multiply the entire equation by the LCD ($6$):

   $$
   6\left(\frac{1}{2}x\right) + 6\left(\frac{1}{3}\right) = 6\left(\frac{2}{3}x\right) - 6(1)
   $$

   $$
   3x + 2 = 4x - 6
   $$
2. Subtract $3x$: $2 = x - 6$
3. Add $6$: $x = 8$

---

## 2. Analyzing the Number of Solutions

After simplifying a linear equation, one of three outcomes occurs:

| Outcome | Meaning | Algebraic Example |
| :--- | :--- | :--- |
| $x = c$ | **Exactly 1 solution** | $3x + 2 = 11 \implies x = 3$ |
| False statement (e.g., $4 = 9$) | **No solution** | $2x + 4 = 2x + 9 \implies 4 = 9$ |
| True statement (e.g., $5 = 5$) | **Infinitely many solutions** | $2(x + 2.5) = 2x + 5 \implies 5 = 5$ |

* **Intuition for No Solution:** $2x + 4 = 2x + 9$ asks when a number plus $4$ equals the *same* number plus $9$. Never!
* **Intuition for Infinitely Many Solutions:** Both sides are identical expressions, so *every* real number works.

---

## 3. Linear Equations with Unknown Coefficients (Literal Equations)

Sometimes equations contain multiple variables (like formulas in physics or geometry). Treat all other letters as known constants and isolate the target variable.

**Worked Example:** Solve $ax - b = cx + d$ for $x$.

1. Move all $x$-terms to the left: $ax - cx - b = d$
2. Move constants to the right: $ax - cx = d + b$
3. **Factor out $x$** (reverse distributive property): $x(a - c) = d + b$
4. Divide both sides by $(a - c)$:

   $$
   x = \frac{d + b}{a - c} \quad (\text{where } a \ne c)
   $$

---

## 4. Multi-Step Inequalities

Inequalities use $<, >, \le, \ge$ instead of $=$. You solve them using the exact same balance rules, with **one critical exception**:

> **Whenever you multiply or divide both sides of an inequality by a NEGATIVE number, you MUST flip the inequality sign.**

* **Why?** Consider $3 < 5$ (true). Multiply both sides by $-1$: we get $-3$ and $-5$. On the number line, $-3$ is to the *right* of $-5$, so $-3 > -5$. Multiplying by a negative flips the entire number line around $0$.

**Worked Example:** Solve $-4(x - 2) + 3 \ge 19$.

1. Distribute: $-4x + 8 + 3 \ge 19$
2. Combine like terms: $-4x + 11 \ge 19$
3. Subtract $11$: $-4x \ge 8$
4. Divide by $-4$ (**flip the sign!**): $x \le -2$

* **Number Line Graphing:**
  * $<$ or $>$ uses an **open circle** ($\circ$) because the boundary number is *not* included.
  * $\le$ or $\ge$ uses a **closed/solid circle** ($\bullet$) because the boundary number *is* included.

---

## 5. Compound Inequalities

A compound inequality combines two inequalities using **AND** or **OR**.

### AND Inequalities (Intersection)

Both conditions must be true simultaneously.

* Example: $-7 < 2x - 3 \le 5$
  1. Add $3$ to all three parts: $-4 < 2x \le 8$
  2. Divide all three parts by $2$: $-2 < x \le 4$
* **Special Case (No Solution):** $x > 5 \text{ AND } x < 2$. No number is simultaneously greater than $5$ and less than $2$.

### OR Inequalities (Union)

At least one condition must be true.

* Example: $3x + 1 < -5 \quad \text{or} \quad 2x - 4 \ge 6$
  * Left: $3x < -6 \implies x < -2$
  * Right: $2x \ge 10 \implies x \ge 5$
  * Solution: $x < -2 \text{ or } x \ge 5$
* **Special Case (All Real Numbers):** $x < 5 \text{ OR } x > 2$. Every real number satisfies at least one of these!