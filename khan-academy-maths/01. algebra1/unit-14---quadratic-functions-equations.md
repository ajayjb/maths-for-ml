# Unit 14: Quadratic functions & equations

These notes follow the Khan Academy Algebra 1 unit [Quadratic functions & equations](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:quadratic-functions-equations). Each section matches a Learn video or article, and the worked examples are the ones used in those lessons.

Khan Academy’s unit description: we’ve seen linear and exponential functions, and now we’re ready for quadratic functions. We’ll explore how these functions and the parabolas they produce can be used to solve real-world problems.

---

## 1. Intro to parabolas

### Parabolas intro

A **parabola** is the U-shaped graph of a quadratic function. One explanation of the name connects Greek *para* (“beside”) with *bola* (as in ballistics): the path of a thrown object is approximately a parabola.

A parabola can **open upward** (a right-side-up U) or **open downward** (an upside-down U).

The **vertex** is the maximum or minimum point. On an upward-opening parabola the vertex is the minimum. On a downward-opening parabola the vertex is the maximum.

The **axis of symmetry** is the vertical line through the vertex. Folding the parabola over that line makes the two sides meet.

Three hand-drawn parabolas in the video:

- A yellow upward-opening parabola has vertex about \((3.5, -3.5)\), axis of symmetry \(x = 3.5\), \(y\)-intercept \((0, 3)\), and \(x\)-intercepts \((1, 0)\) and \((6, 0)\). Each intercept is \(2.5\) units from the axis of symmetry.
- A pink upward-opening parabola has axis of symmetry \(x = -1\). Its lowest point sits above the \(x\)-axis, so it has no \(x\)-intercepts on the visible graph. Its \(y\)-intercept is off the screen.
- A green downward-opening parabola has axis of symmetry \(x = -6\) and \(x\)-intercepts \((-7, 0)\) and \((-5, 0)\). The vertex’s \(x\)-coordinate is halfway between those intercepts.

The simplest parabola is \(y = x^2\). A more general quadratic is \(y = 2x^2 - 5x + 7\). Quadratic equations involve a second-degree term, and their graphs are parabolas.

### Interpreting a parabola in context

Adam flies a remote-controlled drone off a platform. The function \(f\) models the drone’s height above the ground, in meters, \(t\) seconds after takeoff.

- At \(t = 0\) the drone is still at the platform height, \(60\) meters. That point is the height of the platform.
- The drone rises to a maximum height of \(80\) meters at \(t = 10\) seconds. That point is the vertex.
- The drone lands when the height is \(0\), at \(t = 30\) seconds.

The graph also crosses height \(0\) at \(t = -10\). That time is before takeoff, so it is outside the model. Restrict the domain to nonnegative time.

### Interpret a quadratic graph

Katie throws a ball for her dog. The function \(f\) models the ball’s height, in meters, \(t\) seconds after the throw.

At \(t = 0\) the height is a couple of meters. The ball rises until a little under \(2.5\) seconds, then falls, and reaches the ground close to \(5\) seconds.

True statements:

- At its highest point, the ball was about \(31\) meters above the ground.
- The ball reached its highest point about \(2.5\) seconds after Katie threw it. The peak looks closer to \(2.45\) seconds, so “about \(2.5\)” is acceptable.

False statements:

- Katie threw the ball from a height of \(5\) meters. The \(y\)-intercept looks like about \(1.5\) or \(2\) meters.
- The ball was in the air for about \(2.5\) seconds. It went up for about \(2.5\) seconds and came down for roughly another \(2.5\) seconds, so it was in the air for almost \(5\) seconds.

---

## 2. Solving and graphing with factored form

### Zero product property

If a product equals zero, at least one factor equals zero. If \(A \cdot B = 0\), then \(A = 0\), or \(B = 0\), or both.

Solve \((2x - 1)(x + 4) = 0\):

\[
2x - 1 = 0 \quad\text{or}\quad x + 4 = 0,
\]

so \(x = \dfrac{1}{2}\) or \(x = -4\).

Check: when \(x = \dfrac{1}{2}\), the first factor is \(0\). When \(x = -4\), the second factor is \(0\).

The **zeros** of a function are the inputs that make the output \(0\). For \(f(x) = (x - 5)(5x + 2)\),

\[
x - 5 = 0 \quad\text{or}\quad 5x + 2 = 0,
\]

so the zeros are \(x = 5\) and \(x = -\dfrac{2}{5}\). Then \(f(5) = 0 \cdot 27 = 0\), and \(f\left(-\dfrac{2}{5}\right)\) has a second factor of \(0\).

### Graphing quadratics in factored form

Graph \(y = \dfrac{1}{2}(x - 6)(x + 2)\). Multiplying out gives a quadratic, so the graph is a parabola.

Set \(y = 0\):

\[
\dfrac{1}{2}(x - 6)(x + 2) = 0.
\]

The factor \(\dfrac{1}{2}\) is never zero, so \(x - 6 = 0\) or \(x + 2 = 0\). The \(x\)-intercepts are \(x = 6\) and \(x = -2\).

The axis of symmetry is halfway between the intercepts:

\[
\frac{-2 + 6}{2} = 2.
\]

Substitute \(x = 2\):

\[
y = \dfrac{1}{2}(2 - 6)(2 + 2) = \dfrac{1}{2}(-4)(4) = -8.
\]

The vertex is \((2, -8)\). The parabola opens upward and is symmetric about \(x = 2\).

### Quadratic word problems (factored form)

