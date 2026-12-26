# Unit 6: Systems of Equations

These notes follow the Khan Academy Algebra 1 unit [Systems of equations](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:systems-of-equations). Each section matches a Learn video or article, and the worked examples are the ones used in those lessons.

Khan Academy’s unit description: if one line is useful, see what two lines can do. This unit covers writing systems of equations, solving those systems, and interpreting what the solutions mean in a real-world context.

---

## 1. Introduction to systems of equations

### Systems of equations: trolls, tolls (1 of 2)

A traveler must cross a bridge to reach a castle. The troll charges a \$5 toll, but the traveler has no money. The troll offers a riddle instead.

The troll only accepts \$5 and \$10 bills. He has **900 bills** in total, and the total value of those bills is **\$5,500**. The riddle asks: how many \$5 bills and how many \$10 bills does he have?

Define the unknowns:

- \(f\) = number of \$5 bills
- \(t\) = number of \$10 bills

The first clue, 900 bills in total, becomes

\[
f + t = 900.
\]

The second clue, total value \$5,500, becomes

\[
5f + 10t = 5500.
\]

Each equation has two unknowns. Many combinations satisfy \(f + t = 900\), and many combinations have total value \$5,500. Using **both** equations at once is what makes the problem solvable. Two or more equations that share the same variables form a **system of equations**.

### Systems of equations: trolls, tolls (2 of 2)

The same system is solved visually. Plot \(f\) on one axis and \(t\) on the other.

For \(f + t = 900\):

- If \(t = 0\), then \(f = 900\).
- If \(f = 0\), then \(t = 900\).

All pairs that satisfy the first equation lie on the line through those intercepts.

For \(5f + 10t = 5500\):

| \(t\) | \(f\) |
| --- | --- |
| \(0\) | \(1100\) because \(5f = 5500\) |
| \(550\) | \(0\) because \(10t = 5500\) |

All pairs that satisfy the second equation lie on the line through \((1100, 0)\) and \((0, 550)\).

A pair that satisfies **both** clues is a point that lies on **both** lines: the intersection. From a rough graph the intersection looks like about \(700\) fives and \(200\) tens. Check:

\[
700 + 200 = 900,
\]

\[
5 \cdot 700 = 3500, \qquad 10 \cdot 200 = 2000, \qquad 3500 + 2000 = 5500.
\]

The troll has **700 five-dollar bills** and **200 ten-dollar bills**.

### Testing a solution to a system of equations

Is \((-1, 7)\) a solution of

\[
\begin{cases}
x + 2y = 13 \\
3x - y = -11
\end{cases}
?\]

A solution must satisfy **both** equations.

First equation:

\[
-1 + 2(7) = -1 + 14 = 13.
\]

True. The point lies on the first line.

Second equation:

\[
3(-1) - 7 = -3 - 7 = -10.
\]

\(-10 \ne -11\). False. The point does not lie on the second line.

So \((-1, 7)\) is **not** a solution of the system. Satisfying one equation is not enough.

### Systems of equations with graphing: y=7/5x-5 & y=3/5x-1

Both equations are already in slope-intercept form.

First line: \(y\)-intercept \(-5\), slope \(\frac{7}{5}\). From \((0, -5)\), move 5 right and 7 up to \((5, 2)\).

Second line: \(y\)-intercept \(-1\), slope \(\frac{3}{5}\). From \((0, -1)\), move 5 right and 3 up to \((5, 2)\).

The lines intersect at \((5, 2)\). That ordered pair is the solution. Check by substituting into both original equations.

### Systems of equations with graphing: exact & approximate solutions

**Exact solution from intercepts.** Graph a standard-form system by finding intercepts. From the intercept work in the video, the first equation is \(-x - 3y = 9\) and the second is \(6x - 6y = -6\).

First equation: when \(x = 0\), \(-3y = 9\), so \(y = -3\). When \(y = 0\), \(-x = 9\), so \(x = -9\). The line goes through \((0, -3)\) and \((-9, 0)\).

Second equation: when \(x = 0\), \(-6y = -6\), so \(y = 1\). When \(y = 0\), \(6x = -6\), so \(x = -1\). The line goes through \((0, 1)\) and \((-1, 0)\).

The intersection is \((-3, -2)\).

