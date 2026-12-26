# Unit 10: Absolute value & piecewise functions

These notes follow the Khan Academy Algebra 1 unit [Absolute value & piecewise functions](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:absolute-value-piecewise-functions). Each section matches a Learn video or article, and the worked examples are the ones used in those lessons.

Khan Academy’s unit description: the graph of \(y = |x|\) is a V shape. This unit covers shifting, scaling, and reflecting that graph, then piecewise functions, including evaluating them, graphing them, and finding domain and range.

---

## 1. Graphs of absolute value functions

### Shifting absolute value graphs

The graph of \(y = |x|\) is a V with vertex at the origin. For \(x = -2, -1, 0, 1\), the outputs are \(2, 1, 0, 1\).

**Shift 3 to the right.** The vertex moves from \(x = 0\) to \(x = 3\). At the vertex, the expression inside the absolute value must be \(0\), because that is where the inside switches from negative to positive. So the equation is

\[
y = |x - 3|.
\]

Check:

- \(x = 3\): \(|3 - 3| = 0\)
- \(x = 4\): \(|4 - 3| = 1\)
- \(x = 2\): \(|2 - 3| = |-1| = 1\)

Shifting right looks like increasing \(x\), but the equation replaces \(x\) with \(x\) minus the shift. Trying numbers makes that easier to see than memorizing the rule.

**Then shift 4 up.** After the right shift, the vertex is at \((3, 0)\). Shifting up 4 moves it to \((3, 4)\). Adding a constant moves the graph vertically, so the equation is

\[
y = |x - 3| + 4.
\]

Shifting down 4 would subtract 4 instead.

### Scaling & reflecting absolute value functions: equation

The graph of \(y = |x|\) is reflected across the \(x\)-axis and then scaled vertically by a factor of 7. What is the equation of the new graph?

For \(x \ge 0\), \(y = |x|\) has slope 1. For \(x < 0\), taking the absolute value flips the sign, so the left side has slope \(-1\).

Reflecting across the \(x\)-axis replaces every output with its negative:

\[
y = -|x|.
\]

Scaling vertically by 7 multiplies every output by 7:

\[
y = -7|x|.
\]

The negative sign flips the V over the \(x\)-axis. The 7 stretches it vertically. If the scale factor had absolute value less than 1, the graph would be shorter and look wider.

### Scaling & reflecting absolute value functions: graph

\(f(x) = |x|\) is shown in blue. \(g(x)\) is a stretched or compressed version of \(f\), and it is also flipped over the \(x\)-axis. What is the equation of \(g\)?

Flip \(f\) first:

\[
y = -|x|.
\]

On that flipped graph, \(x = 1\) gives \(-1\). On \(g\), \(x = 1\) gives \(-4\). So \(g\) is 4 times as large. The same comparison works for negative inputs: at \(x = -1\), the flipped graph gives \(-1\) and \(g\) gives \(-4\).

\[
g(x) = -4|x|.
\]

The other order works too. Unflip \(g\): that graph is \(y = 4|x|\). Then flip it over the \(x\)-axis to get \(g(x) = -4|x|\).

### Graphing absolute value functions

Graph

\[
f(x) = 2|x + 3| + 2,
\]

starting from the graph of \(y = |x|\).

1. **Shift left 3.** Replacing \(x\) with \(x + 3\) is the same as \(y = |x - (-3)|\), so the graph shifts 3 to the left. The vertex moves to \(x = -3\). For \(x < -3\), \(x + 3\) is negative, so the left side slopes down. For \(x > -3\), \(x + 3\) is positive, so the right side slopes up. This is true for any function: replacing \(x\) with \(x + 3\) shifts the graph 3 to the left.

2. **Stretch vertically by 2.** Graph \(y = 2|x + 3|\). To the right of the vertex the slope becomes 2. To the left it becomes \(-2\).

3. **Shift up 2.** Add 2 to every output of the stretched graph. The final graph is \(y = 2|x + 3| + 2\).

The three transformations can be done in other orders: shift up 2, then stretch by 2, then shift left 3; or stretch by 2, shift up 2, then shift left 3.

### Absolute value graphs review

The general form is

\[
f(x) = a|x - h| + k.
\]

- \(a\) controls the vertical stretch and whether the graph opens up or down.
- \(h\) is the horizontal shift. The vertex is at \(x = h\).
- \(k\) is the vertical shift. The vertex is at \(y = k\).

So the vertex is \((h, k)\).

Examples of the parent graph and simple transformations:

- \(y = |x|\)
- \(y = 3|x|\)
- \(y = -|x|\)
- \(y = |x + 3| - 2\)

**Example 1.** Graph \(f(x) = |x - 1| + 5\).