A rocket is launched from a platform. Its height in meters, \(x\) seconds after launch, is

\[
h(x) = -4(x + 2)(x - 18).
\]

At launch, \(x = 0\):

\[
h(0) = -4(2)(-18) = 144.
\]

The launch height is \(144\) meters.

The rocket hits the ground when \(h(x) = 0\):

\[
x + 2 = 0 \quad\text{or}\quad x - 18 = 0,
\]

so \(x = -2\) or \(x = 18\). Time after launch is nonnegative, so the rocket hits the ground \(18\) seconds after launch.

The maximum height occurs halfway between the zeros \(-2\) and \(18\):

\[
\frac{-2 + 18}{2} = 8.
\]

The rocket reaches maximum height \(8\) seconds after launch:

\[
h(8) = -4(10)(-10) = 400.
\]

The maximum height is \(400\) meters.

---

## 3. Solving by taking the square root

### Solving quadratics by taking square roots

Solve \(2x^2 + 3 = 75\).

\[
2x^2 = 72, \qquad x^2 = 36, \qquad x = \pm 6.
\]

Both \(6^2 = 36\) and \((-6)^2 = 36\). Check: \(2(6)^2 + 3 = 75\) and \(2(-6)^2 + 3 = 75\).

### Solving quadratics by taking square roots (article)

If \(x^2 = 36\), then \(x = \pm 6\).

If \((x - 2)^2 = 49\), then \(x - 2 = \pm 7\), so \(x = 9\) or \(x = -5\). Expanding shows this is still quadratic: \((x - 2)^2 = x^2 - 4x + 4\).

The article also solves \(2x^2 + 3 = 131\):

\[
2x^2 = 128, \qquad x^2 = 64, \qquad x = \pm 8.
\]

Practice:

- \(x^2 = 16\) gives \(x = \pm 4\).
- \(x^2 = 81\) gives \(x = \pm 9\).
- \(x^2 = 5\) gives \(x = \pm \sqrt{5}\).
- \((x + 3)^2 = 25\) gives \(x = 2\) or \(x = -8\).

### Solving quadratics by taking square roots examples

Solve \((x + 3)^2 - 4 = 0\):

\[
(x + 3)^2 = 4, \qquad x + 3 = \pm 2,
\]

so \(x = -1\) or \(x = -5\).

The graph of \(f(x) = (x - 2)^2 - 9\) intersects the \(x\)-axis where \(f(x) = 0\):

\[
(x - 2)^2 = 9, \qquad x - 2 = \pm 3,
\]

so \(x = 5\) or \(x = -1\). The intercepts are \((5, 0)\) and \((-1, 0)\).

### Quadratics by taking square roots: strategy

Meredith solves \(2(x + 4)^2 = 242\). She correctly divides by \(2\) and gets \((x + 4)^2 = 121\). Then she takes only the positive square root and writes \(x + 4 = 11\), so she finds only \(x = 7\).

If something squared equals \(121\), that something can be \(11\) or \(-11\). The correct equation is \(x + 4 = \pm 11\), so the solutions are \(x = 7\) and \(x = -15\). The error is in the square-root step.

### Solving quadratics by taking square roots: with steps

Solve \(3(x + 6)^2 = 75\). The steps, in order:

1. Divide both sides by \(3\): \((x + 6)^2 = 25\).
2. Take the square root of both sides: \(x + 6 = \pm 5\).
3. Subtract \(6\) from both sides: \(x = -1\) or \(x = -11\).

Check: \((-1 + 6)^2 = 25\) and \((-11 + 6)^2 = 25\), and \(3 \cdot 25 = 75\).

### Solving simple quadratics review

Example: \(3x^2 - 7 = 5\).

\[
3x^2 = 12, \qquad x^2 = 4, \qquad x = \pm 2.
\]

Example: \((x - 3)^2 - 81 = 0\).

\[
(x - 3)^2 = 81, \qquad x - 3 = \pm 9,
\]

so \(x = 12\) or \(x = -6\).

Practice: \((x + 1)^2 - 36 = 0\) gives \(x = 5\) or \(x = -7\).

---

## 4. Vertex form

### Vertex form introduction

The video shows the same quadratic in standard form, factored form, and vertex form, without writing those three equations. Vertex form makes the vertex easy to read.

For \(y = 3(x + 2)^2 - 27\), the squared term is never negative and is multiplied by a positive number, so it only adds to \(-27\). The minimum occurs when \(x + 2 = 0\), so \(x = -2\) and \(y = -27\). The vertex is \((-2, -27)\).

For \(y = -2(x - 5)^2 + 10\), the squared term is nonnegative and is multiplied by \(-2\), so it only subtracts from \(10\). The maximum occurs when \(x - 5 = 0\), so \(x = 5\) and \(y = 10\). The vertex is \((5, 10)\), and the parabola opens downward.

For \(y = -\pi(x - 2.8)^2 + 7.1\), the vertex is \((2.8, 7.1)\).

### Graphing quadratics: vertex form

Graph \(y = -2(x - 2)^2 + 5\).

The term \(-2(x - 2)^2\) is never positive, so the maximum value of \(y\) is \(5\). That happens when \(x - 2 = 0\), so the vertex is \((2, 5)\).

Three points determine a parabola. Use \(x = 1\) and \(x = 3\):

\[
\begin{align*}
x = 1 &\implies y = -2(-1)^2 + 5 = 3, \\
x = 3 &\implies y = -2(1)^2 + 5 = 3.
\end{align*}
\]

Plot \((1, 3)\), \((2, 5)\), and \((3, 3)\).