**Approximate solution from a graph.** When the intersection is not on a grid point, read the coordinates carefully. In the video the intersection is a little left of \(x = -1.5\) and a little below \(y = 1.5\), so the approximate solution is about \((-1.6, 1.4)\).

**Exact solution in slope-intercept form.** Graph

\[
y = -7x + 3, \qquad y = -x - 3.
\]

The first line has intercept \(3\) and slope \(-7\). The second has intercept \(-3\) and slope \(-1\). They intersect at \((1, -4)\).

### Setting up a system of equations from context example (pet weights)

Sanjay’s dog weighs five times as much as his cat. The dog is also 20 kilograms heavier than the cat. Let \(c\) be the cat’s weight and \(d\) the dog’s weight.

“Five times as much” gives

\[
d = 5c.
\]

“20 kilograms heavier” gives

\[
d = c + 20.
\]

The video only sets up the system. Each sentence in the problem usually produces one equation.

### Setting up a system of linear equations example (weight and price)

Lauren blends dark roast and light roast beans. She needs **80 kilograms** in total. Dark roast costs **\$3 per kilogram**, light roast costs **\$2 per kilogram**, and she wants to spend **\$220**. Let \(D\) be kilograms of dark roast and \(L\) kilograms of light roast.

Total weight:

\[
D + L = 80.
\]

Total cost:

\[
3D + 2L = 220.
\]

One sentence usually focuses on the total quantity; another focuses on the total price.

### Interpreting points in context of graphs of systems

The same coffee blend is graphed with \(x\) = kilograms of dark roast and \(y\) = kilograms of light roast:

\[
x + y = 80, \qquad 3x + 2y = 220.
\]

The blue line is the 80 kg constraint. The green line is the \$220 constraint.

- **Point C** lies on the green line and above the blue line. She spends exactly \$220, but uses more than 80 kg (about 10 kg dark and 95 kg light, about 105 kg total).
- **Point D** lies on the blue line and below the green line. She uses exactly 80 kg, but spends less than \$220. For example \(x = 20\), \(y = 60\): \(3(20) + 2(60) = 180\).
- **Point F** lies below both lines. She uses fewer than 80 kg and spends less than \$220. About 30 kg of each: 60 kg total and \(3(30) + 2(30) = 150\) dollars.
- **Point E** is the intersection. It meets both constraints: exactly 80 kg and exactly \$220.

---

## 2. Solving systems of equations with substitution

### Systems of equations with substitution: potato chips

This continues the potato-chip system from the elimination lesson:

\[
\begin{cases}
200m + 300w = 1200 \\
100m + 400w = 1100
\end{cases}
\]

The talking bird’s method: solve one equation for one variable, then substitute.

From the second equation, subtract \(400w\) and divide by 100:

\[
m = -4w + 11.
\]

Substitute into the first equation:

\[
200(-4w + 11) + 300w = 1200.
\]

Distribute:

\[
-800w + 2200 + 300w = 1200,
\]

\[
-500w + 2200 = 1200,
\]

\[
-500w = -1000,
\]

\[
w = 2.
\]

This matches the elimination result. Substitute \(w = 2\) back to find \(m\). Substitution and elimination give the same solution.

### Systems of equations with substitution: -3x-4y=-2 & y=2x-5

The second equation already isolates \(y\). Substitute \(y = 2x - 5\) into the first:

\[
-3x - 4(2x - 5) = -2.
\]

Distribute carefully because of the leading minus:

\[
-3x - 8x + 20 = -2,
\]

\[
-11x + 20 = -2,
\]

\[
-11x = -22,
\]

\[
x = 2.
\]

Then

\[
y = 2(2) - 5 = -1.
\]

The solution is \((2, -1)\). Check in the first equation: \(-3(2) - 4(-1) = -6 + 4 = -2\).

### Substitution method review (systems of equations)

Substitution isolates one variable in one equation and replaces that variable in the other equation.

**Example 1.**

\[
\begin{cases}
3x + y = -3 \\
x = -y + 3
\end{cases}
\]

Substitute \(x = -y + 3\):

\[
3(-y + 3) + y = -3 \implies -3y + 9 + y = -3 \implies -2y = -12 \implies y = 6.
\]

