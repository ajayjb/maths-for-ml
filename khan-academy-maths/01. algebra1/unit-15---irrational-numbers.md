# Unit 15: Irrational numbers

These notes follow the Khan Academy Algebra 1 unit [Irrational numbers](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:irrational-numbers). Each section matches a Learn video or article, and the worked examples are the ones used in those lessons.

Khan Academy’s unit description: what it means for a number to be irrational.

---

## 1. Irrational numbers

### Intro to rational & irrational numbers

A **rational number** can be written as the ratio of two integers.

Every integer is rational. 1 can be written as 1/1, -2/-2, or (10,000)/(10,000). -7 can be written as -7/1, 7/-1, or -14/2.

A terminating decimal is rational. 3.75 can be written as

375/100 = 750/200 = 3 3/4 = 15/4 = -30/-8.

A repeating decimal is rational. 0.3̅ = 1/3, and 0.6̅ = 2/3. Any decimal that eventually repeats, even if the repeating block is long, can be written as a ratio of two integers.

An **irrational number** cannot be written as a ratio of two integers. As a decimal, it never terminates and never repeats. Famous examples:

- π, the ratio of a circle’s circumference to its diameter
- e, which appears in continuous compounding and in many other places
- √2
- φ, the golden ratio

The square root of any number that is not a perfect square is irrational. There is always at least one irrational number between any two rational numbers, so irrational numbers are not rare. The sum of a rational number and an irrational number is irrational, and the product of a nonzero rational number and an irrational number is irrational.

### Classifying numbers: rational & irrational

Which of these real numbers are irrational?

√8/2, π, 5.0, 0.325, 7.7̅, 8 1/2.

- √8 is irrational because 8 is not a perfect square. Dividing an irrational number by 2 still gives an irrational number, so √8/2 is irrational.
- π = 3.14159... never terminates and never repeats, so π is irrational.
- 5.0 = 5/1, so 5.0 is rational.
- 0.325 = 325/1000, so 0.325 is rational.
- 7.7̅ is a repeating decimal, so it is rational.
- 8 1/2 = 17/2, so it is rational.

The only irrational numbers in the list are √8/2 and π.

---

## 2. Sums and products of rational and irrational numbers

### Proof: sum & product of two rationals is rational

Write two rational numbers as a/b and m/n, where a, b, m, and n are integers and the denominators are not 0.

The product is

a/b · m/n = (am)/(bn).

am and bn are integers, so the product is rational.

The sum uses a common denominator bn:

a/b + m/n = (an + bm)/(bn).

an + bm and bn are integers, so the sum is rational.

### Proof: product of rational & irrational is irrational

The video proves this by contradiction. Assume a rational number times an irrational number is rational:

a/b · x = m/n,

where a/b and m/n are rational and x is irrational. Multiply both sides by b/a:

x = (mb)/(na).

Then x would be a ratio of two integers, so x would be rational. That contradicts the assumption that x is irrational. Therefore a rational times an irrational is irrational. This is why 3π is irrational.

The proof multiplies by the reciprocal b/a, so the rational number is nonzero. Multiplying an irrational number by 0 gives 0, which is rational.

### Proof: sum of rational & irrational is irrational

Assume a rational plus an irrational is rational:

a/b + x = m/n.

Subtract a/b:

x = m/n - a/b = (mb - na)/(nb).

Then x would be a ratio of two integers, so x would be rational. That contradicts the assumption that x is irrational. Therefore a rational plus an irrational is irrational. This is why 1/2 + √2 is irrational.

### Sums and products of irrational numbers

If a and b are both irrational, their sum c = a + b might be rational or irrational. The given information is not enough to decide.

**Sums that are rational.** π and 1 - π are both irrational, but

π + (1 - π) = 1.

The same idea works with any irrational number:

√2 + (1 - √2) = 1, √2 + (1/2 - √2) = 1/2.

**Sums that are irrational.**

π + π = 2π, π + √2.

Both of these are irrational.

**Products.** If a and b are both irrational, their product might be rational or irrational.

1/π · π = 1, 1/√2 · √2 = 1, √2 · √2 = 2.

These products are rational. By contrast,

π · π = π²

is irrational. Squaring an irrational number does not always give an irrational number, as √2 · √2 = 2 shows.

### Worked example: rational vs. irrational expressions