### Quadratic word problems (vertex form)

An object is launched from a platform. Its height in meters, \(x\) seconds after launch, is

\[
h(x) = -5(x - 4)^2 + 180.
\]

The leading coefficient is negative, so the parabola opens downward.

The platform height is the height at launch:

\[
h(0) = -5(-4)^2 + 180 = -80 + 180 = 100.
\]

The platform is \(100\) meters tall.

The maximum height is the vertex. The term \(-5(x - 4)^2\) is zero when \(x = 4\), and then \(h(4) = 180\). The object reaches \(180\) meters, \(4\) seconds after launch.

The object hits the ground when \(h(x) = 0\):

\[
-5(x - 4)^2 + 180 = 0, \qquad (x - 4)^2 = 36, \qquad x - 4 = \pm 6.
\]

So \(x = 10\) or \(x = -2\). The landing time is \(10\) seconds after launch.

---

## 5. Solving quadratics by factoring

### Solving quadratics by factoring

Solve \(s^2 - 2s - 35 = 0\). Find two numbers whose sum is \(-2\) and whose product is \(-35\): \(5\) and \(-7\).

By grouping:

\[
s^2 + 5s - 7s - 35 = s(s + 5) - 7(s + 5) = (s + 5)(s - 7) = 0.
\]

The shortcut for leading coefficient \(1\) is the same factorization. Then

\[
s + 5 = 0 \quad\text{or}\quad s - 7 = 0,
\]

so \(s = -5\) or \(s = 7\).

Check: \((-5)^2 - 2(-5) - 35 = 0\) and \(7^2 - 2(7) - 35 = 0\).

### Solving quadratics by factoring (article)

If \((x - 1)(x + 3) = 0\), then \(x = 1\) or \(x = -3\).

Practice: \((x + 5)(x + 7) = 0\) gives \(x = -5\) or \(x = -7\).

To solve a quadratic that is not already factored, set one side equal to \(0\), factor, and use the zero product property.

- \(x^2 - 3x - 10 = 0\) factors as \((x + 2)(x - 5) = 0\).
- \(x^2 + 5x = 0\) factors as \(x(x + 5) = 0\).
- \(x^2 - 11x + 28 = 0\) factors as \((x - 4)(x - 7) = 0\).
- \(3x^2 + 11x - 4 = 0\) factors as \((3x - 1)(x + 4) = 0\).
- \(x^2 + 2x = 40 - x\) becomes \(x^2 + 3x - 40 = 0\), then \((x + 8)(x - 5) = 0\).
- \(2x^2 - 12x + 18 = 0\) becomes \(x^2 - 6x + 9 = 0\), then \((x - 3)^2 = 0\), so \(x = 3\).

### Solving quadratics by factoring: leading coefficient \(\neq 1\)

Solve \(6x^2 - 120x + 600 = 0\). Every term is divisible by \(6\):

\[
x^2 - 20x + 100 = 0.
\]

Two numbers that multiply to \(100\) and add to \(-20\) are \(-10\) and \(-10\):

\[
(x - 10)^2 = 0,
\]

so the only solution is \(x = 10\).

### Solving quadratics using structure

Solve \((2x - 3)^2 = 4x - 6\). The right side is \(2(2x - 3)\). Let \(p = 2x - 3\). Then

\[
p^2 = 2p, \qquad p^2 - 2p = 0, \qquad p(p - 2) = 0,
\]

so \(p = 0\) or \(p = 2\).

\[
2x - 3 = 0 \implies x = \dfrac{3}{2}, \qquad 2x - 3 = 2 \implies x = \dfrac{5}{2}.
\]

Expanding first would work, but using the repeated expression \(2x - 3\) is shorter.

### Quadratic equations word problem: triangle dimensions

The height of a triangle is \(4\) inches less than the base. The area is \(30\) square inches. Area is \(\dfrac{1}{2} \cdot \text{base} \cdot \text{height}\).

Let the base be \(b\). Then the height is \(b - 4\), and

\[
30 = \dfrac{1}{2} b(b - 4).
\]

Multiply by \(2\):

\[
60 = b^2 - 4b, \qquad b^2 - 4b - 60 = 0.
\]

Two numbers that add to \(-4\) and multiply to \(-60\) are \(6\) and \(-10\):

\[
(b + 6)(b - 10) = 0,
\]

so \(b = -6\) or \(b = 10\). A length cannot be negative, so the base is \(10\) inches and the height is \(6\) inches. Check: \(\dfrac{1}{2} \cdot 10 \cdot 6 = 30\).

### Quadratic equations word problem: box dimensions

A box has volume \(405\) cubic units, length \(x\), width \(x + 4\), and height \(9\):

\[
9x(x + 4) = 405, \qquad 9x^2 + 36x - 405 = 0.
\]

Divide by \(9\):

\[
x^2 + 4x - 45 = 0, \qquad (x + 9)(x - 5) = 0.
\]

So \(x = -9\) or \(x = 5\). Negative dimensions are not usable. If \(x = 5\), the length is \(5\), the width is \(9\), and the height is \(9\). Check: \(9 \cdot 5 \cdot 9 = 405\).

### Solving quadratics by factoring review