Then \(x = -6 + 3 = -3\). Solution: \(x = -3\), \(y = 6\). Check: \(3(-3) + 6 = -3\).

**Example 2.**

\[
\begin{cases}
7x + 10y = 36 \\
-2x + y = 9
\end{cases}
\]

Solve the second equation for \(y\): \(y = 2x + 9\). Substitute:

\[
7x + 10(2x + 9) = 36 \implies 27x + 90 = 36 \implies 3x = -6 \implies x = -2.
\]

Then \(y = 2(-2) + 9 = 5\). Solution: \(x = -2\), \(y = 5\).

**Practice.**

\[
\begin{cases}
-5x + 4y = 3 \\
x = 2y - 15
\end{cases}
\qquad \text{solution } x = 9,\ y = 12.
\]

\[
\begin{cases}
5x - 7y = 58 \\
y = -x + 2
\end{cases}
\qquad \text{solution } x = 6,\ y = -4.
\]

---

## 3. Solving systems of equations with elimination

### Systems of equations with elimination: King's cupcakes

The king needs to know how many cupcakes adults and children eat. At one party, 500 adults and 200 children ate 2,900 cupcakes. At another, 500 adults and 300 children ate 3,100 cupcakes. Let \(a\) be cupcakes per adult and \(c\) cupcakes per child:

\[
\begin{cases}
500a + 200c = 2900 \\
500a + 300c = 3100
\end{cases}
\]

Subtract the second equation from the first. Subtracting \(500a + 300c\) is the same as subtracting 3,100, because those two expressions are equal:

\[
(500a + 200c) - (500a + 300c) = 2900 - 3100,
\]

\[
-100c = -200 \implies c = 2.
\]

Substitute into the first equation:

\[
500a + 200(2) = 2900 \implies 500a + 400 = 2900 \implies 500a = 2500 \implies a = 5.
\]

Each adult eats **5** cupcakes and each child eats **2**.

### Elimination strategies

The question is which operations eliminate a variable. Check by actually combining.

**First system.** From the arithmetic in the video, the equations are \(5x - 3y = -3\) and \(5x + 4y = 6\).

- Adding gives \(10x + y = 3\). No variable is eliminated.
- Subtracting the bottom equation from the top eliminates \(x\): \(-7y = -9\).
- Multiplying the top by 2, then adding, does not eliminate a variable.

**Second system.** From the arithmetic in the video, the equations are \(4x + 4y = -2\) and \(x - 2y = 5\).

- Multiply the bottom by 2, then add: the \(y\) terms cancel.
- Multiply the bottom by 4, then subtract the bottom from the top: the \(x\) terms cancel.
- Multiply the top by \(\frac{1}{2}\), then add: the \(y\) terms cancel.

All three strategies work for that system.

**Third system.** From the arithmetic in the video, the equations are \(3x - 3y = 7\) and \(-2x + 4y = 7\).

- Subtracting the bottom from the top eliminates nothing.
- Multiply the top by 3 and the bottom by 2, then add: nothing is eliminated.
- Multiply the top by 2 and the bottom by 3, then add: \(6x\) and \(-6x\) cancel.

### Systems of equations with elimination: x-4y=-18 & -x+3y=11

Add the equations. Adding \(-x + 3y\) to the left side of the first equation is legitimate because that expression equals 11, so add 11 to the right side:

\[
(x - 4y) + (-x + 3y) = -18 + 11,
\]

\[
-y = -7 \implies y = 7.
\]

Substitute into the first equation:

\[
x - 4(7) = -18 \implies x - 28 = -18 \implies x = 10.
\]

The solution is \((10, 7)\). Graphically, that is the intersection of the two lines.

### Systems of equations with elimination: potato chips

At one party, 200 men and 300 women ate 1,200 bags of chips. At another, 100 men and 400 women ate 1,100 bags. Let \(m\) and \(w\) be bags per man and per woman:

\[
\begin{cases}
200m + 300w = 1200 \\
100m + 400w = 1100
\end{cases}
\]

The coefficients of \(m\) are not already opposites. Multiply the second equation by \(-2\):

\[
-200m - 800w = -2200.
\]

Add to the first equation:

\[
-500w = -1000 \implies w = 2.
\]

Substitute into the second original equation:

\[
100m + 400(2) = 1100 \implies 100m + 800 = 1100 \implies 100m = 300 \implies m = 3.
\]

Men eat **3** bags each; women eat **2** bags each.

### Systems of equations with elimination (and manipulation)

**Example 1.**

\[
\begin{cases}
5x - 10y = 15 \\
3x - 2y = 3
\end{cases}
\]

Adding or subtracting immediately does not cancel a variable. To cancel the \(y\) terms, multiply the second equation by \(-5\):

\[
-15x + 10y = -15.
\]

Add to the first equation:

\[
-10x = 0 \implies x = 0.
\]

Then \(5(0) - 10y = 15 \implies y = -\frac{3}{2}\). The solution is \(\left(0, -\frac{3}{2}\right)\). Check: \(3(0) - 2\left(-\frac{3}{2}\right) = 3\).

**Example 2.**

\[
\begin{cases}
5x + 7y = 15 \\
7x - 3y = 5
\end{cases}
\]

To eliminate \(x\), multiply the first equation by 7 and the second by \(-5\):

\[
35x + 49y = 105, \qquad -35x + 15y = -25.
\]

Add:

\[
64y = 80 \implies y = \frac{5}{4}.
\]

Substitute into \(7x - 3y = 5\):

\[
7x - 3\left(\frac{5}{4}\right) = 5 \implies 7x - \frac{15}{4} = 5 \implies 7x = \frac{35}{4} \implies x = \frac{5}{4}.
\]

The solution is \(\left(\frac{5}{4}, \frac{5}{4}\right)\). Check: \(5\cdot\frac{5}{4} + 7\cdot\frac{5}{4} = \frac{60}{4} = 15\).

### Elimination method review (systems of linear equations)

**Example 1.**

\[
\begin{cases}
2y + 7x = -5 \\
5y - 7x = 12
\end{cases}
\]

The \(x\) terms are already opposites. Add:

\[
7y = 7 \implies y = 1.
\]

Then \(2(1) + 7x = -5 \implies x = -1\). Solution: \(x = -1\), \(y = 1\). Check: \(5(1) - 7(-1) = 12\).

**Example 2.**

\[
\begin{cases}
-9y + 4x - 20 = 0 \\
-7y + 16x - 80 = 0
\end{cases}
\]

Multiply the first equation by \(-4\):

\[
36y - 16x + 80 = 0.
\]

Add to the second equation:

\[
29y = 0 \implies y = 0.
\]

Then \(-16x + 80 = 0 \implies x = 5\). Solution: \(x = 5\), \(y = 0\).

**Practice.**

\[
\begin{cases}
3x + 8y = 15 \\
2x - 8y = 10
\end{cases}
\qquad \text{add to eliminate } y:\ x = 5,\ y = 0.
\]

\[
\begin{cases}
10y - 11x = -4 \\
-2y + 3x = 4
\end{cases}
\qquad \text{multiply the second equation by } 5:\ x = 4,\ y = 4.
\]

---

## 4. Equivalent systems of equations

### Why can we subtract one equation from the other in a system of equations?

A balance scale shows two masses \(x\) and one mass \(y\) balancing 8 kg:

\[
2x + y = 8.
\]

One equation is not enough: \(x\) and \(y\) depend on each other.

A second scale shows one \(x\) and one \(y\) balancing 5 kg:

\[
x + y = 5.
\]

Because \(x + y\) has the same mass as 5 kg, removing \(x + y\) from the first scale is the same as removing 5 kg:

\[
(2x + y) - (x + y) = 8 - 5 \implies x = 3.
\]

Then \(3 + y = 5 \implies y = 2\). Check: \(2(3) + 2 = 8\).

Subtracting one equation from the other is ordinary “do the same thing to both sides,” using the second equation to know what to subtract.

### Worked example: equivalent systems of equations

Two systems are **equivalent** if they have the same solution.

The teacher’s system is compared with Vivek’s and Camila’s systems.

From the video:

- The teacher’s second equation is \(-4x + 5y = 1\).
- Vivek keeps one teacher equation unchanged. His other equation is \(-3x + 7y = 0\). That new equation comes from adding the teacher’s two equations: he added \(x + 2y\) on the left and \(-1\) on the right, so the teacher’s first equation is \(x + 2y = -1\). Adding the equations produces an equivalent system.
- Camila’s first equation is the teacher’s second equation. Her second equation is the teacher’s first equation multiplied by \(-8\): \(-8x - 16y = 8\). Multiplying both sides of an equation by the same nonzero number does not change the line, so the system stays equivalent.

