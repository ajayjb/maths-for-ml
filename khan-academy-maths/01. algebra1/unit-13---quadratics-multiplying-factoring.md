# Unit 13: Quadratics: Multiplying & factoring

These notes follow the Khan Academy Algebra 1 unit [Quadratics: Multiplying & factoring](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:quadratics-multiplying-factoring). Each section matches a Learn video or article, and the worked examples are the ones used in those lessons.

Khan Academy’s unit description: we can factor numbers like \(24\) into \(2 \times 12\), or \(3 \times 8\), or \(4 \times 6\). Factoring algebraic expressions is a similar puzzle.

---

## 1. Multiplying monomials by polynomials

### Polynomials intro

A **polynomial** is a sum of a finite number of terms. Each term is a coefficient times a variable raised to a nonnegative integer power.

Examples of polynomials:

\[
10x^7 - 9x^2 + 15x^3 + 9, \qquad 9a^2 - 5, \qquad 6, \qquad 7y^2 - 3y + \pi.
\]

These are not polynomials:

\[
10x^{-7} - 9x^2 + 15x^3 + 9, \qquad 9a^{1/2} - 5, \qquad 9a^a - 5.
\]

The first has a negative exponent. The second has a non-integer exponent. The third has a variable exponent.

In \(10x^7 - 9x^2 + 15x^3 + 9\), the terms are \(10x^7\), \(-9x^2\), \(15x^3\), and \(9\). The coefficients are \(10\), \(-9\), \(15\), and \(9\). The constant \(9\) can be written \(9x^0\).

- A **monomial** has one term: \(6\), \(10z^{15}\), \(\pi b^5\).
- A **binomial** has two terms: \(9a^2 - 5\), \(3y^3 + 5y\).
- A **trinomial** has three terms: \(7y^2 - 3y + \pi\).

The **degree of a term** is the exponent on the variable. \(10x^7\) is a seventh-degree term. A constant is a zero-degree term. The **degree of a polynomial** is the highest degree among its terms. \(10x^7 - 9x^2 + 15x^3 + 9\) is a seventh-degree polynomial. \(3y^3 + 5y\) is a third-degree binomial. \(10z^{15}\) is a fifteenth-degree monomial.

**Standard form** writes the terms in decreasing degree. The first polynomial above is not in standard form. In standard form it is

\[
10x^7 + 15x^3 - 9x^2 + 9.
\]

The **leading term** is the first term in standard form, and the **leading coefficient** is its coefficient. Here the leading term is \(10x^7\) and the leading coefficient is \(10\).

### Multiply monomials by polynomials: area model

A rectangle has height \(5\) and width \(3x^2 - x + 2\). The area is the sum of three smaller areas:

\[
5 \cdot 3x^2 = 15x^2, \qquad 5 \cdot (-x) = -5x, \qquad 5 \cdot 2 = 10.
\]

So the area is \(15x^2 - 5x + 10\). The same result comes from distributing \(5\):

\[
5(3x^2 - x + 2) = 15x^2 - 5x + 10.
\]

A second rectangle has height \(2x\) and width \(3x + 4\):

\[
2x \cdot 3x = 6x^2, \qquad 2x \cdot 4 = 8x.
\]

The area is \(6x^2 + 8x\). Distributing gives the same product:

\[
2x(3x + 4) = 6x^2 + 8x.
\]

---

## 2. Multiplying binomials

### Multiplying binomials: area model

A rectangle is divided into four smaller rectangles. Its height is \(x + 2\) and its width is \(x + 3\). The area can be written as the product

\[
(x + 2)(x + 3).
\]

The four smaller areas are \(x^2\), \(3x\), \(2x\), and \(6\). Adding them gives

\[
x^2 + 3x + 2x + 6 = x^2 + 5x + 6.
\]

So

\[
(x + 2)(x + 3) = x^2 + 5x + 6.
\]

### Multiplying binomials intro

Write \((x - 4)(x + 7)\) in standard quadratic form.

Distribute \(x - 4\):

\[
(x - 4)(x + 7) = x(x - 4) + 7(x - 4).
\]

Distribute again:

\[
x(x - 4) = x^2 - 4x, \qquad 7(x - 4) = 7x - 28.
\]

Combine like terms:

\[
x^2 - 4x + 7x - 28 = x^2 + 3x - 28.
\]

When both \(x\)-coefficients are \(1\),

\[
(x + a)(x + b) = x^2 + (a + b)x + ab.
\]