- \(2x^2 - 3x - 20 = x^2 + 34\) becomes \(x^2 - 3x - 54 = 0\), then \((x + 6)(x - 9) = 0\), so \(x = -6\) or \(x = 9\).
- \(3x^2 + 33x + 30 = 0\) becomes \(x^2 + 11x + 10 = 0\), then \((x + 1)(x + 10) = 0\), so \(x = -1\) or \(x = -10\).
- \(3x^2 - 9x - 20 = x^2 + 5x + 16\) becomes \(x^2 - 7x - 18 = 0\), then \((x + 2)(x - 9) = 0\), so \(x = -2\) or \(x = 9\).

Practice: \(x^2 + 14x + 49 = 0\) factors as \((x + 7)^2 = 0\), so \(x = -7\).

---

## 6. The quadratic formula

### The quadratic formula

For \(ax^2 + bx + c = 0\), with \(a \neq 0\),

\[
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}.
\]

The formula comes from completing the square.

Solve \(x^2 + 4x - 21 = 0\). Here \(a = 1\), \(b = 4\), \(c = -21\):

\[
x = \frac{-4 \pm \sqrt{16 - 4(1)(-21)}}{2} = \frac{-4 \pm \sqrt{100}}{2} = \frac{-4 \pm 10}{2},
\]

so \(x = 3\) or \(x = -7\). Factoring gives the same solutions: \((x + 7)(x - 3) = 0\).

Solve \(3x^2 + 6x = -10\). First write \(3x^2 + 6x + 10 = 0\). Then \(a = 3\), \(b = 6\), \(c = 10\):

\[
x = \frac{-6 \pm \sqrt{36 - 120}}{6} = \frac{-6 \pm \sqrt{-84}}{6}.
\]

The number under the square root is negative, so there are no real solutions. The graph of \(y = 3x^2 + 6x + 10\) opens upward and never crosses the \(x\)-axis.

Solve \(-3x^2 + 12x + 1 = 0\). Here \(a = -3\), \(b = 12\), \(c = 1\):

\[
x = \frac{-12 \pm \sqrt{144 - 4(-3)(1)}}{-6} = \frac{-12 \pm \sqrt{156}}{-6}.
\]

Since \(156 = 4 \cdot 39\), \(\sqrt{156} = 2\sqrt{39}\), and the solutions simplify to

\[
x = 2 \pm \frac{\sqrt{39}}{3}.
\]

The graph of \(y = -3x^2 + 12x + 1\) opens downward and crosses the \(x\)-axis at those two values: one a little more than \(4\), and one a little less than \(0\).

### Understanding the quadratic formula

The article uses the same first example, \(x^2 + 4x - 21 = 0\), and gets \(x = 3\) or \(x = -7\).

The solutions of a quadratic equation are the \(x\)-intercepts of the related graph. For \(x^2 + 3x - 4 = 0\), the intercepts are \(x = -4\) and \(x = 1\).

The second worked example is \(3x^2 + 6x = -10\), which has discriminant \(-84\) and no real solutions.

### Worked example: quadratic formula (example 2)

Solve \(-x^2 + 8x = 1\). Subtract \(1\): \(-x^2 + 8x - 1 = 0\). Then \(a = -1\), \(b = 8\), \(c = -1\):

\[
x = \frac{-8 \pm \sqrt{64 - 4(-1)(-1)}}{-2} = \frac{-8 \pm \sqrt{60}}{-2}.
\]

Since \(\sqrt{60} = 2\sqrt{15}\),

\[
x = 4 \pm \sqrt{15}.
\]

### Worked example: quadratic formula (negative coefficients)

Solve \(-3x^2 + 10x - 3 = 0\). Here \(a = -3\), \(b = 10\), \(c = -3\):

\[
x = \frac{-10 \pm \sqrt{100 - 4(-3)(-3)}}{-6} = \frac{-10 \pm \sqrt{64}}{-6} = \frac{-10 \pm 8}{-6}.
\]

So \(x = \dfrac{1}{3}\) or \(x = 3\).

Multiplying the original equation by \(-1\) gives \(3x^2 - 10x + 3 = 0\). The formula then gives the same two solutions.

### Using the quadratic formula: number of solutions

The expression \(b^2 - 4ac\) is the **discriminant**.

- If the discriminant is positive, there are two real solutions.
- If the discriminant is zero, there is one real solution, \(x = -\dfrac{b}{2a}\).
- If the discriminant is negative, there is no real solution.

For \(x^2 + 14x + 49 = 0\),

\[
14^2 - 4(1)(49) = 196 - 196 = 0.
\]

There is one solution:

\[
x = \frac{-14}{2} = -7.
\]

The equation also factors as \((x + 7)^2 = 0\).

### Quadratic formula review

Solve \(0 = -7q^2 + 2q + 9\). Here \(a = -7\), \(b = 2\), \(c = 9\):

\[
q = \frac{-2 \pm \sqrt{4 + 252}}{-14} = \frac{-2 \pm 16}{-14},
\]

so \(q = -1\) or \(q = \dfrac{9}{7}\).

Practice: \(-4 + x + 7x^2 = 0\) is \(7x^2 + x - 4 = 0\), so

\[
x = \frac{-1 \pm \sqrt{113}}{14}.
\]

### Discriminant review

The discriminant is the part of the quadratic formula under the square root, \(b^2 - 4ac\).

- A positive discriminant means two distinct real solutions.
- A discriminant of zero means one repeated real solution.
- A negative discriminant means no real solutions.

Example: \(6x^2 + 10x - 1 = 0\). Then \(a = 6\), \(b = 10\), \(c = -1\), and

\[
10^2 - 4(6)(-1) = 100 + 24 = 124.
\]

The discriminant is positive, so there are two solutions. The graph of \(y = 6x^2 + 10x - 1\) crosses the \(x\)-axis twice.

