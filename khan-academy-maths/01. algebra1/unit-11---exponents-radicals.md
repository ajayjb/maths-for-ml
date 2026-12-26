# Unit 11: Exponents & radicals

These notes follow the Khan Academy Algebra 1 unit [Exponents & radicals](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:rational-exponents-radicals). Each section matches a Learn video or article, and the worked examples are the ones used in those lessons.

Khan Academy’s unit description: review exponent rules, then go beyond square roots to higher-order roots such as the cube root.

---

## 1. Exponent properties review

### Multiplying & dividing powers (integer exponents)

For the same base, multiplying powers adds the exponents, and dividing powers subtracts the exponents.

**Example 1.** \(4^{-3} \cdot 4^5\).

\[
4^{-3} \cdot 4^5 = 4^{-3 + 5} = 4^2.
\]

Why this works:

\[
4^{-3} = \frac{1}{4 \cdot 4 \cdot 4}, \qquad 4^5 = 4 \cdot 4 \cdot 4 \cdot 4 \cdot 4.
\]

The product has five 4s in the numerator and three 4s in the denominator. Three cancel, leaving two 4s, which is \(4^2\).

**Example 2.** \(a^{-4} \cdot a^2\).

\[
a^{-4} \cdot a^2 = a^{-4 + 2} = a^{-2}.
\]

Written as a product of factors,

\[
a^{-4} \cdot a^2 = \frac{1}{a \cdot a \cdot a \cdot a} \cdot a \cdot a = \frac{1}{a \cdot a} = a^{-2}.
\]

**Example 3.** \(\dfrac{12^{-7}}{12^{-5}}\).

\[
12^{-7} \div 12^{-5} = 12^{-7 - (-5)} = 12^{-7 + 5} = 12^{-2}.
\]

Dividing by \(12^{-5}\) is the same as multiplying by \(12^5\), which returns to the product rule.

**Example 4.** \(\dfrac{x^{-20}}{x^5}\).

\[
\frac{x^{-20}}{x^5} = x^{-20 - 5} = x^{-25}.
\]

Dividing by \(x^5\) is the same as multiplying by \(x^{-5}\):

\[
x^{-20} \cdot x^{-5} = x^{-25}.
\]

### Powers of products & quotients (integer exponents)

A power of a product is the product of the powers. A power of a quotient is the quotient of the powers. A power of a power multiplies the exponents.

**Example 1.** \(\bigl(3^{-8} \cdot 7^3\bigr)^{-2}\).

\[
\bigl(3^{-8} \cdot 7^3\bigr)^{-2} = \bigl(3^{-8}\bigr)^{-2} \cdot \bigl(7^3\bigr)^{-2} = 3^{(-8)(-2)} \cdot 7^{3(-2)} = 3^{16} \cdot 7^{-6}.
\]

This can also be written

\[
\frac{3^{16}}{7^6}.
\]

Another route: rewrite \(3^{-8} \cdot 7^3\) as \(\dfrac{7^3}{3^8}\), then raise that quotient to \(-2\). The result is the same.

**Example 2.** \(\bigl(a^{-2} \cdot 8^7\bigr)^2\).

\[
\bigl(a^{-2} \cdot 8^7\bigr)^2 = \bigl(a^{-2}\bigr)^2 \cdot \bigl(8^7\bigr)^2 = a^{-4} \cdot 8^{14}.
\]

Raising \(8^7\) to the second power means multiplying \(8^7\) by itself, so the exponents add: \(7 + 7 = 14\). Multiplying the exponents is the same idea.

**Example 3.** \(\left(\dfrac{2^{-10}}{4^2}\right)^7\).

\[
\left(\frac{2^{-10}}{4^2}\right)^7 = \frac{(2^{-10})^7}{(4^2)^7} = \frac{2^{-70}}{4^{14}}.
\]

Because \(4 = 2^2\),

\[
4^{14} = (2^2)^{14} = 2^{28},
\]

so

\[
\frac{2^{-70}}{4^{14}} = \frac{2^{-70}}{2^{28}} = 2^{-70 - 28} = 2^{-98}.
\]

---

## 2. Radicals