Here \(a = -4\) and \(b = 7\), so the constant is \((-4)(7) = -28\) and the middle coefficient is \(-4 + 7 = 3\).

### Warmup: multiplying binomials

**Example 1.** Expand \((x + 2)(x + 3)\).

Area model: the four areas are \(x^2\), \(3x\), \(2x\), and \(6\), so the product is \(x^2 + 5x + 6\).

Distributive property:

\[
(x + 2)(x + 3) = (x + 2)x + (x + 2)3 = x^2 + 2x + 3x + 6 = x^2 + 5x + 6.
\]

Check: \((x + 3)(x + 4) = x^2 + 7x + 12\).

**Example 2.** Expand \((x - 4)(x + 7)\).

\[
(x - 4)(x + 7) = x^2 + 7x - 4x - 28 = x^2 + 3x - 28.
\]

Check: \((x - 2)(x + 5) = x^2 + 3x - 10\).

### Multiplying binomials

Multiply \((3x + 2)(5x - 7)\).

FOIL multiplies First, Outside, Inside, and Last:

\[
(3x)(5x) = 15x^2, \qquad (3x)(-7) = -21x, \qquad (2)(5x) = 10x, \qquad (2)(-7) = -14.
\]

\[
15x^2 - 21x + 10x - 14 = 15x^2 - 11x - 14.
\]

The distributive property gives the same four products:

\[
(5x - 7)(3x + 2) = 3x(5x - 7) + 2(5x - 7) = 15x^2 - 21x + 10x - 14 = 15x^2 - 11x - 14.
\]

FOIL is a reminder for two binomials. The distributive property is the reason the method works, and it also works for polynomials with more than two terms.

---

## 3. Special products of binomials

### Special products of the form \((x + a)(x - a)\)

\[
(x + 3)(x - 3) = x(x + 3) - 3(x + 3) = x^2 + 3x - 3x - 9 = x^2 - 9.
\]

The middle terms cancel. In general,

\[
(x + a)(x - a) = x^2 - a^2.
\]

So \((x + 10)(x - 10) = x^2 - 100\).

### Special products of the form \((ax + b)(ax - b)\)

\[
(2x + 8)(2x - 8)
\]

fits \((a + b)(a - b)\) with \(a = 2x\) and \(b = 8\).

\[
(a + b)(a - b) = a^2 - b^2,
\]

so

\[
(2x + 8)(2x - 8) = (2x)^2 - 8^2 = 4x^2 - 64.
\]

### Squaring binomials of the form \((x + a)^2\)

\[
(x + 7)^2 = (x + 7)(x + 7) = x^2 + 7x + 7x + 49 = x^2 + 14x + 49.
\]

In general,

\[
(x + a)^2 = x^2 + 2ax + a^2.
\]

For \((x - 3)^2\), \(a = -3\):

\[
(x - 3)^2 = x^2 - 6x + 9.
\]

### Squaring binomials of the form \((ax + b)^2\)

\((7x + 10)^2\) is not \((7x)^2 + 10^2\). Squaring a sum is not the same as squaring a product.

\[
(a + b)^2 = a^2 + 2ab + b^2.
\]

\[
(7x + 10)^2 = (7x)^2 + 2(7x)(10) + 10^2 = 49x^2 + 140x + 100.
\]

The middle term \(140x\) is the part that is missing if each term is squared separately.

### Binomial special products review

\[
(a + b)(a - b) = a^2 - b^2, \qquad (a + b)^2 = a^2 + 2ab + b^2, \qquad (a - b)^2 = a^2 - 2ab + b^2.
\]

**Example 1.** \((c - 5)(c + 5) = c^2 - 25\).

**Example 2.** \((m + 7)^2 = m^2 + 14m + 49\).

**Example 3.** \((6w - y)(6w + y) = 36w^2 - y^2\).

---

## 4. Introduction to factoring

### Intro to factors & divisibility

The factors of \(12\) are \(1, 2, 3, 4, 6, 12\). Saying \(3\) is a factor of \(12\) is the same as saying \(12\) is divisible by \(3\).

\[
3xy \cdot (-2x^2 y^3) = -6x^3 y^4.
\]

So \(3xy\) is a factor of \(-6x^3 y^4\), and \(-6x^3 y^4\) is divisible by \(3xy\).

\[
(x + 3)(x + 7) = x^2 + 10x + 21.
\]

So \(x + 7\) is a factor of \(x^2 + 10x + 21\), and \(x^2 + 10x + 21\) is divisible by \(x + 3\) or by \(x + 7\). The coefficients here are integers.

