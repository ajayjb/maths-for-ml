# Unit 1: Algebra Foundations

These notes follow the Khan Academy Algebra 1 unit [Algebra foundations](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:foundation-algebra). Each section matches a lesson video or article, and the worked examples are the ones used in those lessons.

---

## 1. Overview and history of algebra

### Origins of algebra

The word **algebra** comes from the title of a book written around 820 CE by the Persian mathematician **Muhammad ibn Musa al-Khwarizmi**, who lived in Baghdad:

*Al-Kitab al-mukhtasar fi hisab al-jabr wal-muqabala*

The English title is roughly *The Compendious Book on Calculation by Completion and Balancing*.

- *Al-kitab* means “the book.”
- *Hisab* means “calculation.”
- **Al-jabr** means restoration or completion. In the book it referred to moving a term from one side of an equation to the other.
- **Wal-muqabala** means balancing.

That book is important for two reasons: it is the source of the word algebra, and it treated equation-solving as a general method, including the idea of keeping an equation balanced, instead of as a pile of one-off puzzles.

Al-Khwarizmi was not the first person to do algebra. The earliest surviving records are Babylonian stone tablets from around 2000 BCE, in Mesopotamia. Later major contributors include:

- **Diophantus** of Alexandria, around 200–300 CE, often called a father of algebra in Western histories. He focused more on particular problems.
- **Brahmagupta** in India, around 600 CE.
- **Al-Khwarizmi**, who is credited with the name and with treating algebra more abstractly.

### Abstract-ness

**Abstract** means taking the essence of something and leaving the particular physical details behind. The word can be an adjective (“an abstract idea”), a verb (“to abstract an idea”), or a noun (“the abstract of a paper”).

A cube is a useful picture of this. A die, a Rubik’s cube, and a box can all look like cubes, but none of them is a perfect geometric cube. The **abstract cube** is the idea: equal edges, square faces, right angles.

The same thing happens with language and numbers. The word “dog” stands for the shared idea of many different animals. The numeral `5`, five tally marks, and the Roman numeral `V` are different symbols for the same abstract quantity.

Algebra is abstract in this sense. Before algebra you mostly work with specific numbers. In algebra, some of those numbers are replaced by symbols, and the same arithmetic rules still apply.

### The beauty of algebra

Galileo wrote that the universe is a book written in the language of mathematics. Algebra is one of the tools for reading that book: the same abstract relationship can show up in shopping, physics, finance, and computing.

**Start concrete.** A \$20 pair of pants is 30% off. The discount is

\[
0.30 \times 20 = 6.
\]

**Generalize the price.** Let \(x\) be the original price of any item. The discount on a 30% sale is

\[
0.30x.
\]

If \(x = 10\), the discount is \$3. If \(x = 100\), the discount is \$30.

**Generalize the percent.** Let \(p\) be the percent off, written as a decimal, and let \(x\) be the price. Then the discount \(y\) is

\[
y = px.
\]

The letters are only labels. You could have chosen other symbols, as long as you remember what each one means.

**The same equation in another subject.** Force equals mass times acceleration, \(F = ma\). If you rename force as \(y\), mass as \(p\), and acceleration as \(x\), you get the same relationship \(y = px\). Algebra lets you study the relationship itself, then apply what you learn wherever that relationship appears.

If \(y = px\), you can divide both sides by \(x\) (when \(x \ne 0\)) and get

\[
\frac{y}{x} = p.
\]

That manipulation is about the abstract equation. Its meaning depends on the application: in the sale example, \(p\) is the discount rate; in physics, the corresponding ratio is mass if \(y\) is force and \(x\) is acceleration.

### Intro to the coordinate plane

René Descartes connected algebra and geometry. An equation such as

\[
y = 2x - 1
\]

gives a rule for \(y\) once \(x\) is chosen.