### Intro to square roots

If \(3^2 = 9\), then the square root of 9 asks: what number times itself equals 9?

\[
\sqrt{9} = 3.
\]

Likewise,

\[
4^2 = 16 \implies \sqrt{16} = 4, \qquad 5^2 = 25 \implies \sqrt{25} = 5.
\]

\((-3)^2\) is also 9, and \((-4)^2\) is also 16. The radical symbol by itself means the **principal**, or nonnegative, square root. The negative square root of 9 is written \(-\sqrt{9} = -3\).

Squaring both sides of \(-\sqrt{9} = -3\) gives \(9 = 9\).

The equation \(\sqrt{9} = x\) has only one solution, \(x = 3\). The equation \(x^2 = 9\) has two solutions, \(x = 3\) and \(x = -3\). Writing \(\pm \sqrt{9} = x\) allows both values.

### Understanding square roots

Find \(\sqrt{100}\). The symbol means the positive square root: the positive number that, multiplied by itself, gives 100.

\(9 \cdot 9 = 81\), which is too small. \(10 \cdot 10 = 100\). So

\[
\sqrt{100} = \sqrt{10 \cdot 10} = 10.
\]

The same fact can be written \(10^2 = 100\).

### Square root of a decimal

Solve \(p^2 = 0.81\).

Because a square is never negative, \(p\) can be positive or negative:

\[
p = \pm \sqrt{0.81}.
\]

If the equation were \(p^2 = 81\), then \(9^2 = 81\). The number \(0.81\) has two digits after the decimal, so a number with one digit after the decimal, squared, can produce it:

\[
0.9^2 = 0.9 \cdot 0.9.
\]

\(9 \cdot 9 = 81\), and there are two decimal places in the product, so \(0.9 \cdot 0.9 = 0.81\). Also, \((-0.9)^2 = 0.81\). Therefore

\[
p = \pm 0.9,
\]

or \(p = 0.9\) or \(p = -0.9\).

### Intro to cube roots

A square root undoes squaring. If a square has area \(x\), each side has length \(\sqrt{x}\).

A cube with side length 2 has volume \(2 \cdot 2 \cdot 2 = 2^3 = 8\). If a cube has volume 8, each side has length equal to the **cube root** of 8:

\[
x^3 = 8 \qquad \text{or} \qquad x = \sqrt[3]{8}.
\]

The little 3 in the radical means cube root. A square root is a radical with no index, or with a 2 that is usually omitted.

**Example.** \(\sqrt[3]{27} = x\) means \(x^3 = 27\). Since \(3 \cdot 3 \cdot 3 = 27\), \(x = 3\).

**Negative radicand.** \(\sqrt[3]{-64} = x\) means \(x^3 = -64\).

\[
(-4)(-4)(-4) = -64,
\]

so \(\sqrt[3]{-64} = -4\). A cube root of a negative number is defined, unlike a square root of a negative number in the real numbers.

**Prime factorization.** \(\sqrt[3]{125}\):

\[
125 = 5 \cdot 25 = 5 \cdot 5 \cdot 5 = 5^3,
\]

so \(\sqrt[3]{125} = 5\). For a much larger number there is no shortcut as simple as multiplying or dividing.

### 5th roots

If \(x = \sqrt[5]{32}\), then \(x^5 = 32\). Find a number that, multiplied by itself five times, gives 32.

**Example 1.** Factor 32:

\[
32 = 2 \cdot 16 = 2 \cdot 2 \cdot 8 = 2 \cdot 2 \cdot 2 \cdot 4 = 2 \cdot 2 \cdot 2 \cdot 2 \cdot 2 = 2^5.
\]

So

\[
\sqrt[5]{32} = \sqrt[5]{2^5} = 2.
\]

**Example 2.** \(\sqrt[5]{243}\).

243 is not divisible by 2. The digits add to \(2 + 4 + 3 = 9\), which is divisible by 3, so 243 is divisible by 3:

\[
243 = 3 \cdot 81.
\]

Then \(81 = 3 \cdot 27\), \(27 = 3 \cdot 9\), and \(9 = 3 \cdot 3\), so