### Intro to factors & divisibility (article)

Since \(14 = 2 \cdot 7\), \(2\) and \(7\) are factors of \(14\). Since \(\dfrac{15}{3} = 5\), \(15\) is divisible by \(3\). Since \(\dfrac{9}{4} = 2.25\), \(9\) is not divisible by \(4\).

The same language applies to polynomials. Since

\[
2x(x + 3) = 2x^2 + 6x,
\]

\(2x\) is a factor of \(2x^2 + 6x\), and \(2x^2 + 6x\) is divisible by \(2x\). Also,

\[
\frac{6x^2}{3x} = 2x,
\]

so \(6x^2\) is divisible by \(3x\).

### Factoring with the distributive property

Factor \(4x + 18\). Both terms are divisible by \(2\):

\[
4x + 18 = 2 \cdot 2x + 2 \cdot 9 = 2(2x + 9).
\]

Factor \(12 + 32y\). The greatest common factor of \(12\) and \(32\) is \(4\):

\[
12 + 32y = 4 \cdot 3 + 4 \cdot 8y = 4(3 + 8y).
\]

---

## 5. Factoring quadratics intro

### Factoring quadratics as \((x + a)(x + b)\)

Factor \(x^2 - 3x - 10\) as \((x + a)(x + b)\).

\[
(x + a)(x + b) = x^2 + (a + b)x + ab,
\]

so \(a + b = -3\) and \(ab = -10\). The numbers \(2\) and \(-5\) work:

\[
x^2 - 3x - 10 = (x + 2)(x - 5).
\]

### Factoring quadratics: leading coefficient \(= 1\)

To factor \(x^2 + 5x + 6\), find two numbers that multiply to \(6\) and add to \(5\). Those numbers are \(2\) and \(3\):

\[
x^2 + 5x + 6 = (x + 2)(x + 3).
\]

The article lists the factor pairs of \(6\): \(1\) and \(6\) add to \(7\); \(2\) and \(3\) add to \(5\); \(-1\) and \(-6\) add to \(-7\); \(-2\) and \(-3\) add to \(-5\).

### Factoring quadratics as \((x + a)(x + b)\) (example 2)

Factor \(x^2 - 14x + 40\). The product is positive and the sum is negative, so both numbers are negative: \(-4\) and \(-10\).

\[
x^2 - 14x + 40 = (x - 4)(x - 10).
\]

Factor \(x^2 - x - 12\). The product is negative, so the signs differ. The numbers \(3\) and \(-4\) add to \(-1\) and multiply to \(-12\):

\[
x^2 - x - 12 = (x + 3)(x - 4).
\]

### More examples of factoring quadratics as \((x + a)(x + b)\)

\[
x^2 + 10x + 9 = (x + 1)(x + 9),
\]

because \(1 + 9 = 10\) and \(1 \cdot 9 = 9\).

\[
x^2 + 15x + 50 = (x + 5)(x + 10),
\]

because \(5 + 10 = 15\) and \(5 \cdot 10 = 50\).

\[
x^2 - 11x + 24 = (x - 3)(x - 8),
\]

because \(-3 + (-8) = -11\) and \((-3)(-8) = 24\).

\[
x^2 + 5x - 14 = (x - 2)(x + 7),
\]

because \(-2 + 7 = 5\) and \((-2)(7) = -14\).

\[
x^2 - x - 56 = (x - 8)(x + 7),
\]

because \(-8 + 7 = -1\) and \((-8)(7) = -56\).

For a negative leading coefficient, factor out \(-1\) first:

\[
-x^2 - 5x + 24 = -(x^2 + 5x - 24) = -(x - 3)(x + 8).
\]

\[
-x^2 + 18x - 72 = -(x^2 - 18x + 72) = -(x - 6)(x - 12).
\]

### Factoring quadratics with a common factor

Averil factors \(6x^2 - 18x + 12\). The greatest common factor is \(6\). In an area model with height \(6\), the widths of the three parts are \(x^2\), \(-3x\), and \(2\). The total width is

\[
x^2 - 3x + 2,
\]

so

\[
6x^2 - 18x + 12 = 6(x^2 - 3x + 2).
\]

### Factoring completely with a common factor

Factor \(4x^2 - 8x - 12\) completely. The greatest common factor is \(4\):

\[
4x^2 - 8x - 12 = 4(x^2 - 2x - 3).
\]

Then \(-3 + 1 = -2\) and \((-3)(1) = -3\):

\[
4x^2 - 8x - 12 = 4(x - 3)(x + 1).
\]

