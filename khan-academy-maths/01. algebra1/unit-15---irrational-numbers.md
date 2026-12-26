# Unit 15: Irrational numbers

These notes follow the Khan Academy Algebra 1 unit [Irrational numbers](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:irrational-numbers). Each section matches a Learn video or article, and the worked examples are the ones used in those lessons.

Khan Academy’s unit description: what it means for a number to be irrational.

---

## 1. Irrational numbers

### Intro to rational & irrational numbers

A **rational number** can be written as the ratio of two integers.

Every integer is rational. \(1\) can be written as \(\dfrac{1}{1}\), \(\dfrac{-2}{-2}\), or \(\dfrac{10{,}000}{10{,}000}\). \(-7\) can be written as \(\dfrac{-7}{1}\), \(\dfrac{7}{-1}\), or \(\dfrac{-14}{2}\).

A terminating decimal is rational. \(3.75\) can be written as

\[
\frac{375}{100} = \frac{750}{200} = 3\frac{3}{4} = \frac{15}{4} = \frac{-30}{-8}.
\]

A repeating decimal is rational. \(0.\overline{3} = \dfrac{1}{3}\), and \(0.\overline{6} = \dfrac{2}{3}\). Any decimal that eventually repeats, even if the repeating block is long, can be written as a ratio of two integers.

An **irrational number** cannot be written as a ratio of two integers. As a decimal, it never terminates and never repeats. Famous examples:

- \(\pi\), the ratio of a circle’s circumference to its diameter
- \(e\), which appears in continuous compounding and in many other places
- \(\sqrt{2}\)
- \(\varphi\), the golden ratio

The square root of any number that is not a perfect square is irrational. There is always at least one irrational number between any two rational numbers, so irrational numbers are not rare. The sum of a rational number and an irrational number is irrational, and the product of a nonzero rational number and an irrational number is irrational.

### Classifying numbers: rational & irrational

Which of these real numbers are irrational?

\[
\frac{\sqrt{8}}{2}, \quad \pi, \quad 5.0, \quad 0.325, \quad 7.\overline{7}, \quad 8\frac{1}{2}.
\]

- \(\sqrt{8}\) is irrational because \(8\) is not a perfect square. Dividing an irrational number by \(2\) still gives an irrational number, so \(\dfrac{\sqrt{8}}{2}\) is irrational.
- \(\pi = 3.14159\ldots\) never terminates and never repeats, so \(\pi\) is irrational.
- \(5.0 = \dfrac{5}{1}\), so \(5.0\) is rational.
- \(0.325 = \dfrac{325}{1000}\), so \(0.325\) is rational.
- \(7.\overline{7}\) is a repeating decimal, so it is rational.
- \(8\frac{1}{2} = \dfrac{17}{2}\), so it is rational.

The only irrational numbers in the list are \(\dfrac{\sqrt{8}}{2}\) and \(\pi\).

---

## 2. Sums and products of rational and irrational numbers

### Proof: sum & product of two rationals is rational

Write two rational numbers as \(\dfrac{a}{b}\) and \(\dfrac{m}{n}\), where \(a\), \(b\), \(m\), and \(n\) are integers and the denominators are not \(0\).

The product is

\[
\frac{a}{b} \cdot \frac{m}{n} = \frac{am}{bn}.
\]

\(am\) and \(bn\) are integers, so the product is rational.

The sum uses a common denominator \(bn\):

\[
\frac{a}{b} + \frac{m}{n} = \frac{an + bm}{bn}.
\]

\(an + bm\) and \(bn\) are integers, so the sum is rational.

### Proof: product of rational & irrational is irrational

The video proves this by contradiction. Assume a rational number times an irrational number is rational:

\[
\frac{a}{b} \cdot x = \frac{m}{n},
\]

where \(\dfrac{a}{b}\) and \(\dfrac{m}{n}\) are rational and \(x\) is irrational. Multiply both sides by \(\dfrac{b}{a}\):

\[
x = \frac{mb}{na}.
\]

Then \(x\) would be a ratio of two integers, so \(x\) would be rational. That contradicts the assumption that \(x\) is irrational. Therefore a rational times an irrational is irrational. This is why \(3\pi\) is irrational.

The proof multiplies by the reciprocal \(\dfrac{b}{a}\), so the rational number is nonzero. Multiplying an irrational number by \(0\) gives \(0\), which is rational.