Classify each expression.

**9 + √45.** 9 is rational. Rewrite the square root:

√45 = √(9 · 5) = √9 · √5 = 3√5.

√5 is irrational, 3√5 is irrational, and 9 + 3√5 is irrational.

**√45/(3√5).**

√45/(3√5) = (√(9 · 5))/(3√5) = (3√5)/(3√5) = 1.

The expression equals 1, which is rational.

**3√9.** The principal square root of 9 is 3, so 3√9 = 9, which is rational.

### Worked example: rational vs. irrational expressions (unknowns)

**Both rational.** Let a and b be rational, with b ≠ 0. Write a = m/n and b = p/q. Then

a/b = (m/n)/(p/q) = m/n · q/p = (mq)/(np).

So a/b is rational.

**Both irrational.** Let a and b be irrational. Then a/b can go either way:

(2√2)/√2 = 2,

which is rational, while

√2/√7 = √(2/7)

is irrational, because 2/7 is not a perfect square.

**Nonzero rational times √8.** Let a be a nonzero rational number.

√8 = √(4 · 2) = 2√2,

which is irrational. The product of a nonzero rational number and an irrational number is irrational, so a√8 is irrational.

**Rational plus irrational.** Let a be irrational. Then -24 + a is irrational. For example, if a = -π, then -24 + a = -24 - π. If a = √2, then -24 + √2. Adding a rational number to an irrational number gives an irrational number.

---

## 3. Proofs concerning irrational numbers

### Proof: √2 is irrational

Assume √2 is rational. Then it can be written as an irreducible fraction

√2 = a/b,

where a and b are integers with no common factor other than 1.

Square both sides and multiply by b²:

2 = a²/b² ⇒ 2b² = a².

So a² is even. If a were odd, a² would be odd, so a must be even. Write a = 2k:

2b² = (2k)² = 4k² ⇒ b² = 2k².

So b² is even, and therefore b is even.

Now both a and b are even, so they share the factor 2. That contradicts the assumption that a/b is irreducible. Therefore √2 is irrational.

### Proof: square roots of prime numbers are irrational

Let p be prime. Assume √p is rational and write it as an irreducible fraction:

√p = a/b.

Then

p = a²/b² ⇒ b² p = a².

So a² is a multiple of p. Write a as a product of primes. The prime factorization of a² is the same list of primes, each appearing twice. Since p is prime and divides a², p must appear in that list, so p also divides a. Write a = kp:

b² p = (kp)² = k² p² ⇒ b² = k² p.

So b² is a multiple of p, and therefore b is a multiple of p.

Now both a and b are multiples of p, so a/b can be reduced. That contradicts the assumption that the fraction is irreducible. Therefore √p is irrational. In particular, √3, √5, √7, and √11 are irrational.

### Proof: there is an irrational number between any two rational numbers

Let r₁ and r₂ be rational, with r₂ > r₁.

Start with an irrational number between 0 and 1:

0 < 1/√2 < 1.

1/√2 = √2/2 ≈ 0.70710678118..., and this decimal does not repeat.

The distance from r₁ to r₂ is r₂ - r₁ > 0. Multiply the inequality by r₂ - r₁:

0 < 1/√2(r₂ - r₁) < r₂ - r₁.

Add r₁ to every part:

r₁ < r₁ + 1/√2(r₂ - r₁) < r₂.

The middle number is irrational: 1/√2 is irrational, r₂ - r₁ is a nonzero rational, their product is irrational, and adding the rational number r₁ keeps the result irrational. So every pair of rational numbers has an irrational number between them.

### Irrational numbers: FAQ

**What is an irrational number?** A real number that cannot be written as a ratio of two integers. Irrational numbers often appear as non-terminating, non-repeating decimals.

**Where do they show up?** π is used with circles. √2 is used with right triangles.

**How can we tell?** If the number can be written as a fraction of two integers, it is rational. Otherwise it is irrational.

**Adding and multiplying.** The sum or product of two rational numbers is rational. The sum of a rational number and an irrational number is irrational. The product of a nonzero rational number and an irrational number is irrational.

**Two irrational numbers.** The sum or product of two irrational numbers can be rational or irrational. For example,

√2 + √18 = 4√2

is irrational, while

√2 + (-√2) = 0

is rational. Likewise,

√2 · √2 = 2

is rational.