Factor \(-3x^2 + 21x - 30\) completely. Factor out \(-3\):

\[
-3x^2 + 21x - 30 = -3(x^2 - 7x + 10) = -3(x - 5)(x - 2).
\]

### Factoring simple quadratics review

\[
x^2 + 3x + 2 = (x + 1)(x + 2),
\]

because \(1 + 2 = 3\) and \(1 \cdot 2 = 2\).

Practice: \(x^2 - x - 42\). The numbers \(-7\) and \(6\) add to \(-1\) and multiply to \(-42\):

\[
x^2 - x - 42 = (x - 7)(x + 6).
\]

---

## 6. Factoring quadratics by grouping

### Intro to grouping

Factor \(4x^2 + 25x - 21\). Find two numbers whose product is \(4 \cdot (-21) = -84\) and whose sum is \(25\). The numbers are \(28\) and \(-3\).

\[
4x^2 + 25x - 21 = 4x^2 + 28x - 3x - 21 = 4x(x + 7) - 3(x + 7) = (x + 7)(4x - 3).
\]

Factor \(6x^2 + 7x + 1\). The numbers \(6\) and \(1\) multiply to \(6\) and add to \(7\):

\[
6x^2 + 6x + x + 1 = 6x(x + 1) + 1(x + 1) = (x + 1)(6x + 1).
\]

Why grouping works: if \((fx + g)(hx + j) = fh\, x^2 + (fj + gh)x + gj\), then the two middle coefficients \(fj\) and \(gh\) add to the middle coefficient, and their product is the leading coefficient times the constant term.

Factor completely: \(-x^3 + 17x^2 - 70x\). Factor out \(-x\):

\[
-x^3 + 17x^2 - 70x = -x(x^2 - 17x + 70) = -x(x - 10)(x - 7).
\]

### Factoring by grouping

\[
2x^2 + 8x + 3x + 12 = 2x(x + 4) + 3(x + 4) = (x + 4)(2x + 3).
\]

\[
3x^2 + 6x + 4x + 8 = 3x(x + 2) + 4(x + 2) = (x + 2)(3x + 4).
\]

\[
3x^2 - 6x - 4x + 8 = 3x(x - 2) - 4(x - 2) = (x - 2)(3x - 4).
\]

When the leading term of a group is negative, factor out a negative common factor.

Grouping works only when the two groups produce the same binomial. It works for \(3x^2 + 9x + 2x + 6\), and it does not work for \(2x^2 + 3x + 4x + 12\), because those groups give \(x(2x + 3) + 4(x + 3)\).

### Factoring quadratics by grouping

Factor \(4y^2 + 4y - 15\). Two numbers that multiply to \(4 \cdot (-15) = -60\) and add to \(4\) are \(-6\) and \(10\):

\[
4y^2 - 6y + 10y - 15 = 2y(2y - 3) + 5(2y - 3) = (2y - 3)(2y + 5).
\]

### Factoring quadratics: leading coefficient \(\neq 1\)

The article factors \(2x^2 + 7x + 3\). Split the middle term as \(x + 6x\):

\[
2x^2 + x + 6x + 3 = x(2x + 1) + 3(2x + 1) = (2x + 1)(x + 3).
\]

Other examples:

\[
3x^2 + 10x + 8 = (3x + 4)(x + 2),
\]

\[
4x^2 + 16x + 15 = (2x + 3)(2x + 5),
\]

\[
6x^2 - 5x - 4 = (2x + 1)(3x - 4).
\]

### Factoring quadratics: common factor + grouping

Factor \(35k^2 + 100k - 15\). First factor out \(5\):

\[
35k^2 + 100k - 15 = 5(7k^2 + 20k - 3).
\]

Two numbers that multiply to \(7 \cdot (-3) = -21\) and add to \(20\) are \(21\) and \(-1\):

\[
7k^2 + 21k - k - 3 = 7k(k + 3) - 1(k + 3) = (k + 3)(7k - 1).
\]

So

\[
35k^2 + 100k - 15 = 5(k + 3)(7k - 1).
\]

### Factoring quadratics: negative common factor + grouping

Factor \(-12f^2 - 38f + 22\). Factor out \(-2\):

\[
-12f^2 - 38f + 22 = -2(6f^2 + 19f - 11).
\]

Two numbers that multiply to \(6 \cdot (-11) = -66\) and add to \(19\) are \(22\) and \(-3\):

\[
6f^2 - 3f + 22f - 11 = 3f(2f - 1) + 11(2f - 1) = (2f - 1)(3f + 11).
\]