| \(x\) | \(y = 2x - 1\) | Point |
| ---: | ---: | :--- |
| \(-2\) | \(-5\) | \((-2, -5)\) |
| \(-1\) | \(-3\) | \((-1, -3)\) |
| \(0\) | \(-1\) | \((0, -1)\) |
| \(1\) | \(1\) | \((1, 1)\) |
| \(2\) | \(3\) | \((2, 3)\) |

Descartes put the independent variable \(x\) on the horizontal axis and the dependent variable \(y\) on the vertical axis. Each pair becomes a point. The first number is the **\(x\)-coordinate**; the second is the **\(y\)-coordinate**. These are called **Cartesian coordinates**.

To plot \((-2, -5)\): start at the origin, move 2 left, then 5 down.

If you plot every possible \(x\), the points fill a straight line. Every point on that line is a solution of \(y = 2x - 1\). For example, \((1.5, 2)\) is on the line because \(2(1.5) - 1 = 2\).

That is why equations of this form are called **linear**: on the coordinate plane, their graph is a line. Later units study other equations whose graphs are curves.

The axis directions are conventions. The plane could have been labeled differently, but this is the convention used since Descartes. He is also associated with the habit of using \(x\), \(y\), and later \(z\) for variables.

### Why all the letters in algebra?

Letters are symbols. They are useful for two different jobs.

**An unknown.** In

\[
x + 3 = 10,
\]

\(x\) stands for a number you do not yet know. You could have written \(\square + 3 = 10\). The letter is just a convenient symbol.

**A relationship.** Suppose that whatever number you give, the result is that number plus 1:

- give 3, get 4
- give 5, get 6
- give 7.1, get 8.1

You cannot list every case. If \(x\) is the number you are given and \(y\) is the number you get back,

\[
y = x + 1
\]

describes every case at once.

The letters do not have to be \(x\) and \(y\). History made those letters common. Any symbols would work if everyone agreed on them.

---

## 2. Introduction to variables

### What is a variable?

A **variable** is a symbol that can stand for different values.

**Video example.** You earn \$10 per hour plus tips. The hour’s pay is

\[
10 + \text{tips}.
\]

Tips change from hour to hour, so “tips” is a variable.

- If tips are \$30, pay is \(10 + 30 = 40\).
- If tips are \$5, pay is \(10 + 5 = 15\).

Algebra usually uses a short symbol instead of a whole word. Let \(t\) be the tips:

\[
10 + t.
\]

- \(t = 30\) gives \(10 + 30 = 40\).
- \(t = 5\) gives \(10 + 5 = 15\).

The symbol does not have to be \(t\). It could be \(x\), or even a star. A variable is any symbol that represents a value that can vary.

### Why aren't we using the multiplication sign?

The most common variable is \(x\), and \(x\) looks like the arithmetic multiplication sign. Writing \(2 \times x\) is easy to misread.

Algebra uses three other ways to write “2 times \(x\)”:

1. \(2 \cdot x\) — the dot is raised, so it is not a decimal point
2. \(2(x)\)
3. \(2x\)

All three mean the same thing. You cannot write \(23\) for “2 times 3,” because that already means twenty-three. You can write \(2x\), because a number followed by a letter cannot be mistaken for a single two-digit number.

**Evaluate \(10 - 3y\) when \(y = 2\).**

\[
10 - 3 \cdot 2 = 10 - 6 = 4.
\]

Multiplication comes before subtraction.

**Evaluate \(7x - 4\) when \(x = 3\).**

\[
7 \cdot 3 - 4 = 21 - 4 = 17.
\]

### Evaluating an expression with one variable

**Video example.** A hospital raffle costs \(5t + 3\) dollars, where \(t\) is the number of tickets.

- \(t = 1\): \(5(1) + 3 = 8\)
- \(t = 8\): \(5(8) + 3 = 43\)
- \(t = 10\): \(5(10) + 3 = 53\)

Substitute first, then follow the order of operations: multiply before you add.

### Article: Evaluating expressions with one variable