Practice: \(f(x) = 3x^2 + 24x + 48\). The discriminant is

\[
24^2 - 4(3)(48) = 576 - 576 = 0,
\]

so \(f\) has one distinct real zero, and the graph touches the \(x\)-axis once.

---

## 7. Completing the square intro

### Completing the square

Completing the square rewrites a quadratic so that one side is a perfect square. It works for any quadratic equation and is the basis of the quadratic formula.

Solve \(x^2 - 4x = 5\). Half of \(-4\) is \(-2\), and \((-2)^2 = 4\). Add \(4\) to both sides:

\[
x^2 - 4x + 4 = 9, \qquad (x - 2)^2 = 9, \qquad x - 2 = \pm 3.
\]

So \(x = 5\) or \(x = -1\). The same equation can be solved by factoring \(x^2 - 4x - 5 = 0\) as \((x - 5)(x + 1) = 0\).

Solve \(10x^2 - 30x - 8 = 0\). Divide by \(2\), then by \(5\):

\[
x^2 - 3x - \dfrac{4}{5} = 0.
\]

This is hard to factor because of the fraction. Move the constant:

\[
x^2 - 3x = \dfrac{4}{5}.
\]

Half of \(-3\) is \(-\dfrac{3}{2}\), and \(\left(-\dfrac{3}{2}\right)^2 = \dfrac{9}{4}\). Add \(\dfrac{9}{4}\) to both sides:

\[
\left(x - \dfrac{3}{2}\right)^2 = \dfrac{4}{5} + \dfrac{9}{4} = \dfrac{16}{20} + \dfrac{45}{20} = \dfrac{61}{20}.
\]

So

\[
x = \dfrac{3}{2} \pm \sqrt{\dfrac{61}{20}} \approx 3.246 \text{ or } -0.246.
\]

### Worked example: Completing the square (intro)

Find \(c\) so that \(x^2 - 44x + c\) is a perfect square. Half of \(-44\) is \(-22\), and \((-22)^2 = 484\). So \(c = 484\), and

\[
x^2 - 44x + 484 = (x - 22)^2.
\]

### Worked example: Rewriting expressions by completing the square

Rewrite \(x^2 + 16x + 9\). Half of \(16\) is \(8\), and \(8^2 = 64\). Add and subtract \(64\):

\[
x^2 + 16x + 64 - 64 + 9 = (x + 8)^2 - 55.
\]

### Worked example: Rewriting & solving equations by completing the square

Solve \(x^2 - 2x - 8 = 0\). Half of \(-2\) is \(-1\), and \((-1)^2 = 1\):

\[
x^2 - 2x + 1 - 1 - 8 = 0, \qquad (x - 1)^2 - 9 = 0, \qquad (x - 1)^2 = 9.
\]

Then \(x - 1 = \pm 3\), so \(x = 4\) or \(x = -2\).

---

## 8. More on completing the square

### Solve by completing the square: Integer solutions

Solve \(x^2 - 8x + 1 = 85\). Half of \(-8\) is \(-4\), and \((-4)^2 = 16\):

\[
(x - 4)^2 + 1 = 101, \qquad (x - 4)^2 = 100, \qquad x - 4 = \pm 10.
\]

So \(x = 14\) or \(x = -6\).

The same equation can be written \(x^2 - 8x - 84 = 0\) and factored as \((x + 6)(x - 14) = 0\).

### Solve by completing the square: Non-integer solutions

Solve \(0 = x^2 + 6x + 3\). The integers \(1\) and \(3\) multiply to \(3\) but add to \(4\), not \(6\), so factoring over the integers does not work. Half of \(6\) is \(3\), and \(3^2 = 9\):

\[
0 = (x + 3)^2 - 6, \qquad (x + 3)^2 = 6, \qquad x = -3 \pm \sqrt{6}.
\]

### Worked example: completing the square (leading coefficient \(\neq 1\))

Solve \(4x^2 + 40x - 300 = 0\). Divide by \(4\):

\[
x^2 + 10x - 75 = 0, \qquad x^2 + 10x = 75.
\]

Half of \(10\) is \(5\), and \(5^2 = 25\):

\[
(x + 5)^2 = 100, \qquad x + 5 = \pm 10.
\]

So \(x = 5\) or \(x = -15\). Check \(x = 5\): \(4(25) + 40(5) - 300 = 0\).

### Solving quadratics by completing the square: no solution

Find the roots of \(4x^2 + 40x + 280 = 0\). Divide by \(4\):

\[
x^2 + 10x + 70 = 0.
\]

Add and subtract \(25\):

\[
(x + 5)^2 + 45 = 0, \qquad (x + 5)^2 = -45.
\]

A square cannot equal a negative number, so there is no real root.

### Proof of the quadratic formula

Start with \(ax^2 + bx + c = 0\). Divide by \(a\):

\[
x^2 + \dfrac{b}{a}x + \dfrac{c}{a} = 0.
\]

Move the constant and complete the square by adding \(\left(\dfrac{b}{2a}\right)^2\) to both sides:

\[
\left(x + \dfrac{b}{2a}\right)^2 = \dfrac{b^2}{4a^2} - \dfrac{c}{a} = \dfrac{b^2 - 4ac}{4a^2}.
\]

Take square roots and subtract \(\dfrac{b}{2a}\):

\[
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}.
\]

### Solving quadratics by completing the square (article)

Solve \(x^2 + 6x = -2\). Add \(9\) to both sides:

\[
(x + 3)^2 = 7, \qquad x = -3 \pm \sqrt{7}.
\]

To complete the square for \(x^2 + bx\), add \(\left(\dfrac{b}{2}\right)^2\). For \(x^2 + 10x\), the missing constant is \(25\). For \(x^2 + 12x\), the missing constant is \(36\).

More examples:

- \(x^2 + 3x = -\dfrac{1}{4}\) becomes \(\left(x + \dfrac{3}{2}\right)^2 = 2\), so \(x = -\dfrac{3}{2} \pm \sqrt{2}\).
- \(x^2 + 5x - 6 = x + 1\) becomes \(x^2 + 4x = 7\), then \((x + 2)^2 = 11\), so \(x = -2 \pm \sqrt{11}\).
- \(4x^2 + 20x - 3 = 0\) becomes \(x^2 + 5x = \dfrac{3}{4}\), then \(\left(x + \dfrac{5}{2}\right)^2 = 7\), so \(x = -\dfrac{5}{2} \pm \sqrt{7}\).

### Completing the square review

Completing the square rewrites a quadratic as \((x + a)^2 + b\). For example,

\[
x^2 + 2x + 3 = (x + 1)^2 + 2.
\]

Solve \(x^2 + 10x + 24 = 0\):

\[
x^2 + 10x = -24, \qquad (x + 5)^2 = 1, \qquad x = -5 \pm 1.
\]

Solve \(4x^2 + 20x + 25 = 0\). Divide by \(4\):

\[
x^2 + 5x + \dfrac{25}{4} = 0, \qquad \left(x + \dfrac{5}{2}\right)^2 = 0,
\]

so \(x = -\dfrac{5}{2}\).

Practice: rewrite \(x^2 - 2x + 17\) as \((x - 1)^2 + 16\).

### Quadratic formula proof review

The written proof follows the same steps as the video: start from \(ax^2 + bx + c = 0\), complete the square, and isolate \(x\).

---

## 9. Strategizing to solve quadratic equations

### Strategy in solving quadratic equations

Solve \(x^2 + 4x + 3 = -1\).

Taking the square root of both sides gives \(\sqrt{x^2 + 4x + 3} = \sqrt{-1}\), which does not isolate \(x\) and asks for the square root of a negative number.

Isolating \(x^2\) gives \(x^2 = -4x - 4\), and taking square roots still leaves \(x\) on the right. That method works only when there is no first-degree term left.

Factoring the left side as \((x + 3)(x + 1) = -1\) is valid algebra, but a product equal to \(-1\) does not tell you the factors. Setting each factor equal to zero would be wrong, because the product is not zero.

The quadratic formula also requires the equation to equal zero. Using \(a = 1\), \(b = 4\), \(c = 3\) on the original equation is incorrect.

Add \(1\) to both sides:

\[
x^2 + 4x + 4 = 0, \qquad (x + 2)^2 = 0.
\]

The only solution is \(x = -2\). Factoring and the quadratic formula both need a zero on one side.

---

## 10. Quadratic standard form

### Finding the vertex of a parabola in standard form

The graph of \(y = 5x^2 - 20x + 15\) is an upward-opening parabola, so the vertex is the minimum.

The \(x\)-coordinate of the vertex is \(x = -\dfrac{b}{2a}\):

\[
x = -\frac{-20}{2 \cdot 5} = 2.
\]

Then

\[
y = 5(2)^2 - 20(2) + 15 = 20 - 40 + 15 = -5.
\]

The vertex is \((2, -5)\).

Completing the square shows the same point. Factor \(5\) from the first two terms:

\[
y = 5(x^2 - 4x) + 15.
\]

Half of \(-4\) is \(-2\), and \((-2)^2 = 4\). Adding \(4\) inside the parentheses adds \(20\) to the right side, so subtract \(20\):

\[
y = 5(x - 2)^2 - 5.
\]

The minimum occurs when \(x = 2\), and then \(y = -5\).

### Graphing quadratics: standard form

Graph \(y = 5x^2 - 20x + 15\). Set \(y = 0\) and divide by \(5\):

\[
x^2 - 4x + 3 = 0, \qquad (x - 3)(x - 1) = 0.
\]

The \(x\)-intercepts are \((1, 0)\) and \((3, 0)\). The vertex is halfway between them, at \(x = 2\):

\[
y = 5(2)^2 - 20(2) + 15 = -5.
\]

Plot \((1, 0)\), \((2, -5)\), and \((3, 0)\).

### Quadratic word problem: ball

A ball is shot from a building \(50\) feet above the ground with initial velocity \(20\) feet per second. The height after \(t\) seconds is

\[
h = -16t^2 + 20t + 50.
\]

The ball hits the ground when \(h = 0\). Divide by \(-2\):

\[
8t^2 - 10t - 25 = 0.
\]

The quadratic formula gives

\[
t = \frac{10 \pm \sqrt{100 + 800}}{16} = \frac{10 \pm 30}{16},
\]

so \(t = \dfrac{5}{2}\) or \(t = -\dfrac{5}{4}\). Time is positive, so the ball hits the ground after \(\dfrac{5}{2}\) seconds, or \(2.5\) seconds.

Check:

\[
-16\left(\dfrac{5}{2}\right)^2 + 20\left(\dfrac{5}{2}\right) + 50 = -100 + 50 + 50 = 0.
\]

---

## 11. Features & forms of quadratic functions

### Forms & features of quadratic functions

For \(f(x) = x^2 - 5x + 6\), factored form reveals the zeros and vertex form reveals the vertex.