Compare with \(a|x - h| + k\): \(a = 1\), \(h = 1\), \(k = 5\). The graph opens upward with slope 1 to the right of the vertex. The vertex is shifted 1 to the right and 5 up, so it is at \((1, 5)\).

**Example 2.** Graph \(f(x) = -2|x| + 4\).

Here \(a = -2\), \(h = 0\), \(k = 4\). The graph opens downward with slope \(-2\) to the right of the vertex. The vertex is shifted 4 up from the origin, so it is at \((0, 4)\).

---

## 2. Piecewise functions

### Introduction to piecewise functions

A function can be defined piece by piece over different intervals. That is a **piecewise** definition.

The graph in the video is constant on each piece and jumps between pieces. Such a graph is often called a **step function**.

Read the graph from left to right:

- From just after \(x = -9\) through \(x = -5\), the output is \(-9\). The left endpoint is an open circle, so \(x = -9\) is not included. The right endpoint is filled, so \(x = -5\) is included.
- From just after \(x = -5\) through \(x = -1\), the output is \(6\).
- From just after \(x = -1\) through \(x = 9\), the output is \(-7\).

The piecewise definition is

\[
f(x) =
\begin{cases}
-9 & \text{if } -9 < x \le -5 \\
6 & \text{if } -5 < x \le -1 \\
-7 & \text{if } -1 < x \le 9.
\end{cases}
\]

At \(x = -5\), only the first piece applies. If both the first and second pieces included \(x = -5\), the function would assign two outputs to one input, which a function cannot do. Each input must belong to exactly one piece, or else overlapping pieces must give the same output.

### Worked example: evaluating piecewise functions

**Example 1.**

\[
f(t) =
\begin{cases}
t^2 - 5t & \text{if } t \le -10 \\
\text{(another rule)} & \text{if } -10 < t < -2 \\
\text{(another rule)} & \text{if } t \ge -2.
\end{cases}
\]

Find \(f(-10)\). Because \(-10 \le -10\), use the first piece:

\[
f(-10) = (-10)^2 - 5(-10) = 100 - (-50) = 150.
\]

Square the whole number \(-10\), so \((-10)^2 = 100\).

**Example 2.**

\[
h(x) =
\begin{cases}
x^3 & \text{if } x \in (-\infty, 0] \\
\text{(another rule)} & \text{if } x \text{ is in a later interval} \\
\text{(another rule)} & \text{if } x \text{ is in a later interval}.
\end{cases}
\]

The symbol \(\in\) means “is a member of.” The interval \((-\infty, 0]\) is the same as \(x \le 0\).

Find \(h(-3)\). Because \(-3 \le 0\), use the first piece:

\[
h(-3) = (-3)^3 = -27.
\]

If the input were \(3\), or \(30\), a later piece would be used.

**Example 3.** The graph of a step function \(g(x)\) starts at \(x = -9\) with output \(3\), then jumps up, then jumps down. Match each expression with its value.

- \(g(-3.0001) = 3\). That input is still on the first constant piece.
- \(g(3.99999) = 7\). That input is just left of \(4\), on the higher piece.
- \(g(4.00001) = -3\). At \(x = 4\) the filled circle is on the upper piece, so \(g(4) = 7\). As soon as \(x\) is even slightly larger than \(4\), the graph drops to \(-3\).
- \(g(9)\) is **undefined**. The graph has an open circle at \(x = 9\), and no other piece fills that input.

An open circle means the endpoint is not included. A filled circle means it is included.

### Worked example: graphing piecewise functions

Graph

\[
f(x) =
\begin{cases}
-0.125x + 4.75 & \text{if } -10 \le x < -2 \\
x + 7 & \text{if } -2 \le x < -1 \\
-\dfrac{12}{11}x + \dfrac{54}{11} & \text{if } -1 \le x \le 10.
\end{cases}
\]

Each piece is a line, so plot the endpoints of each interval and connect them. Use a filled circle when the endpoint is included and an open circle when it is not.

**First piece:** \(-10 \le x < -2\).

\[
\begin{align*}
x = -10 &\implies -0.125(-10) + 4.75 = 1.25 + 4.75 = 6, \\
x = -2 &\implies -0.125(-2) + 4.75 = 0.25 + 4.75 = 5.
\end{align*}
\]

Plot \((-10, 6)\) with a filled circle and \((-2, 5)\) with an open circle, then draw the line.

**Second piece:** \(-2 \le x < -1\).

\[
\begin{align*}
x = -2 &\implies -2 + 7 = 5, \\
x = -1 &\implies -1 + 7 = 6.
\end{align*}
\]

The point \((-2, 5)\) is included, so the open circle from the first piece is filled by this piece. The point \((-1, 6)\) is not included in this piece.

**Third piece:** \(-1 \le x \le 10\).