To evaluate an expression, replace the variable with the given number and simplify.

**\(a + 4\) when \(a = 1\):** \(1 + 4 = 5\).

**\(a + 4\) when \(a = 5\):** \(5 + 4 = 9\).

**\(3x\) when \(x = 5\):** \(3 \cdot 5 = 15\).

**\(5 + 3e\) when \(e = 4\):**

\[
5 + 3 \cdot 4 = 5 + 12 = 17.
\]

A common mistake is to add first: \(5 + 3 = 8\), then \(8 \cdot 4 = 32\). That ignores the order of operations.

**Practice from the article.**

- \(9 - z\) when \(z = 4\): \(9 - 4 = 5\)
- \(e \cdot e - 5e\) when \(e = 5\): \(5 \cdot 5 - 5 \cdot 5 = 25 - 25 = 0\)
- \(\dfrac{8}{d} + 3\) when \(d = 4\): \(\dfrac{8}{4} + 3 = 2 + 3 = 5\)

---

## 3. Substitution and evaluating expressions

### Video: Evaluating expressions with two variables

Replace every variable with its given value, then simplify. Multiplication still comes before addition and subtraction. Addition and subtraction are done left to right.

**Evaluate \(a + b\) when \(a = 7\) and \(b = 2\).**

\[
7 + 2 = 9.
\]

**Evaluate \(xy - y + 3x\) when \(x = 3\) and \(y = 2\).**

\[
3 \cdot 2 - 2 + 3 \cdot 3 = 6 - 2 + 9.
\]

Left to right: \(6 - 2 = 4\), then \(4 + 9 = 13\).

Do **not** compute \(2 + 9\) first. That would be treating the expression as \(6 - (2 + 9) = -5\), which is a different expression.

### Article: Evaluating expressions with two variables

**Evaluate \(10 + 2p - 3r\) when \(p = 4\) and \(r = 5\).**

\[
10 + 2 \cdot 4 - 3 \cdot 5 = 10 + 8 - 15 = 3.
\]

**Practice.** Evaluate \(6a + 4b - 6\) when \(a = 1\) and \(b = 3\):

\[
6(1) + 4(3) - 6 = 6 + 12 - 6 = 12.
\]

Stopping at \(18\) means the \(-6\) was dropped.

### Video: fractions and decimals

**Evaluate \(7j + 5 - 8k\) when \(j = 0.5\) and \(k = 0.25\).**

\[
7(0.5) + 5 - 8(0.25) = 3.5 + 5 - 2 = 6.5.
\]

Here \(8 \times 0.25 = 2\), because \(0.25 = \dfrac{1}{4}\).

**Evaluate \(0.1m + 8 - 12n\) when \(m = 30\) and \(n = \dfrac{1}{4}\).**

\[
0.1(30) + 8 - 12\left(\frac{1}{4}\right) = 3 + 8 - 3 = 8.
\]

### Article: fractions and decimals

**Evaluate \(\dfrac{1}{3}a - 1 - \dfrac{1}{2}b\) when \(a = 12\) and \(b = 6\).**

\[
\frac{1}{3}(12) - 1 - \frac{1}{2}(6) = 4 - 1 - 3 = 0.
\]

**Practice.**

- \(\dfrac{3}{2}y - 3 + \dfrac{5}{3}z\) when \(y = 4\) and \(z = 3\):

\[
\frac{3}{2}(4) - 3 + \frac{5}{3}(3) = 6 - 3 + 5 = 8.
\]

- \(13 - 0.5w + 6x\) when \(w = 10\) and \(x = \dfrac{1}{2}\):

\[
13 - 0.5(10) + 6\left(\frac{1}{2}\right) = 13 - 5 + 3 = 11.
\]

Add and subtract left to right: \(13 - 5 = 8\), then \(8 + 3 = 11\).

---

## 4. Combining like terms

### Intro to combining like terms

**Video example.** 2 Chuck Norrises plus 3 Chuck Norrises is 5 Chuck Norrises. In algebra:

\[
2x + 3x = 5x.
\]

The numbers \(2\) and \(3\) are **coefficients**. To combine like terms, add the coefficients and keep the variable.

Unlike terms cannot be combined. 7 plums plus 2 plums is 9 plums, and that stays separate from the Chuck Norrises. Likewise,

\[
7y + 2x + 3x + 2y = 5x + 9y.
\]

Constants are their own like terms:

\[
2x + 1 + 7x + 5 = 9x + 6.
\]

You add \(2x + 7x = 9x\) and \(1 + 5 = 6\). You do not add \(2 + 1\).

### Combining like terms with negative coefficients and distribution

\(2(3x + 5)\) means two copies of \(3x + 5\):

\[
(3x + 5) + (3x + 5) = 2 \cdot 3x + 2 \cdot 5 = 6x + 10.
\]

That is the distributive property.

**Simplify \(7(3y - 5) - 2(10 + 4y)\).**

Distribute 7:

\[
7(3y - 5) = 21y - 35.
\]

Treat the subtraction as distributing \(-2\):

\[
-2(10 + 4y) = -20 - 8y.
\]

Now combine:

\[
21y - 35 - 20 - 8y = 13y - 55.
\]

If you distribute the 2 first, keep parentheses:

\[
7(3y - 5) - (20 + 8y).
\]

Without those parentheses, only the 20 would be subtracted.

### Combining like terms with negative coefficients

Like terms must match in both the variable **and** the exponent.

- \(y\), \(xy\), and \(y^2\) are different kinds of terms.
- If \(y = 3\) and \(x = 2\), then \(y = 3\), \(xy = 6\), and \(y^2 = 9\).

**Video expression** (reordered by type of term):

\[
-3y + 4xy - 4xy - 2x^2 + 2x + 3x^2 + 2y + y^2.
\]

- \(y\) terms: \(-3y + 2y = -y\)
- \(xy\) terms: \(4xy - 4xy = 0\), so they cancel
- \(x^2\) terms: \(-2x^2 + 3x^2 = x^2\)
- leftover: \(2x + y^2\)

Simplified form:

\[
-y + x^2 + 2x + y^2.
\]

The order of the final terms does not matter.

A minus sign in front of a term belongs to that term. In an **expression**, you do not “move a term to the other side and change its sign.” That language is for **equations**, which have an equals sign.

### Combining like terms with rational coefficients

**Example 1.** \(-5.55 - 8.55c + 4.35c\)

\[
-8.55c + 4.35c = -4.2c,
\]

so the expression simplifies to

\[
-5.55 - 4.2c.
\]

**Example 2.** \(\dfrac{2}{5}m - \dfrac{4}{5} - \dfrac{3}{5}m\)

\[
\frac{2}{5}m - \frac{3}{5}m - \frac{4}{5} = -\frac{1}{5}m - \frac{4}{5}.
\]

**Example 3.** \(2\left(\dfrac{1}{5}m - \dfrac{2}{5}\right) + \dfrac{3}{5}\)

\[
\frac{2}{5}m - \frac{4}{5} + \frac{3}{5} = \frac{2}{5}m - \frac{1}{5}.
\]

Subtracting a term is the same as adding its negative: \(-8.55c\) is a term whose coefficient is negative.

---

## 5. Equivalent expressions

Two expressions are **equivalent** if they have the same value for every allowed value of the variables. You show this by rewriting one expression until it matches the other, using combining like terms, the distributive property, or factoring.

**Video problem.** Which expressions are equivalent to

\[
x + 2y + x + 2?
\]

The two \(x\) terms combine, and the order of addition can be rearranged:

\[
x + x + 2y + 2 = 2x + 2y + 2.
\]

One choice is \(2x + 4y + 4\). That does not match \(2x + 2y + 2\), so it is not equivalent.

Another choice is \(2(x + y + 1)\). Factor 2 out of each term of \(2x + 2y + 2\):