### Proof: sum of rational & irrational is irrational

Assume a rational plus an irrational is rational:

\[
\frac{a}{b} + x = \frac{m}{n}.
\]

Subtract \(\dfrac{a}{b}\):

\[
x = \frac{m}{n} - \frac{a}{b} = \frac{mb - na}{nb}.
\]

Then \(x\) would be a ratio of two integers, so \(x\) would be rational. That contradicts the assumption that \(x\) is irrational. Therefore a rational plus an irrational is irrational. This is why \(\dfrac{1}{2} + \sqrt{2}\) is irrational.

### Sums and products of irrational numbers

If \(a\) and \(b\) are both irrational, their sum \(c = a + b\) might be rational or irrational. The given information is not enough to decide.

**Sums that are rational.** \(\pi\) and \(1 - \pi\) are both irrational, but

\[
\pi + (1 - \pi) = 1.
\]

The same idea works with any irrational number:

\[
\sqrt{2} + \bigl(1 - \sqrt{2}\bigr) = 1, \qquad \sqrt{2} + \bigl(\tfrac{1}{2} - \sqrt{2}\bigr) = \tfrac{1}{2}.
\]

**Sums that are irrational.**

\[
\pi + \pi = 2\pi, \qquad \pi + \sqrt{2}.
\]

Both of these are irrational.

**Products.** If \(a\) and \(b\) are both irrational, their product might be rational or irrational.

\[
\frac{1}{\pi} \cdot \pi = 1, \qquad \frac{1}{\sqrt{2}} \cdot \sqrt{2} = 1, \qquad \sqrt{2} \cdot \sqrt{2} = 2.
\]

These products are rational. By contrast,

\[
\pi \cdot \pi = \pi^2
\]

is irrational. Squaring an irrational number does not always give an irrational number, as \(\sqrt{2} \cdot \sqrt{2} = 2\) shows.

### Worked example: rational vs. irrational expressions

Classify each expression.

**\(9 + \sqrt{45}\).** \(9\) is rational. Rewrite the square root:

\[
\sqrt{45} = \sqrt{9 \cdot 5} = \sqrt{9} \cdot \sqrt{5} = 3\sqrt{5}.
\]

\(\sqrt{5}\) is irrational, \(3\sqrt{5}\) is irrational, and \(9 + 3\sqrt{5}\) is irrational.

**\(\dfrac{\sqrt{45}}{3\sqrt{5}}\).**

\[
\frac{\sqrt{45}}{3\sqrt{5}} = \frac{\sqrt{9 \cdot 5}}{3\sqrt{5}} = \frac{3\sqrt{5}}{3\sqrt{5}} = 1.
\]

The expression equals \(1\), which is rational.

**\(3\sqrt{9}\).** The principal square root of \(9\) is \(3\), so \(3\sqrt{9} = 9\), which is rational.

### Worked example: rational vs. irrational expressions (unknowns)

**Both rational.** Let \(a\) and \(b\) be rational, with \(b \neq 0\). Write \(a = \dfrac{m}{n}\) and \(b = \dfrac{p}{q}\). Then

\[
\frac{a}{b} = \frac{m/n}{p/q} = \frac{m}{n} \cdot \frac{q}{p} = \frac{mq}{np}.
\]

So \(\dfrac{a}{b}\) is rational.

**Both irrational.** Let \(a\) and \(b\) be irrational. Then \(\dfrac{a}{b}\) can go either way:

\[
\frac{2\sqrt{2}}{\sqrt{2}} = 2,
\]

which is rational, while

\[
\frac{\sqrt{2}}{\sqrt{7}} = \sqrt{\frac{2}{7}}
\]

is irrational, because \(\dfrac{2}{7}\) is not a perfect square.

**Nonzero rational times \(\sqrt{8}\).** Let \(a\) be a nonzero rational number.

\[
\sqrt{8} = \sqrt{4 \cdot 2} = 2\sqrt{2},
\]

which is irrational. The product of a nonzero rational number and an irrational number is irrational, so \(a\sqrt{8}\) is irrational.

**Rational plus irrational.** Let \(a\) be irrational. Then \(-24 + a\) is irrational. For example, if \(a = -\pi\), then \(-24 + a = -24 - \pi\). If \(a = \sqrt{2}\), then \(-24 + \sqrt{2}\). Adding a rational number to an irrational number gives an irrational number.