\[
\begin{align*}
x = -1 &\implies -\dfrac{12}{11}(-1) + \dfrac{54}{11} = \dfrac{12}{11} + \dfrac{54}{11} = \dfrac{66}{11} = 6, \\
x = 10 &\implies -\dfrac{12}{11}(10) + \dfrac{54}{11} = -\dfrac{120}{11} + \dfrac{54}{11} = -\dfrac{66}{11} = -6.
\end{align*}
\]

The point \((-1, 6)\) is included, so this piece fills the open circle left by the second piece. This particular graph has no jumps, even though a piecewise graph can jump.

### Worked example: domain & range of a step function

The domain is the set of inputs for which the function is defined. The range is the set of outputs the function can produce.

The function in the video is

\[
f(x) =
\begin{cases}
1 & \text{if } 0 < x \le 2 \\
5 & \text{if } 2 < x < 6 \\
-7 & \text{if } 6 \le x \le 11.
\end{cases}
\]

For \(x \le 0\), or for \(x > 11\), none of the pieces apply, so the function is undefined.

- At \(x = 2\), the first piece applies.
- Just after \(x = 2\), the second piece applies.
- At \(x = 6\), the third piece applies.
- At \(x = 11\), the third piece still applies.

**Domain:** all real \(x\) such that

\[
0 < x \le 11.
\]

**Range:** the function can output only \(1\), \(5\), or \(-7\):

\[
f(x) \in \{1, 5, -7\}.
\]

In words, \(f(x)\) equals \(1\), \(5\), or \(-7\).

### Worked example: domain & range of piecewise linear functions

\[
g(x) =
\begin{cases}
x + 7 & \text{if } -6 < x \le -3 \\
1 - x & \text{if } -3 < x < 4 \\
2x - 11 & \text{if } 4 \le x \le 6.
\end{cases}
\]

**Domain.** If \(x \le -6\), or if \(x > 6\), none of the pieces apply.

- Up to and including \(x = -3\), the first piece applies.
- Just after \(x = -3\), up to but not including \(x = 4\), the second piece applies.
- From \(x = 4\) through \(x = 6\), the third piece applies.

So \(x\) is a real number such that

\[
-6 < x \le 6.
\]

**Range.** Track the outputs of each piece.

First piece, \(g(x) = x + 7\):

- As \(x\) approaches \(-6\) from the right, \(g(x)\) approaches \(1\) but never equals \(1\), because \(x = -6\) is not included. So \(g(x) > 1\).
- At \(x = -3\), \(g(-3) = 4\), and that input is included. So this piece produces \(1 < g(x) \le 4\).

Second piece, \(g(x) = 1 - x\):

- This piece decreases, so the smallest outputs happen as \(x\) approaches \(4\). If \(x\) were \(4\), \(1 - 4 = -3\). Because \(x = 4\) is not included, \(g(x) > -3\).
- As \(x\) approaches \(-3\) from the right, \(1 - (-3) = 4\). Because \(x = -3\) is not included, \(g(x) < 4\).
- So this piece produces \(-3 < g(x) < 4\).

Third piece, \(g(x) = 2x - 11\):

- At \(x = 4\), \(g(4) = 8 - 11 = -3\).
- At \(x = 6\), \(g(6) = 12 - 11 = 1\).
- So this piece produces \(-3 \le g(x) \le 1\).

Putting the pieces together, \(g(x)\) can get as low as \(-3\), and \(-3\) is reached. It can get as high as \(4\), and \(4\) is reached. There are no gaps in between. So \(g(x)\) is a real number such that

\[
-3 \le g(x) \le 4.
\]

### Absolute value & piecewise functions: FAQ

**What is absolute value?** Absolute value outputs the distance of an input from \(0\) on the number line. It is written with vertical bars, as in \(|x|\).

**What do graphs of absolute value functions look like?** The graph of \(y = |x|\) is a V with vertex at the origin. Shifting or otherwise modifying the function changes the graph, but the V shape remains.

**What are piecewise functions?** They are defined by separate pieces on different intervals. Example:

\[
f(x) =
\begin{cases}
2x & \text{if } x \le 0 \\
3x + 1 & \text{if } x > 0.
\end{cases}
\]

For inputs less than or equal to \(0\), multiply by \(2\). For inputs greater than \(0\), multiply by \(3\) and add \(1\).

**What do graphs of piecewise functions look like?** The graph depends on the pieces. A common feature is that the graph can look broken where the definition changes. For the example above, the two pieces are lines. The left piece passes through the origin. The right piece approaches \(1\) as \(x\) approaches \(0\) from the right, so the graph jumps at \(x = 0\).

**Where are these used?** Absolute value is useful for distances and magnitudes. Piecewise functions model situations where different rules apply in different cases.