\[
2x + 2y + 2 = 2(x + y + 1).
\]

Factoring is the reverse of distributing. Dividing each term by 2 leaves \(x\), \(y\), and \(1\). Because this factored form matches a choice, that choice is equivalent.

---

## 6. Division by zero

### Why dividing by zero is undefined

Division by zero is **undefined**: mathematicians never assigned it a value, because no value is consistent with the rest of arithmetic.

Try approaching zero with \(1\) in the numerator:

| Division | Result |
| :--- | ---: |
| \(1 / 0.1\) | \(10\) |
| \(1 / 0.01\) | \(100\) |
| \(1 / 0.000001\) | \(1{,}000{,}000\) |
| \(1 / (-0.1)\) | \(-10\) |
| \(1 / (-0.01)\) | \(-100\) |
| \(1 / (-0.000001)\) | \(-1{,}000{,}000\) |

From the positive side, the quotients grow toward positive infinity. From the negative side, they grow toward negative infinity. Those are opposite directions, so neither “positive infinity” nor “negative infinity” is a consistent definition. Infinity is not a real number anyway.

The same issue appears for \(7/0\), \(8/0\), and \(-1/0\).

### The problem with dividing zero by zero

Two conflicting patterns both look tempting.

**A number divided by itself is 1:**

\[
\frac{0.1}{0.1} = 1, \qquad \frac{0.001}{0.001} = 1, \qquad \frac{0.000001}{0.000001} = 1.
\]

That suggests \(0/0 = 1\).

**Zero divided by a nonzero number is 0:**

\[
\frac{0}{0.1} = 0, \qquad \frac{0}{0.001} = 0, \qquad \frac{0}{0.000001} = 0.
\]

That suggests \(0/0 = 0\).

Both arguments are equally strong, and they disagree. So \(0/0\) is left undefined. In more advanced math it is called **indeterminate**.

### Undefined and indeterminate expressions

Division is defined so that it undoes multiplication:

\[
\frac{x}{y} \cdot y = x \qquad (y \ne 0).
\]

Also, any number times 0 is 0.

**Nonzero divided by zero.** Suppose \(x \ne 0\) and \(\dfrac{x}{0} = k\). Multiply both sides by 0:

\[
x = k \cdot 0 = 0.
\]

This says \(x = 0\), which contradicts \(x \ne 0\). So no such \(k\) exists. \(\dfrac{x}{0}\) is **undefined**.

**Zero divided by zero.** Suppose \(\dfrac{0}{0} = k\). Multiply both sides by 0:

\[
0 = k \cdot 0.
\]

This is true for **every** \(k\). There is no unique answer, so \(0/0\) is **indeterminate**.

Compare with a defined case: \(\dfrac{0}{5} = 0\), because \(5 \cdot 0 = 0\) and 0 is the only number that works.

### Algebra foundations FAQ

- Algebra grew over centuries, from Babylonian problem-solving through later work in Greece, India, and the Islamic world. The word comes from al-Khwarizmi’s book.
- Variables represent unknown or changing quantities and let us write general relationships.
- An **expression** has no equals sign: \(3x + 2\). An **equation** does: \(3x + 2 = 8\).
- To **evaluate** an expression, substitute numbers for the variables. \(2x + 3\) when \(x = 4\) is \(2(4) + 3 = 11\).
- **Like terms** have the same variables raised to the same powers. \(3x\) and \(2x\) are like terms. \(3x\) and \(2y\) are not.
- \(2x + 2\) and \(2(x + 1)\) are equivalent, by the distributive property.

---

## 7. What to practice after this unit

- Evaluate one-variable and two-variable expressions, including fractions and decimals.
- Combine like terms, including negative and rational coefficients, and distribute first when there are parentheses.
- Decide whether two expressions are equivalent by simplifying.
- Explain why a nonzero number divided by zero is undefined and why \(0/0\) is indeterminate.
