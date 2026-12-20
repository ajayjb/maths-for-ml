# Unit 6: Systems of Equations

## 1. Introduction to Systems of Equations

A **system of linear equations** is a collection of two or more linear equations involving the same set of variables (usually $x$ and $y$).

* **What is a solution?** An ordered pair $(x, y)$ that makes **every** equation in the system true at the exact same time.
* **Geometric Meaning:** Each linear equation represents a line on the coordinate plane. The solution to the system is the **point of intersection** where the lines cross.

### Checking a Solution

To check if $(3, -1)$ is a solution to:

$$
\begin{cases} 2x + y = 5 \\ x - 3y = 6 \end{cases}
$$

* Equation 1: $2(3) + (-1) = 6 - 1 = 5$ (True!)
* Equation 2: $3 - 3(-1) = 3 + 3 = 6$ (True!)
* Since it satisfies **both**, $(3, -1)$ is the solution.

---

## 2. Solving Systems by Graphing

1. Rewrite both equations in slope-intercept form ($y = mx + b$).
2. Graph both lines carefully on the same coordinate plane.
3. Read the coordinates $(x, y)$ of their intersection point.
4. **Always check** the point in both original equations (graphing can be imprecise if the intersection involves fractions!).

---

## 3. Solving Systems by Substitution

Best used when one variable is already isolated (e.g., $y = 3x - 2$) or has a coefficient of $1$ or $-1$.

### Step-by-Step Strategy

1. Isolate one variable in one of the equations.
2. **Substitute** that entire expression into the *other* equation (use parentheses!).
3. Solve the resulting single-variable equation.
4. **Back-substitute** that value into either original equation to find the other variable.

**Worked Example:**

$$
\begin{cases} y = -2x + 7 \\ 3x - 2y = 7 \end{cases}
$$

1. $y$ is already isolated in Equation 1. Substitute $(-2x + 7)$ for $y$ in Equation 2:

   $$
   3x - 2(-2x + 7) = 7
   $$
2. Distribute $-2$:

   $$
   3x + 4x - 14 = 7
   $$
3. Combine like terms and solve for $x$:

   $$
   7x - 14 = 7 \implies 7x = 21 \implies x = 3
   $$
4. Back-substitute $x = 3$ into $y = -2x + 7$:

   $$
   y = -2(3) + 7 = -6 + 7 = 1
   $$
5. **Solution:** $(3, 1)$.

---

## 4. Solving Systems by Elimination (Linear Combination)

### Why Are We Allowed to Add or Subtract Equations?

If $A = B$ and $C = D$, adding $C$ to the left side and $D$ to the right side gives $A + C = B + D$. Because $C$ and $D$ are equal, we are adding the exact same quantity to both sides of the first equation, keeping it perfectly balanced!

### Step-by-Step Strategy

1. Line up both equations in Standard Form ($Ax + By = C$).
2. Multiply one or both equations by constants so that one variable has **opposite coefficients** (e.g., $+6y$ and $-6y$).
3. **Add** the two equations together—that variable cancels out!
4. Solve for the remaining variable, then back-substitute to find the first.

**Worked Example:**

$$
\begin{cases} 4x + 3y = 10 \\ 3x - 2y = -1 \end{cases}
$$

1. Eliminate $y$ by multiplying Equation 1 by $2$ and Equation 2 by $3$:

   $$
   \begin{cases} 8x + 6y = 20 \\ 9x - 6y = -3 \end{cases}
   $$
2. Add vertically ($+6y$ and $-6y$ cancel):

   $$
   17x = 17 \implies x = 1
   $$
3. Substitute $x = 1$ into $4x + 3y = 10$:

   $$
   4(1) + 3y = 10 \implies 3y = 6 \implies y = 2
   $$
4. **Solution:** $(1, 2)$.

---

## 5. Number of Solutions to a System

| Visual (Graph) | Slopes & Intercepts | Algebraic Result | Solutions |
| :--- | :--- | :--- | :--- |
| **Intersecting lines** | Different slopes ($m_1 \ne m_2$) | $x = c, y = d$ | **Exactly 1 solution** |
| **Parallel lines** | Same slope ($m_1 = m_2$), different $y$-intercepts ($b_1 \ne b_2$) | False statement (e.g., $0 = 5$) | **No solution** (Inconsistent) |
| **Same line (coincident)** | Same slope ($m_1 = m_2$), same $y$-intercept ($b_1 = b_2$) | True statement (e.g., $0 = 0$) | **Infinitely many solutions** (Dependent) |

---

## 6. Systems of Equations Word Problems

1. **Define your variables clearly** (e.g., let $a =$ number of adult tickets, $c =$ number of child tickets).
2. **Write two equations**—usually one for **total quantity** and one for **total value/cost**.
3. **Solve** using substitution or elimination.

**Worked Example:** A movie theater sold $120$ tickets total. Adult tickets cost $\$10$ and child tickets cost $\$6$. Total revenue was $\$1000$. How many of each were sold?

* Quantity equation: $a + c = 120$
* Value equation: $10a + 6c = 1000$
* Multiply the first equation by $-6$: $-6a - 6c = -720$.
* Add to the second equation: $4a = 280 \implies a = 70$.
* Then $c = 120 - 70 = 50$.
* **Answer:** $70$ adult tickets and $50$ child tickets.