---

## 3. Proofs concerning irrational numbers

### Proof: \(\sqrt{2}\) is irrational

Assume \(\sqrt{2}\) is rational. Then it can be written as an irreducible fraction

\[
\sqrt{2} = \frac{a}{b},
\]

where \(a\) and \(b\) are integers with no common factor other than \(1\).

Square both sides and multiply by \(b^2\):

\[
2 = \frac{a^2}{b^2} \implies 2b^2 = a^2.
\]

So \(a^2\) is even. If \(a\) were odd, \(a^2\) would be odd, so \(a\) must be even. Write \(a = 2k\):

\[
2b^2 = (2k)^2 = 4k^2 \implies b^2 = 2k^2.
\]

So \(b^2\) is even, and therefore \(b\) is even.

Now both \(a\) and \(b\) are even, so they share the factor \(2\). That contradicts the assumption that \(\dfrac{a}{b}\) is irreducible. Therefore \(\sqrt{2}\) is irrational.

### Proof: square roots of prime numbers are irrational

Let \(p\) be prime. Assume \(\sqrt{p}\) is rational and write it as an irreducible fraction:

\[
\sqrt{p} = \frac{a}{b}.
\]

Then

\[
p = \frac{a^2}{b^2} \implies b^2 p = a^2.
\]

So \(a^2\) is a multiple of \(p\). Write \(a\) as a product of primes. The prime factorization of \(a^2\) is the same list of primes, each appearing twice. Since \(p\) is prime and divides \(a^2\), \(p\) must appear in that list, so \(p\) also divides \(a\). Write \(a = kp\):

\[
b^2 p = (kp)^2 = k^2 p^2 \implies b^2 = k^2 p.
\]

So \(b^2\) is a multiple of \(p\), and therefore \(b\) is a multiple of \(p\).

Now both \(a\) and \(b\) are multiples of \(p\), so \(\dfrac{a}{b}\) can be reduced. That contradicts the assumption that the fraction is irreducible. Therefore \(\sqrt{p}\) is irrational. In particular, \(\sqrt{3}\), \(\sqrt{5}\), \(\sqrt{7}\), and \(\sqrt{11}\) are irrational.

### Proof: there is an irrational number between any two rational numbers

Let \(r_1\) and \(r_2\) be rational, with \(r_2 > r_1\).

Start with an irrational number between \(0\) and \(1\):

\[
0 < \frac{1}{\sqrt{2}} < 1.
\]

\(\dfrac{1}{\sqrt{2}} = \dfrac{\sqrt{2}}{2} \approx 0.70710678118\ldots\), and this decimal does not repeat.

The distance from \(r_1\) to \(r_2\) is \(r_2 - r_1 > 0\). Multiply the inequality by \(r_2 - r_1\):

\[
0 < \frac{1}{\sqrt{2}}(r_2 - r_1) < r_2 - r_1.
\]

Add \(r_1\) to every part:

\[
r_1 < r_1 + \frac{1}{\sqrt{2}}(r_2 - r_1) < r_2.
\]

The middle number is irrational: \(\dfrac{1}{\sqrt{2}}\) is irrational, \(r_2 - r_1\) is a nonzero rational, their product is irrational, and adding the rational number \(r_1\) keeps the result irrational. So every pair of rational numbers has an irrational number between them.

### Irrational numbers: FAQ

**What is an irrational number?** A real number that cannot be written as a ratio of two integers. Irrational numbers often appear as non-terminating, non-repeating decimals.

**Where do they show up?** \(\pi\) is used with circles. \(\sqrt{2}\) is used with right triangles.

**How can we tell?** If the number can be written as a fraction of two integers, it is rational. Otherwise it is irrational.

**Adding and multiplying.** The sum or product of two rational numbers is rational. The sum of a rational number and an irrational number is irrational. The product of a nonzero rational number and an irrational number is irrational.

**Two irrational numbers.** The sum or product of two irrational numbers can be rational or irrational. For example,

\[
\sqrt{2} + \sqrt{18} = 4\sqrt{2}
\]

is irrational, while

\[
\sqrt{2} + \bigl(-\sqrt{2}\bigr) = 0
\]

is rational. Likewise,

\[
\sqrt{2} \cdot \sqrt{2} = 2
\]

is rational.