So

\[
-12f^2 - 38f + 22 = -2(2f - 1)(3f + 11).
\]

---

## 7. Factoring quadratics with difference of squares

### Difference of squares intro

\[
x^2 - 9 = x^2 - 3^2 = (x + 3)(x - 3).
\]

This comes from multiplying \((x + a)(x - a) = x^2 - a^2\).

\[
y^2 - 25 = (y + 5)(y - 5), \qquad 121 - b^2 = (11 + b)(11 - b).
\]

A sum of squares such as \(y^2 + 25\) does not factor this way over the real numbers. Also, \(y^2 - 25\) is not \((y^2 + 25)(y^2 - 25)\). The quantities being squared are \(y\) and \(5\).

### Factoring quadratics: difference of squares

\[
x^2 - 4 = (x + 2)(x - 2), \qquad x^2 - 16 = (x + 4)(x - 4).
\]

Check: \((x + 4)(x - 4) = x^2 - 16\).

### Factoring difference of squares: leading coefficient \(\neq 1\)

Factor \(45x^2 - 125\). First factor out \(5\):

\[
45x^2 - 125 = 5(9x^2 - 25) = 5\bigl((3x)^2 - 5^2\bigr) = 5(3x + 5)(3x - 5).
\]

### Factoring difference of squares: analyzing factorization

Moussa and Fatu both factor \(16x^2 - 64\).

Moussa factors out \(16\):

\[
16x^2 - 64 = 16(x^2 - 4) = 16(x + 2)(x - 2).
\]

Fatu treats the original expression as a difference of squares:

\[
16x^2 - 64 = (4x)^2 - 8^2 = (4x + 8)(4x - 8).
\]

Both expressions are equivalent to \(16x^2 - 64\). Fatu’s form is not completely factored, because \(4x + 8\) and \(4x - 8\) still have a common factor of \(4\).

### Factoring difference of squares: shared factors

\(m^2 - 4m - 45\) and \(6m^2 - 150\) share a binomial factor.

\[
m^2 - 4m - 45 = (m + 5)(m - 9),
\]

because \(5 + (-9) = -4\) and \(5 \cdot (-9) = -45\).

\[
6m^2 - 150 = 6(m^2 - 25) = 6(m + 5)(m - 5).
\]

The shared binomial factor is \(m + 5\).

---

## 8. Factoring quadratics with perfect squares

### Perfect square factorization intro

\[
x^2 + 6x + 9 = (x + 3)^2,
\]

because \(3 + 3 = 6\) and \(3 \cdot 3 = 9\).

\[
a^2 + 14a + 49 = (a + 7)^2.
\]

In general,

\[
(a + b)^2 = a^2 + 2ab + b^2.
\]

The expression \(25 + 10x + x^2\) is the same as \(x^2 + 10x + 25\), so it factors as \((x + 5)^2\), or equivalently \((5 + x)^2\).

### Factoring quadratics: perfect squares

\[
x^2 + 10x + 25 = (x + 5)^2, \qquad x^2 + 8x + 16 = (x + 4)^2.
\]

A perfect square trinomial can also be factored with the sum-product method. For a leading coefficient other than \(1\), grouping also works:

\[
4x^2 + 12x + 9 = (2x + 3)^2.
\]

### Factoring perfect squares

Factor \(25x^2 - 30x + 9\).

\[
(ax + b)^2 = a^2 x^2 + 2abx + b^2.
\]

Here \(a^2 = 25\) and \(b^2 = 9\), so \(a = \pm 5\) and \(b = \pm 3\). The middle term requires \(2ab = -30\), so \(ab = -15\). One choice is \(a = 5\) and \(b = -3\); the other is \(a = -5\) and \(b = 3\):

\[
25x^2 - 30x + 9 = (5x - 3)^2 = (-5x + 3)^2.
\]

These are the same because \((-5x + 3)^2 = \bigl(-(5x - 3)\bigr)^2 = (5x - 3)^2\).

### Identifying perfect square form

\[
(Ax + B)^2 = A^2 x^2 + 2ABx + B^2.
\]

For \(25x^2 + 20x + 4\), \(A = 5\) and \(B = 2\), and \(2 \cdot 5 \cdot 2 = 20\). So

\[
25x^2 + 20x + 4 = (5x + 2)^2.
\]

### Factoring perfect squares: negative common factor

Factor \(-4t^2 - 12t - 9\). Factor out \(-1\):