Two numbers that multiply to \(6\) and add to \(-5\) are \(-2\) and \(-3\):

\[
f(x) = (x - 2)(x - 3).
\]

The zeros are \(x = 2\) and \(x = 3\).

Complete the square. Half of \(-5\) is \(-\dfrac{5}{2}\), and \(\left(-\dfrac{5}{2}\right)^2 = \dfrac{25}{4}\):

\[
f(x) = x^2 - 5x + \dfrac{25}{4} - \dfrac{25}{4} + 6 = \left(x - \dfrac{5}{2}\right)^2 - \dfrac{1}{4}.
\]

The squared term is smallest when it equals \(0\), so the vertex is \(\left(\dfrac{5}{2}, -\dfrac{1}{4}\right)\). The zeros and the vertex give a sketch of the parabola.

### Worked examples: Forms & features of quadratic functions

The function \(m\) is given in three equivalent forms. The video shows

\[
m(x) = -2(x + 3)(x + 9), \qquad m(x) = -2(x - 6)^2 + 18,
\]

and a standard-form expression whose constant term is \(-54\).

- Standard form reveals the \(y\)-intercept most quickly: \(m(0) = -54\), so the intercept is \((0, -54)\). Vertex form does not reveal it by reading the \(+18\). When \(x = 0\), \(m(0) = -2(-6)^2 + 18 = -54\).
- Vertex form reveals the vertex most quickly: the maximum is at \(x = 6\), and \(m(6) = 18\), so the vertex is \((6, 18)\).

A different function \(f\) is given in three forms. Factored form reveals the zeros most quickly. One zero is \(x = -1\) and the other is \(x = -11\). Vertex form would require solving \(3(x + 6)^2 - 75 = 0\). Standard form would first need to be factored.

### Vertex & axis of symmetry of a parabola

The video finds the vertex and axis of symmetry of a downward-opening parabola. Completing the square gives

\[
y = -2(x - 2)^2 + 16.
\]

The term \((x - 2)^2\) is smallest when \(x = 2\), and then \(y = 16\). The vertex is \((2, 16)\), and the axis of symmetry is \(x = 2\). When \(x = 0\), \(y = 8\). By symmetry, \(y = 8\) also when \(x = 4\).

The formula \(x = -\dfrac{b}{2a}\) uses \(a = -2\) and \(b = 8\):

\[
x = -\frac{8}{2(-2)} = 2,
\]

and \(y = 16\), the same vertex.

### Finding features of quadratic functions

Find the zeros, vertex, and line of symmetry.

For \(f(t) = (t - 5)^2 - 9\):

\[
(t - 5)^2 = 9, \qquad t - 5 = \pm 3,
\]

so the zeros are \(t = 8\) and \(t = 2\). The vertex is halfway between them, at \(t = 5\), and \(f(5) = -9\). The vertex is \((5, -9)\), and the line of symmetry is \(t = 5\).

For \(f(x) = (x + 2)(x + 4)\), the zeros are \(x = -2\) and \(x = -4\). Halfway between them is \(x = -3\), and \(f(-3) = (-1)(1) = -1\). The vertex is \((-3, -1)\), and the line of symmetry is \(x = -3\).

The function \(f(x) = x^2 + 6x + 8\) factors as \((x + 2)(x + 4)\), so it has the same zeros, vertex, and line of symmetry.

### Interpret quadratic models: Factored form

Rodrigo watches a helicopter take off from a platform. The height in meters, \(t\) minutes after takeoff, is

\[
h(t) = -3t^2 + 24t + 60.
\]

The helicopter lands when the height is \(0\). Divide by \(-3\):

\[
t^2 - 8t - 20 = 0, \qquad (t - 10)(t + 2) = 0.
\]

So \(t = 10\) or \(t = -2\). Time after takeoff is positive, so the helicopter lands \(10\) minutes after takeoff. At \(t = 0\), the takeoff height is \(60\) meters.

### Interpret quadratic models: Vertex form

Taylor opens a restaurant. The net value, in thousands of dollars, \(t\) months after opening, is

\[
v(t) = 2t^2 - 20t.
\]

The leading coefficient is positive, so the graph opens upward and has a lowest point. Factor out \(2\) and complete the square:

\[
v(t) = 2(t^2 - 10t) = 2\bigl((t - 5)^2 - 25\bigr) = 2(t - 5)^2 - 50.
\]

The lowest value occurs at \(t = 5\), and \(v(5) = -50\). The restaurant’s lowest net value is \(-\$50{,}000\), five months after opening. A negative net value can happen if, for example, the building is worth \(\$50{,}000\) and the restaurant owes \(\$100{,}000\).

### Graphing quadratics review

Graph \(y = -2(x + 5)^2 + 4\). This is vertex form with vertex \((-5, 4)\). Since \(a = -2\), the parabola opens downward. A second point at \(x = -4\):

\[
y = -2(-4 + 5)^2 + 4 = 2,
\]

so \((-4, 2)\) is on the graph.

Graph \(g(x) = x^2 - x - 6\). Set \(g(x) = 0\):

\[
(x - 3)(x + 2) = 0,
\]

so the intercepts are \((-2, 0)\) and \((3, 0)\). The vertex \(x\)-coordinate is the average, \(0.5\):

\[
g(0.5) = (0.5)^2 - 0.5 - 6 = -6.25.
\]

The vertex is \((0.5, -6.25)\).