**Both Vivek and Camila** obtained systems equivalent to the teacher’s system. Operations that keep a system equivalent: multiply both sides of an equation by a nonzero scalar, or add/subtract the two equations.

### Worked example: non-equivalent systems of equations

Scarlett and Hansol are compared with their teacher’s system.

Scarlett’s equation \(14x - 7y = 2\) is compared with the teacher’s \(14x - 7y = 7\). The \(x\) and \(y\) coefficients match, but the constants do not. In slope-intercept form those become \(y = 2x - 1\) and \(y = 2x - \frac{2}{7}\): same slope, different intercepts, parallel lines. No pair can satisfy both, so Scarlett’s system is **not** equivalent.

Hansol has the same issue: equations \(5x - y\) with constants \(-6\) and \(3\). Those lines are parallel, so Hansol’s system is **not** equivalent either.

**Neither** student obtained an equivalent system.

### Reasoning with systems of equations

Equivalent equations have exactly the same solutions. For example, \(2x = 10\) and \(x = 5\) are equivalent.

Start with

\[
\begin{cases}
2x + y = 8 \\
x + y = 5
\end{cases}
\]

Multiply the second equation by \(-2\):

\[
-2x - 2y = -10.
\]

That replacement is equivalent. Next keep \(2x + y = 8\) and add the same quantity to both sides of the second equation. Because the system says \(2x + y = 8\), adding \(2x + y\) to the left and 8 to the right is adding the same amount to both sides:

\[
-2x - 2y + 2x + y = -10 + 8 \implies -y = -2.
\]

The equivalent system is now \(2x + y = 8\) and \(-y = -2\). Multiply the second equation by \(-1\): \(y = 2\). Substitute: \(2x + 2 = 8\), then \(2x = 6\), then \(x = 3\). The chain of equivalent systems ends at

\[
x = 3, \qquad y = 2.
\]

Solving a system means rewriting its constraints in equivalent ways until the solution pair is explicit. Both equations remain constraints the whole time.

### Equivalent systems of equations review

Systems with the same solution are equivalent. You can replace one equation by the sum of the two equations, or replace an equation by a nonzero multiple of itself. Two systems are not equivalent if a solution of one is not a solution of the other.

**Example 1.**

| System A | System B |
| --- | --- |
| \(-12x + 9y = 7\) | \(-12x + 9y = 7\) |
| \(9x - 12y = 6\) | \(3x - 4y = 2\) |

Multiplying System B’s second equation by 3 gives \(9x - 12y = 6\), which is System A. The systems are equivalent.

**Example 2.**

| System A | System B |
| --- | --- |
| \(-9x - 4y = 5\) | \(-7x + y = 1\) |
| \(2x + 5y = -4\) | \(2x + 5y = -4\) |

Adding System A’s equations gives \(-7x + y = 1\). Replacing the first equation produces System B. The systems are equivalent.

**Example 3.**

| System A | System B |
| --- | --- |
| \(-4x + 10y = 1\) | \(-9x - y = 8\) |
| \(-x - 2y = -3\) | \(-x - 2y = 4\) |

The second equations have the same coefficients but different constants. A pair such as \(x = 1\), \(y = 1\) satisfies System A’s second equation and fails System B’s. The systems are not equivalent.

**Practice.** Teacher: \(5x + 3y = -1\) and \(4x - 9y = 8\).

- Elsa: \(4x - 9y = 8\) and \(9x - 6y = 7\). The second equation is the sum of the teacher’s equations, so Elsa’s system is equivalent.
- Olaf: \(15x + 9y = -3\) and \(4x - 9y = -5\). The second equation matches the teacher’s coefficients but not the constant, so Olaf’s system is not equivalent.

Only Elsa’s system is equivalent.

Teacher: \(-4x + 10y = 1\) and \(-5x - 11y = 7\).