\[
243 = 3^5, \qquad \sqrt[5]{243} = 3.
\]

Trial and error also works when an integer answer is expected:

\[
1^5 = 1, \quad 2^5 = 32, \quad 3^5 = 243, \quad 4^5 = 1024.
\]

Since \(3^5 = 243\), the fifth root is 3. Decimal answers are harder without a calculator. (The video says “10,024” at one point; the written value is \(4^5 = 1024\).)

### Higher order roots

To find the \(n\)th root of \(x\), find a number whose \(n\)th power is \(x\).

- \(3^2 = 9\), so \(\sqrt{9} = 3\).
- \(2^3 = 8\), so \(\sqrt[3]{8} = 2\).
- \(3^4 = 81\), so \(\sqrt[4]{81} = 3\).

**Problem.** \(\sqrt[4]{16}\). Which number to the 4th power equals 16?

\[
2^4 = 2 \cdot 2 \cdot 2 \cdot 2 = 16, \qquad \sqrt[4]{16} = 2.
\]

**Problem.** \(\sqrt[5]{32} = 2\), because \(2^5 = 32\).

**Problem.** \(\sqrt[5]{243} = 3\), because \(3^5 = 243\).

The same idea defines 6th roots, 7th roots, and so on. For example, \(3^6 = 729\), so \(\sqrt[6]{729} = 3\).

**Problem.** \(\sqrt[7]{128}\). Which number to the 7th power equals 128?

\[
2^7 = 2 \cdot 2 \cdot 2 \cdot 2 \cdot 2 \cdot 2 \cdot 2 = 128, \qquad \sqrt[7]{128} = 2.
\]

---

## 3. Simplifying square roots

### Simplifying square roots

Simplify \(5\sqrt{117}\).

117 is not an obvious perfect square. It is odd, so it is not divisible by 2. The digits add to \(1 + 1 + 7 = 9\), so 117 is divisible by 3:

\[
117 = 3 \cdot 39, \qquad 39 = 3 \cdot 13.
\]

So

\[
5\sqrt{117} = 5\sqrt{3 \cdot 3 \cdot 13} = 5\sqrt{3 \cdot 3} \cdot \sqrt{13} = 5 \cdot 3 \cdot \sqrt{13} = 15\sqrt{13}.
\]

Simplify \(3\sqrt{26}\).

\[
26 = 2 \cdot 13.
\]

Both 2 and 13 are prime, and neither appears twice. There is no perfect-square factor, so \(3\sqrt{26}\) is already simplified. By contrast, \(117 = 9 \cdot 13\), and 9 is a perfect square.

### Simplifying square roots (variables)

Simplify \(3\sqrt{500x^3}\).

\[
3\sqrt{500x^3} = 3\sqrt{500} \cdot \sqrt{x^3}.
\]

Rewrite \(500 = 100 \cdot 5 = 10^2 \cdot 5\) and \(x^3 = x^2 \cdot x\):

\[
3\sqrt{10^2 \cdot 5} \cdot \sqrt{x^2 \cdot x} = 3\sqrt{10^2} \cdot \sqrt{5} \cdot \sqrt{x^2} \cdot \sqrt{x}.
\]

The principal square root of \(10^2\) is 10. The principal square root of \(x^2\) is \(|x|\), because \(x\) might be negative:

\[
3 \cdot 10 \cdot |x| \cdot \sqrt{5} \cdot \sqrt{x} = 30|x|\sqrt{5x}.
\]

If the expression is restricted to real numbers, then \(x^3\) must be nonnegative for the square root to be defined, so \(x \ge 0\). In that case \(|x| = x\), and the simplified form is

\[
30x\sqrt{5x}.
\]

If negative inputs were allowed through complex numbers, the absolute value would stay.

### Simplifying square-root expressions

**Example 1.** \(2\sqrt{7x} \cdot 3\sqrt{14x^2}\).

\[
2\sqrt{7x} \cdot 3\sqrt{14x^2} = 6\sqrt{7x \cdot 14x^2}.
\]

Keep the factors visible: \(14 = 2 \cdot 7\). Then \(7 \cdot 7 = 49\) is a perfect square, and \(x^2\) is a perfect square:

\[
6\sqrt{49x^2 \cdot 2x} = 6\sqrt{49x^2} \cdot \sqrt{2x} = 6 \cdot 7x \cdot \sqrt{2x} = 42x\sqrt{2x}.
\]

**Example 2.** \(\sqrt{2a} \cdot \sqrt{14a^3} \cdot \sqrt{5a}\).

\[
\sqrt{2a \cdot 14a^3 \cdot 5a} = \sqrt{2 \cdot 2 \cdot 7 \cdot 5 \cdot a^5}.
\]

The perfect squares are \(2 \cdot 2 = 4\) and \(a^4\), since \(a^5 = a^4 \cdot a\):

\[
\sqrt{4a^4 \cdot 35a} = \sqrt{4} \cdot \sqrt{a^4} \cdot \sqrt{35a} = 2a^2\sqrt{35a}.
\]

**Example 3.** \(\sqrt{72x^3z^3}\).

\[
72 = 36 \cdot 2, \qquad x^3 = x^2 \cdot x, \qquad z^3 = z^2 \cdot z.
\]

\[
\sqrt{72x^3z^3} = \sqrt{36x^2z^2 \cdot 2xz} = \sqrt{36} \cdot \sqrt{x^2} \cdot \sqrt{z^2} \cdot \sqrt{2xz} = 6xz\sqrt{2xz}.
\]

### Simplifying square roots review

Simplifying a square root means rewriting it so that no perfect square remains inside the radical. For example, \(\sqrt{75} = 5\sqrt{3}\).

**Example.** \(\sqrt{75}\).

\[
75 = 5 \cdot 5 \cdot 3 = 5^2 \cdot 3,
\]

\[
\sqrt{75} = \sqrt{5^2 \cdot 3} = \sqrt{5^2} \cdot \sqrt{3} = 5\sqrt{3}.
\]

**Practice.** \(\sqrt{12}\).

\[
12 = 2 \cdot 2 \cdot 3 = 2^2 \cdot 3, \qquad \sqrt{12} = 2\sqrt{3}.
\]

**Variables.** Simplify \(\sqrt{54x^7}\).

\[
54 = 3 \cdot 3 \cdot 3 \cdot 2 = 3^2 \cdot 6, \qquad x^7 = (x^3)^2 \cdot x.
\]

\[
\sqrt{54x^7} = \sqrt{3^2 \cdot 6 \cdot (x^3)^2 \cdot x} = 3x^3\sqrt{6x}.
\]

**Practice.** \(\sqrt{20x^8}\).

\[
20 = 2^2 \cdot 5, \qquad x^8 = (x^4)^2,
\]

\[
\sqrt{20x^8} = 2x^4\sqrt{5}.
\]

**Product.** Simplify \(2\sqrt{7x} \cdot 3\sqrt{14x^2}\).

\[
2\sqrt{7x} \cdot 3\sqrt{14x^2} = 6\sqrt{98x^3} = 6\sqrt{7^2 \cdot x^2 \cdot 2x} = 42x\sqrt{2x}.
\]

This is the same product worked in the video above.

### Exponents & radicals: FAQ

**Exponent properties.**

- Product: \(x^a \cdot x^b = x^{a+b}\). Example: \(x^2 \cdot x^3 = x^5\).
- Power: \((x^a)^b = x^{ab}\). Example: \((x^2)^3 = x^6\).
- Quotient: \(\dfrac{x^a}{x^b} = x^{a-b}\). Example: \(\dfrac{x^5}{x^2} = x^3\).
- Zero exponent: \(x^0 = 1\). Example: \(7^0 = 1\).

**Radicals.** A radical writes a root. \(\sqrt{81}\) is the number that multiplies by itself to give 81, which is 9. \(\sqrt[3]{8}\) is the number that multiplies by itself three times to give 8, which is 2.

**Simplifying square roots.** Factor the radicand and pull out perfect squares. For example,

\[
\sqrt{50} = \sqrt{25 \cdot 2} = \sqrt{25} \cdot \sqrt{2} = 5\sqrt{2}.
\]