Practice: graph \(y = 2(x + 1)(x - 1)\). The intercepts are \((-1, 0)\) and \((1, 0)\). The vertex is at \(x = 0\), and \(y = 2(1)(-1) = -2\), so the vertex is \((0, -2)\).

---

## 12. Comparing quadratic functions

### Comparing features of quadratic functions

The \(y\)-intercept is the output when the input is \(0\). In the first comparison, \(f\) has \(y\)-intercept \(4\), and the graph of \(g\) has \(y\)-intercept \(3\). So \(f\) has the greater \(y\)-intercept.

In the second comparison, the graph of \(g\) has roots \(x = -1\) and \(x = 2\). The other function factors as

\[
f(x) = x^2 + x - 6 = (x + 3)(x - 2),
\]

so its zeros are \(x = -3\) and \(x = 2\). The functions have one root in common, \(x = 2\).

Concavity means opening upward or opening downward. The graph of \(g\) opens downward. The compared algebraic function has a positive \(x^2\) coefficient, so it opens upward. The functions do not have the same concavity. A positive leading coefficient makes the graph open upward because the \(x^2\) term dominates far from the vertex. If that function had been \(-4x^2 - 108\), it would open downward and the concavity would match.

### Comparing maximum points of quadratic functions

Which quadratic has the lowest maximum value?

- The graph of \(h\) has a maximum at about \(x = 4\), where \(h(x) = -1\). The maximum value is \(-1\).
- A table for \(g\) shows the largest listed value \(5\) at \(x = 0\). The maximum value is \(5\).
- \(f(x) = -x^2 + 6x - 1\). Factor out \(-1\):

\[
f(x) = -(x^2 - 6x) - 1.
\]

Half of \(-6\) is \(-3\), and \((-3)^2 = 9\):

\[
f(x) = -(x - 3)^2 + 8.
\]

The maximum value is \(8\).

The lowest maximum value belongs to \(h(x)\).

---

## 13. Transforming quadratic functions

### Intro to parabola transformations

Start with \(y = x^2\).

- \(y - k = x^2\) shifts the graph up by \(k\). At every \(x\), the new \(y\)-value is \(k\) higher.
- \(y = (x - h)^2\) shifts the graph right by \(h\). The vertex moves from \(x = 0\) to \(x = h\).
- \(y = -x^2\) reflects \(y = x^2\) over the \(x\)-axis.
- \(y = 2x^2\) is narrower and steeper. \(y = -2x^2\) is the downward reflection of that narrower graph.
- \(y = \dfrac{1}{2}x^2\) opens wider and increases more slowly.

The graph of \(y - k = A(x - h)^2\) has vertex \((h, k)\) and is scaled by \(A\):

- \(A = 1\): same opening as \(y = x^2\).
- \(A > 1\): steeper.
- \(0 < A < 1\): wider.
- \(A = 0\): a horizontal line.
- \(-1 < A < 0\): opens downward and is wider.
- \(A = -1\): reflection of \(y = x^2\).
- \(A < -1\): opens downward and is steeper.

### Shifting parabolas

The graph of \(g\) is a translation of \(f(x) = x^2\). The vertex of \(f\) is at the origin. Shifting that vertex right by \(3\) and down by \(4\) lands on the vertex of \(g\), and the whole curve matches.

A shift right by \(3\) replaces \(x\) with \(x - 3\):

\[
y = (x - 3)^2.
\]

At \(x = 3\), the new graph has the value that \(f\) had at \(x = 0\). At \(x = 4\), it has the value that \(f\) had at \(x = 1\). Replacing \(x\) with \(x + 3\) would shift left by \(3\).

A shift down by \(4\) subtracts \(4\):

\[
g(x) = (x - 3)^2 - 4.
\]

### Scaling & reflecting parabolas

The graph of \(g\) is a scaled version of \(f(x) = x^2\). It is flipped over the \(x\)-axis and stretched wider.

Reflecting over the \(x\)-axis gives \(y = -x^2\). On that reflected graph, \(x = 2\) gives \(y = -4\). The graph of \(g\) passes through \((2, -1)\), and \(-1\) is \(\dfrac{1}{4}\) of \(-4\). So

\[
g(x) = -\dfrac{1}{4}x^2.
\]

Check: \(g(0) = 0\), \(g(1) = -\dfrac{1}{4}\), \(g(2) = -1\), and \(g(4) = -4\). A negative scale factor flips the parabola. An absolute value less than \(1\) makes it wider. An absolute value greater than \(1\) makes it narrower.

### Quadratic functions & equations: FAQ

- A quadratic function can be written \(f(x) = ax^2 + bx + c\), where \(a\), \(b\), and \(c\) are constants.
- A parabola is the graph of a quadratic function. It is a symmetric U-shape and can open up or down.
- Quadratic functions model situations such as the height of a thrown ball as a function of time.
- The quadratic formula solves any quadratic equation written as \(ax^2 + bx + c = 0\):

\[
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}.
\]

- Factored form writes a quadratic as a product of linear factors. For example, \(g(x) = (x + 2)(x - 3)\) is the factored form of \(g(x) = x^2 - x - 6\). Setting each factor equal to zero gives the \(x\)-intercepts \(x = -2\) and \(x = 3\).
- Vertex form is \(f(x) = a(x - h)^2 + k\). The vertex is \((h, k)\).
- Completing the square adds and subtracts terms so that one side becomes a perfect square. That can help solve an equation or graph a function.
- Different solving methods fit different starting forms. A factored equation is usually easiest to solve with the zero product property. Otherwise the quadratic formula or completing the square may be the better choice.