- Nour: \(-9x - y = 8\) and \(-5x - 11y = 1\). Not equivalent.
- Leo: \(-4x + 10y = 1\) and \(-9x - y = 8\). The second equation is the sum of the teacher’s equations. Equivalent.

Only Leo’s system is equivalent.

---

## 5. Number of solutions to systems of equations

### Systems of equations number of solutions: fruit prices (1 of 2)

One week the kingdom bought 2 pounds of apples and 1 pound of bananas for \$3. Another week they bought 6 pounds of apples and 3 pounds of bananas for \$15. Let \(a\) and \(b\) be the prices per pound:

\[
\begin{cases}
2a + b = 3 \\
6a + 3b = 15
\end{cases}
\]

Multiply the first equation by \(-3\): \(-6a - 3b = -9\). Add to the second equation:

\[
0 = 6.
\]

The variables disappear and the statement is false. There is **no solution**.

In slope-intercept form:

\[
b = -2a + 3, \qquad b = -2a + 5.
\]

Same slope, different intercepts: parallel lines that never intersect. The information is **inconsistent**. Possible explanations: a recording error, or prices that changed between visits.

### Systems of equations number of solutions: fruit prices (2 of 2)

The first total is corrected to \$5:

\[
\begin{cases}
2a + b = 5 \\
6a + 3b = 15
\end{cases}
\]

Multiply the first equation by \(-3\) and add:

\[
0 = 0.
\]

That statement is always true, but it does not determine \(a\) and \(b\).

In slope-intercept form both equations become

\[
b = -2a + 5.
\]

They are the **same line**. Every point on the line is a solution, so there are **infinitely many solutions**. The second purchase is exactly three times the first in apples, bananas, and cost, so it repeats the same constraint. The system is **consistent** but **dependent**. More information is needed, preferably a purchase with a different apple-to-banana ratio.

### Solutions to systems of equations: consistent vs. inconsistent

- A **consistent** system has at least one solution: two lines that intersect once, or the same line twice.
- An **inconsistent** system has no solution: distinct parallel lines.

For \(x + 2y = 13\) and \(3x - y = -11\):

- First line: intercepts \(\left(0, \frac{13}{2}\right)\) and \((13, 0)\).
- Second line: intercepts \((0, 11)\) and \(\left(-\frac{11}{3}, 0\right)\).

The lines intersect, so the system is **consistent**. You do not need the intersection point just to decide consistency.

### Solutions to systems of equations: dependent vs. independent

In two variables there are three pictures:

| Picture | Solutions | Vocabulary |
| --- | --- | --- |
| Lines intersect once | one solution | consistent and **independent** |
| Same line | infinitely many | consistent and **dependent** |
| Distinct parallel lines | none | **inconsistent** |

For \(4x + 2y = 16\) and \(y = -2x + 8\), rewrite the first equation:

\[
2y = -4x + 16 \implies y = -2x + 8.
\]

Same slope and same intercept: the system is **dependent**.

### Number of solutions to a system of equations

Three lines are graphed:

\[
y = 0.1x + 1, \qquad y = 4x + 10, \qquad y = 4x - 6.
\]

A system with one solution: \(y = 0.1x + 1\) and \(y = 4x + 10\). Another one-solution system is \(y = 0.1x + 1\) and \(y = 4x - 6\).

A system with no solution: \(y = 4x + 10\) and \(y = 4x - 6\). Same slope, different intercepts.

### Number of solutions to a system of equations graphically

Review:

- Different slopes \(\implies\) one solution (consistent and independent).
- Same slope and same intercept \(\implies\) infinitely many solutions (consistent and dependent).
- Same slope and different intercepts \(\implies\) no solution (inconsistent).

**\(10x - 2y = 4\) and \(10x - 2y = 16\).** Slope-intercept form: \(y = 5x - 2\) and \(y = 5x - 8\). No solutions.

**Next system.** The coefficient ratios differ. Slope-intercept forms are \(y = -5x + 10\) and \(y = -4x - 8\). One solution.

**\(2x + y = -3\) twice.** Identical equations: infinitely many solutions.

**\(2x + y = -4\) and \(y = -2x - 4\).** The first equation rewrites as the second. Infinitely many solutions.

### Number of solutions to a system of equations algebraically

Solve and watch what happens when the variables disappear.