\[
-4t^2 - 12t - 9 = -(4t^2 + 12t + 9).
\]

\(4t^2 = (2t)^2\), \(9 = 3^2\), and \(2 \cdot 2t \cdot 3 = 12t\), so

\[
-4t^2 - 12t - 9 = -(2t + 3)^2.
\]

### Factoring perfect squares: missing values

\(x^2 + 5x + c\) is a perfect square and factors as \((x + d)^2\), with \(c\) and \(d\) positive.

\[
(x + d)^2 = x^2 + 2dx + d^2,
\]

so \(2d = 5\) and \(d = \dfrac{5}{2}\). Then

\[
c = d^2 = \left(\frac{5}{2}\right)^2 = \frac{25}{4}.
\]

### Factoring perfect squares: shared factors

\(4x^2 + 12x + 9\) and \(4x^2 - 9\) share a binomial factor.

\[
4x^2 + 12x + 9 = (2x + 3)^2, \qquad 4x^2 - 9 = (2x + 3)(2x - 3).
\]

The shared binomial factor is \(2x + 3\).

---

## 9. Strategy in factoring quadratics

### Strategy in factoring quadratics (part 1 of 2)

Factor \(6x^2 + 3x\). The greatest common factor is \(3x\):

\[
6x^2 + 3x = 3x(2x + 1).
\]

Factor \(4x^2 - 4x - 48\). First factor out \(4\):

\[
4x^2 - 4x - 48 = 4(x^2 - x - 12) = 4(x + 3)(x - 4).
\]

Factor \(3x^2 + 30x + 75\). First factor out \(3\):

\[
3x^2 + 30x + 75 = 3(x^2 + 10x + 25) = 3(x + 5)^2.
\]

The same result comes from recognizing the perfect square, or from finding two numbers that add to \(10\) and multiply to \(25\).

### Strategy in factoring quadratics (part 2 of 2)

Factor \(7x^2 - 63\):

\[
7x^2 - 63 = 7(x^2 - 9) = 7(x + 3)(x - 3).
\]

The inner expression can also be treated as \(x^2 + 0x - 9\). The numbers \(3\) and \(-3\) add to \(0\) and multiply to \(-9\).

Factor \(2x^2 + 7x + 3\). There is no common factor, and the leading coefficient is not \(1\), so use grouping. Two numbers that add to \(7\) and multiply to \(2 \cdot 3 = 6\) are \(6\) and \(1\):

\[
2x^2 + 6x + x + 3 = 2x(x + 3) + 1(x + 3) = (x + 3)(2x + 1).
\]

If none of these methods factor the quadratic over the integers, the quadratic formula can still be used later to find the roots.

### Factoring quadratics in any form

Checklist:

1. Factor out the greatest common factor.
2. Look for a difference of squares.
3. Look for a perfect square trinomial.
4. If the leading coefficient is \(1\), use sum and product.
5. If the leading coefficient is not \(1\), use grouping.

Examples from the article:

\[
5x^2 - 80 = 5(x^2 - 16) = 5(x + 4)(x - 4),
\]

\[
2x^2 + 4x - 16 = 2(x^2 + 2x - 8) = 2(x - 2)(x + 4),
\]

\[
3x^2 - 60x + 300 = 3(x^2 - 20x + 100) = 3(x - 10)^2,
\]

\[
72x^2 - 2 = 2(36x^2 - 1) = 2(6x + 1)(6x - 1),
\]

\[
8x^2 - 12x - 8 = 4(2x^2 - 3x - 2) = 4(x - 2)(2x + 1).
\]

\(5x^2 + 5x + 15 = 5(x^2 + x + 3)\) does not factor further over the integers. \(3x^2 + 27 = 3(x^2 + 9)\) is a sum of squares after the common factor is removed, so it does not factor further over the real numbers.

### Quadratics: multiplying & factoring: FAQ

- A monomial has one term, such as \(3x\) or \(-5y^2\).
- A binomial has two terms, such as \(2x + 1\) or \(-4y^2 + 3y\).
- A polynomial is made of one or more terms. Examples: \(2x^2 + 3x + 1\) and \(-5y^3 + 2y^2 - 6y + 8\).
- An area model shows multiplication by dividing a rectangle into sections.
- Special products: \((a + b)^2 = a^2 + 2ab + b^2\) and \((a + b)(a - b) = a^2 - b^2\).
- Factoring writes an expression as a product. For example, \(6x^2 + 8x = 2x(3x + 4)\).
- These skills are used to solve quadratic equations, which appear in physics, engineering, and business.