**No solution.** \(5x - 9y = 16\) and \(5x - 9y = 36\). Multiply the second equation by \(-1\) to get \(-5x + 9y = -36\). Adding gives \(0 = -20\). No solutions; the lines are parallel.

**Infinitely many solutions.** \(-6x + 4y = 2\) and \(3x - 2y = -1\). Multiply the second equation by 2 and add: \(0 = 0\). Infinitely many solutions; the equations describe the same line. Multiplying the second original equation by \(-2\) recovers the first.

**Yvonne** correctly simplifies a system to \(-5 = 20\). That is never true, so the system has **no solutions**.

**Alba** correctly simplifies to \(5y = -5\), so \(y = -1\). Substituting gives \(x = \frac{4}{5}\). Exactly **one** solution: \(\left(\frac{4}{5}, -1\right)\).

**Levon** correctly simplifies to \(0 = 0\). Infinitely many solutions.

### How many solutions does a system of linear equations have if there are at least two?

For two linear equations in two variables, the graphs are lines. Two lines can miss each other, meet once, or coincide. If a system already has **more than one** solution, the lines must coincide, so there are **infinitely many** solutions.

### Number of solutions to system of equations review

**One solution.**

\[
y = -6x + 8, \qquad 3x + y = -4.
\]

Rewrite: \(y = -6x + 8\) and \(y = -3x - 4\). Different slopes, so the lines intersect once.

**No solution.**

\[
y = -3x + 9, \qquad y = -3x - 7.
\]

Same slope, different intercepts: parallel lines.

**Infinite solutions.**

\[
-6x + 4y = 2, \qquad 3x - 2y = -1.
\]

Multiplying the second equation by \(-2\) produces the first. Same line, infinitely many solutions.

**Practice.**

- \(y = -2x + 4\) and \(7y = -14x + 28\): the second equation simplifies to the first. Infinitely many solutions.
- \(y = 4x - 7\) and \(y = x - 3\): different slopes. Exactly one solution.
- \(y = x + 7\) and \(y = x - 8\): same slope, different intercepts. No solutions.

---

## 6. Systems of equations word problems

The first three age videos use one-variable equations, which Khan Academy places in this lesson as warm-up age problems.

### Age word problem: Imran

In 40 years, Imran will be 11 times as old as he is now. Let \(x\) be his current age:

\[
x + 40 = 11x \implies 10x = 40 \implies x = 4.
\]

Imran is **4** years old. In 40 years he will be 44, and \(44 = 11 \cdot 4\).

### Age word problem: Ben & William

William is 4 times as old as Ben. Twelve years ago, William was 7 times as old as Ben. Let \(b\) be Ben’s current age.

| | Now | 12 years ago |
| --- | --- | --- |
| Ben | \(b\) | \(b - 12\) |
| William | \(4b\) | \(4b - 12\) |

\[
4b - 12 = 7(b - 12) \implies 4b - 12 = 7b - 84 \implies 72 = 3b \implies b = 24.
\]

Ben is **24**. William is 96. Twelve years ago they were 12 and 84, and \(84 = 7 \cdot 12\).

### Age word problem: Arman & Diya

Arman is 18 and Diya is 2. In how many years will Arman be 3 times as old as Diya? Let \(y\) be the number of years:

\[
18 + y = 3(2 + y) \implies 18 + y = 6 + 3y \implies 12 = 2y \implies y = 6.
\]

In **6** years Arman will be 24 and Diya will be 8.

### System of equations word problem: walk & ride

Yochanan walks to the bus stop at 5 km/h, then rides the bus at 60 km/h. Home to school is 35 km, and the trip takes 1.5 hours. Let \(W\) be walking kilometers and \(B\) bus kilometers:

\[
\begin{cases}
W + B = 35 \\
\dfrac{W}{5} + \dfrac{B}{60} = 1.5
\end{cases}
\]

Multiply the second equation by \(-5\):

\[
-W - \frac{B}{12} = -7.5.
\]

Add to the first equation:

\[
\frac{11}{12}B = 27.5 = \frac{55}{2} \implies B = 30.
\]

Then \(W = 5\). He walks **5 km** and rides **30 km**.

### System of equations word problem: no solution

Each machine produces 14 toys and each worker packs 2 toys, leaving 40 toys unpacked. The number of workers is 8 less than 7 times the number of machines. Let \(M\) be machines and \(W\) workers:

\[
\begin{cases}
14M - 2W = 40 \\
W = 7M - 8
\end{cases}
\]

Substitute:

\[
14M - 2(7M - 8) = 40 \implies 14M - 14M + 16 = 40 \implies 16 = 40.
\]

False. There is **no solution**. The given information describes an impossible situation.

### System of equations word problem: infinite solutions

Last year Farmer Jan grew 6 tons of broccoli per acre and 9 tons of spinach per acre, totaling 93 tons. This year he grew 2 tons of broccoli per acre and 3 tons of spinach per acre, totaling 31 tons. Let \(B\) and \(S\) be acres of broccoli and spinach:

\[
\begin{cases}
6B + 9S = 93 \\
2B + 3S = 31
\end{cases}
\]

Multiply the second equation by \(-3\) and add: \(0 = 0\). Infinitely many solutions. This year’s equation is exactly one-third of last year’s, so the second statement does not add new information. There is **not enough information** to find unique acreages.

### Systems of equations with elimination: TV & DVD

The weight of 3 televisions and 5 DVD players is 62.5 pounds. The weight of 3 televisions and 2 DVD players is 52 pounds. Let \(t\) and \(d\) be the weights:

\[
\begin{cases}
3t + 5d = 62.5 \\
3t + 2d = 52
\end{cases}
\]

Multiply the second equation by \(-1\) and add:

\[
3d = 10.5 \implies d = 3.5.
\]

Then \(3t + 5(3.5) = 62.5 \implies 3t + 17.5 = 62.5 \implies 3t = 45 \implies t = 15\).

A DVD player weighs **3.5 pounds** and a television weighs **15 pounds**.

### Systems of equations with elimination: apples and oranges

The person ahead buys 5 apples and 4 oranges for \$10. You buy 5 apples and 5 oranges for \$11. Let \(x\) be the apple price and \(y\) the orange price:

\[
\begin{cases}
5x + 4y = 10 \\
5x + 5y = 11
\end{cases}
\]

The coefficient ratios differ, so a unique solution is possible. Multiply the second equation by \(-1\) and add:

\[
-y = -1 \implies y = 1.
\]

Then \(5x + 4 = 10 \implies 5x = 6 \implies x = \frac{6}{5} = 1.20\).

An orange costs **\$1** and an apple costs **\$1.20**.

### Systems of equations with substitution: coins

Zoey’s piggy bank holds only nickels and quarters: **16 coins** worth **\$2.00**. Let \(n\) be nickels and \(q\) quarters:

\[
\begin{cases}
n + q = 16 \\
0.05n + 0.25q = 2
\end{cases}
\]

From the first equation, \(q = 16 - n\). Substitute:

\[
0.05n + 0.25(16 - n) = 2 \implies 0.05n + 4 - 0.25n = 2 \implies -0.20n = -2 \implies n = 10.
\]

Then \(q = 6\). Zoey deposited **10 nickels** and **6 quarters**. Check: 16 coins, and \(0.50 + 1.50 = 2.00\).

### Systems of equations with elimination: coffee and croissants

A local buys 1 coffee and 1 croissant for 5.30 euro. Two coffees and two croissants cost 14 euro. Let \(x\) be the coffee price and \(y\) the croissant price:

\[
\begin{cases}
x + y = 5.30 \\
2x + 2y = 14
\end{cases}
\]

If the local’s purchase is doubled, it should cost 10.60 euro, but the second purchase cost 14 euro. Multiply the first equation by 2: \(2x + 2y = 10.60\). Subtract from the second equation: \(0 = 3.40\). **No solution.** The two customers were charged different rates.

### Systems of equations: FAQ

- A **system of equations** is two or more equations that use the same variables. A solution is a set of values that makes every equation true at the same time.
- Real-world uses include finding how many adult and child tickets were sold at a movie theater, mixtures of solutions, distances and speeds of moving objects, and costs and quantities of different items.
- **Substitution** isolates a variable and replaces it in the other equation. **Elimination** adds or subtracts equations to cancel a variable.
- A linear system can have **no solution**, **one solution**, or **infinitely many solutions**. Graphing, substitution, or elimination can reveal which case you have.

