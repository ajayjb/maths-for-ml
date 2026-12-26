# Unit 9: Sequences

These notes follow the Khan Academy Algebra 1 unit [Sequences](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:sequences). Each section matches a lesson video or article, and the worked examples are the ones used in those lessons.

A **sequence** is an ordered list of numbers. Each number is a **term**. A sequence is a function whose inputs are term numbers, usually the positive integers.

---

## 1. Introduction to arithmetic sequences

### Sequences intro

A **finite** sequence stops. Example: start at 1 and keep adding 3, stopping after four terms:

1, 4, 7, 10.

An **infinite** sequence continues. Example: start at 3 and keep adding 4:

3, 7, 11, 15, ...

The first sequence can be written {aₖ}ₖ₌₁⁴, with a₁ = 1, a₂ = 4, a₃ = 7, and a₄ = 10.

An **explicit** formula gives the term directly from the term number. For the first sequence,

aₖ = 1 + 3(k - 1), k = 1, 2, 3, 4.

Check: a₁ = 1, a₂ = 4, a₃ = 7.

For the infinite sequence,

aₖ = 3 + 4(k - 1), k = 1, 2, 3, ...

A **recursive** formula gives the first term and a rule for the next term. For the first sequence,

a₁ = 1, aₖ = aₖ₋₁ + 3.

Then a₂ = 1 + 3 = 4 and a₃ = 4 + 3 = 7. For the infinite sequence,

a₁ = 3, aₖ = aₖ₋₁ + 4.

### Intro to arithmetic sequences

An **arithmetic sequence** adds the same amount each time. That amount is the **common difference**.

**Example 1.** -5, -3, -1, 1, ...

Each term is 2 more than the previous term, so the sequence is arithmetic.

aₙ = -5 + 2(n - 1)

a₁ = -5, aₙ = aₙ₋₁ + 2 (n ≥ 2)

**Example 2.** 100, 107, 114, 121, ...

Each term is 7 more than the previous term.

aₙ = 100 + 7(n - 1)

a₁ = 100, aₙ = aₙ₋₁ + 7 (n ≥ 2)

In general, an arithmetic sequence with first term k and common difference d has

aₙ = k + d(n - 1)

and
a₁ = k, aₙ = aₙ₋₁ + d (n ≥ 2).

**Example 3.** 1, 3, 6, 10, ...

The amounts added are 2, then 3, then 4. The difference is not constant, so the sequence is not arithmetic. A recursive description is still possible:

a₁ = 1, aₙ = aₙ₋₁ + n (n ≥ 2).

### Intro to arithmetic sequences (article)

Ordered lists such as 3, 5, 7, ..., 21, 16, 11, 6, ..., and 1, 2, 4, 8, ... are sequences.

- 3, 5, 7, ... adds 2 each time, so the next terms are 9 and 11.
- 3, 8, 13, ... adds 5, so the next term is 18.
- 20, 17, 14, ... subtracts 3, so the next term is 11.
- 3, 6, 12, ... multiplies by 2, so the next term is 24.

Pattern matching:

| Sequence | Pattern |
| :--- | :--- |
| 4, 11, 18, 25, ... | Add 7 |
| 40, 20, 10, 5, ... | Divide by 2 |
| 100, 96, 92, 88, ... | Subtract 4 |
| 4, 12, 36, 108, ... | Multiply by 3 |

Arithmetic sequences from the article:

- 3, 5, 7, 9, ...: common difference 2
- 21, 16, 11, 6, ...: common difference -5
- 1, 2, 4, 8, ...: not arithmetic, because the differences are 1, 2, and 4

Check:

- 11, 15, 19, 23, ...: arithmetic, difference 4
- 0, 1, 3, 6, ...: not arithmetic
- 3, 9, 27, 81, ...: not arithmetic
- 29, 20, 11, 2, ...: arithmetic, difference -9

If the first term is 1, adding 4 or subtracting 4 makes an arithmetic sequence. Multiplying by 4 or dividing by 4 does not.

Common differences:

- 10, 21, 32, 43, ...: 11
- -2, -5, -8, -11, ...: -3
- 2, 8, 14, 20, ...: 6
- 5, 2, -1, -4, ...: -3
- 1, 1 1/3, 1 2/3, 2, ...: 1/3

A negative common difference means the terms decrease. The terms themselves may still be positive, negative, or mixed, as in 2, 1, 0, -1, ....

If the first term is 10 and the common difference is -7, the sequence is 10, 3, -4, -11, .... The fourth term is -11.

### Extending arithmetic sequences

The first four terms are -8, -14, -20, -26. Each term is 6 less than the previous term, so the fifth term is -32.

The first five terms are 2, -1, -4, -7, -10. Each term is 3 less than the previous term, so the sixth term is -13.

### Using arithmetic sequences formulas

The arithmetic sequence is defined by

aᵢ = 4 + 3(i - 1).

The 20th term is

a₂₀ = 4 + 3(20 - 1) = 4 + 3 · 19 = 4 + 57 = 61.

The recursive definition

a₁ = -7, aᵢ = aᵢ₋₁ - 2

gives

a₂ = -7 - 2 = -9,
a₃ = -9 - 2 = -11,
a₄ = -11 - 2 = -13,
a₅ = -13 - 2 = -15.

### Intro to arithmetic sequence formulas (article)

For 3, 5, 7, ..., a(4) = 9. The expression a(n-1) is the term before the nth term.

Recursive formula for 3, 5, 7, ...:

a(1) = 3, a(n) = a(n-1) + 2.

Then a(5) = 11.

More recursive evaluations:

- b(1) = -5, b(n) = b(n-1) + 9: b(4) = 22
- c(1) = 20, c(n) = c(n-1) - 17: c(3) = -14
- d(1) = 2, d(n) = d(n-1) + 0.4: d(5) = 3.6

Explicit formula for 3, 5, 7, ...:

a(n) = 3 + 2(n - 1), a(5) = 11.

More explicit evaluations:

- b(n) = -5 + 9(n - 1): b(10) = 76
- c(n) = 20 - 17(n - 1): c(8) = -99
- d(n) = 2 + 0.4(n - 1): d(21) = 10

The domain of a sequence is the positive integers. There is no -5th term or 0.4th term. The notation a(4) and a₄ mean the same term.

The explicit formula is the faster way to find the 100th term. The recursive formula requires every earlier term.

Challenge: f(n) = 3 - 4(n - 1). Which term equals -65?

-65 = 3 - 4(n - 1), 4(n - 1) = 68, n - 1 = 17, n = 18.

### Worked example: using recursive formula for arithmetic sequence

b(1) = -7, b(n) = b(n-1) + 12.

Find b(4):

b(2) = -7 + 12 = 5,
b(3) = 5 + 12 = 17,
b(4) = 17 + 12 = 29.

---

## 2. Constructing arithmetic sequences

### Recursive formulas for arithmetic sequences

The sequence is 4, 3 4/5, 3 3/5, 3 2/5, .... Find A and B in

g(n) =
A, if n = 1
g(n-1) + B, if n > 1.

The first term is 4, so A = 4. Each term is 1/5 less than the previous term, so B = -1/5.

### Recursive formulas for arithmetic sequences (article)

For 3, 5, 7, ...,

a(1) = 3, a(n) = a(n-1) + 2.

Then a(5) = 11.

- b(1) = -5, b(n) = b(n-1) + 9: b(4) = 22
- Sequence 5, 8, 11, ...: c(1) = 5, c(n) = c(n-1) + 3
- Sequence 12, 7, 2, ...: d(1) = 12, d(n) = d(n-1) - 5
- Sequence 2, 8, 14, ...: e(1) = 2, e(n) = e(n-1) + 6
- Sequence -1, -4, -7, ...: f(1) = -1, f(n) = f(n-1) - 3

In g(1) = A, g(n) = g(n-1) + B, the common difference is B.

### Explicit formulas for arithmetic sequences

The table gives f(1) = 12, f(2) = 5, f(3) = -2, f(4) = -9. Each term is 7 less than the previous term, so

f(n) = 12 - 7(n - 1).

Check: f(1) = 12, f(2) = 5, f(3) = 12 - 14 = -2.

A second table gives -100, -50, 0, 50. Each term is 50 more than the previous term. Two correct explicit formulas are

f(n) = -100 + 50(n - 1)

and
f(n) = -150 + 50n.

These are equivalent:

-100 + 50(n - 1) = -100 + 50n - 50 = -150 + 50n.

The formula -100 + 50n is not correct, because it gives -50 when n = 1.

### Explicit formulas for arithmetic sequences (article)

For 3, 5, 7, ...,

a(n) = 3 + 2(n - 1), a(5) = 11.

Also b(n) = -5 + 9(n - 1), so b(10) = 76.

For 5, 8, 11, ..., the nth term is 5 + 3(n - 1).

- 2, 9, 16, ...: d(n) = 2 + 7(n - 1)
- 9, 5, 1, ...: e(n) = 9 - 4(n - 1)
- f(n) = -6 + 2(n - 1): first term -6, common difference 2

Equivalent formulas for 3, 5, 7, ...:

3 + 2(n - 1), 1 + 2n, 5 + 2(n - 2).

Only the standard form A + B(n - 1) shows the first term and the common difference at a glance. The formula 2 + 6n is **not** equivalent to 2 + 6(n - 1). The first produces 8, 14, 20, .... The second produces 2, 8, 14, .... Expanding gives

2 + 6(n - 1) = -4 + 6n.

For 12, 7, 2, ..., the correct formulas are 12 - 5(n - 1) and 17 - 5n.

Challenge: the 124th term of 199, 196, 193, ... is

199 - 3(124 - 1) = 199 - 369 = -170.

If the first term is 5 and the tenth term is 59,

5 + B(10 - 1) = 59, 9B = 54, B = 6.

### Arithmetic sequence problem

Find the 100th term of 15, 9, 3, -3, ....

Each term is 6 less than the previous term. The first term subtracts 6 zero times, the second term subtracts 6 once, and the 100th term subtracts 6 ninety-nine times:

15 - 99 · 6 = 15 - 594 = -579.

### Converting recursive and explicit forms of arithmetic sequences

The explicit formula is

h(n) = -31 - 7(n - 1).

The first few terms are -31, -38, -45. The matching recursive formula is

g(1) = -31, g(n) = g(n-1) - 7.

The recursive formula

h(1) = 9.6, h(n) = h(n-1) - 0.1

produces 9.6, 9.5, 9.4, 9.3, .... The matching explicit formula is

f(n) = 9.6 - 0.1(n - 1).

### Converting recursive and explicit forms (article)

- a(1) = 3, a(n) = a(n-1) + 2 becomes a(n) = 3 + 2(n - 1).
- b(1) = -22, b(n) = b(n-1) + 7 becomes b(n) = -22 + 7(n - 1).
- c(1) = 8, c(n) = c(n-1) - 13 becomes c(n) = 8 - 13(n - 1).
- d(n) = 5 + 16(n - 1) becomes d(1) = 5, d(n) = d(n-1) + 16.
- e(n) = 10 + 2n: e(1) = 12 and e(2) = 14, so e(1) = 12, e(n) = e(n-1) + 2.
- f(n) = 5 + 12(n - 1): first term 5, common difference 12.
- g(n) = -11 - 8(n - 1): first term -11, common difference -8.
- h(n) = 1 + 4n: h(1) = 5, h(2) = 9, so first term 5 and common difference 4.
- i(n) = 23 - 6n: i(1) = 17, i(2) = 11, so first term 17 and common difference -6.

For 101, 114, 127, ..., the correct formulas are

j(1) = 101, j(n) = j(n-1) + 13,

j(n) = 101 + 13(n - 1),

and
j(n) = 88 + 13n.

### Arithmetic sequences review

For first term k and common difference d,

a(n) = k + (n - 1)d

and
a(1) = k, a(n) = a(n-1) + d.

- Next term of 3, 8, 13, ... is 18.
- Next term of -5, -1, 3, 7, ... is 11.
- Recursive formula for 3, 8, 13, ...: a(1) = 3, a(n) = a(n-1) + 5.
- For -5, -1, 3, 7, ...: k = -5, d = 4.
- Explicit formula for 3, 8, 13, ...: a(n) = 3 + 5(n - 1).
- Explicit formula for -5, -1, 3, 7, ...: a(n) = -5 + 4(n - 1), equivalent to a(n) = -9 + 4n.

---

## 3. Introduction to geometric sequences

### Intro to geometric sequences

A **geometric sequence** multiplies by the same number each time. That number is the **common ratio**.

Start at 2 and multiply by 3:

2, 6, 18, 54, ...

Here a₁ = 2 and the common ratio is 3.

If a₁ = 90 and the common ratio is -1/3,

90, -30, 10, -10/3, 10/9, ...

A **series** is the sum of a sequence. The geometric series from the last sequence is

90 + (-30) + 10 + (-10/3) + 10/9 + ...

**Bungee jumping.** On the initial jump the cord stretches 120 feet. Each later bounce stretches the cord to 60% of the previous stretch.

If the initial jump is term 1,

aₙ = 120 · (0.6)ⁿ⁻¹.

If the initial stretch is bounce 0, the stretch on bounce n is 120 · (0.6)ⁿ. On the 12th bounce,

120 · (0.6)¹² ≈ 0.26

feet, about 3 inches.

### Extending geometric sequences

The first four terms are -1/32, 1/8, -1/2, 2.

-1/32 · (-4) = 1/8, 1/8 · (-4) = -1/2, -1/2 · (-4) = 2.

The common ratio is -4, so the fifth term is 2 · (-4) = -8.

### Using explicit formulas of geometric sequences

aᵢ = 3 (-1/4)ⁱ⁻¹.

a₅ = 3 (-1/4)⁴ = 3 · 1/256 = 3/256.

The fourth power is even, so the result is positive. The exponent applies to the whole base -1/4.

### Using recursive formulas of geometric sequences

a₁ = -1/8, aᵢ = 2 aᵢ₋₁.

a₂ = 2 · (-1/8) = -1/4,
a₃ = 2 · (-1/4) = -1/2,
a₄ = 2 · (-1/2) = -1.

The matching explicit formula is

aᵢ = -1/8 · 2ⁱ⁻¹.

Then a₄ = -1/8 · 2³ = -1. The explicit formula is the faster way to find a distant term such as the 40th term.

---

## 4. Constructing geometric sequences

### Explicit and recursive formulas for geometric sequences

The table gives 168, 84, 42, 21. Each term is half the previous term.

Explicit formulas:

g(n) = 168 · (1/2)ⁿ⁻¹ = 168/(2ⁿ⁻¹) = 336 · (1/2)ⁿ.

Recursive formula:

g(1) = 168, g(n) = 1/2 g(n-1) (n > 1).

### Converting recursive and explicit forms of geometric sequences

g(x) = 9 · 8ˣ⁻¹, x a positive integer.

g(1) = 9, g(2) = 72, g(3) = 9 · 8², g(4) = 9 · 8³.

Each term after the first is 8 times the previous term, so

g(x) =
9, if x = 1
8 · g(x-1), if x > 1.

### Geometric sequences review

For first term k and common ratio r,

a(n) = k · rⁿ⁻¹

and
a(1) = k, a(n) = a(n-1) · r.

- Sequence 1, 2, 4, 8, ...: common ratio 2.
- Sequence 54, 18, 6, ...: common ratio 1/3. The next term is 2.
- Sequence 1/2, 2, 8, ...: common ratio 4. The next term is 32.
- Recursive formula for 54, 18, 6, ...: a(1) = 54, a(n) = a(n-1) · 1/3.
- For 1/2, 2, 8, ...: k = 1/2, r = 4.
- Explicit formula for 54, 18, 6, ...: a(n) = 54 · (1/3)ⁿ⁻¹.
- Explicit formula for 1/2, 2, 8, ...: a(n) = 1/2 · 4ⁿ⁻¹, equivalent to a(n) = 1/8 · 4ⁿ.

---

## 5. Modeling with sequences

### Sequences word problems

**Leaves.** Mohamed’s tree has 500 leaves in the first year. Each later year the number of leaves is 40% more than the year before. Growing by 40% is multiplying by 1.4.

| Year n | Leaves f(n) |
| ---: | ---: |
| 1 | 500 |
| 2 | 700 |
| 3 | 980 |

The increases are 200, then 280, so the sequence is geometric, not arithmetic. The recursive model is

f(n) =
500, if n = 1
1.4 · f(n-1), if n > 1.

**Party favors.** Seo-Yun starts with 50 party favors and gives 3 to each guest as the guest arrives. g(n) is the number of favors **before** the nth guest arrives.

| n | g(n) |
| ---: | ---: |
| 1 | 50 |
| 2 | 47 |
| 3 | 44 |

Each term is 3 less than the previous term, so the sequence is arithmetic. Before the first guest she still has 50 favors, so she has subtracted 3 zero times. The explicit formula is

g(n) = 50 - 3(n - 1).

---

## 6. General sequences

### Evaluating sequences in recursive form

g(n) =
4, if n = 1
g(n-1) + 3.2, if n > 1.

g(1) = 4, g(2) = 7.2, g(3) = 10.4, g(4) = 13.6.

The sequence is 4, 7.2, 10.4, 13.6, .... Working backward, g(6) = g(5) + 3.2. Since g(5) = 16.8, g(6) = 20.

A second function:

h(1) = 14, h(n) = 28/(h(n-1)) (n > 1).

h(2) = 28/14 = 2, h(3) = 28/2 = 14, h(4) = 2.

The sequence alternates 14, 2, 14, 2, ....

A third function has two base cases:

f(1) = -6, f(2) = -4, f(n) = f(n-2) + f(n-1) (n > 2).

f(3) = -6 + (-4) = -10, f(4) = -4 + (-10) = -14.

### Sequences and domain

The sequence 6, 12, 24, 48, ... can be generated in more than one way.

If the first term is treated as the zeroth term,

a(n) = 6 · 2ⁿ, n an integer and n ≥ 0.

If the first term is treated as term 1,

b(n) = 6 · 2ⁿ⁻¹, n an integer and n ≥ 1.

Recursive versions:

t(0) = 6, t(n) = 2 · t(n-1), n ≥ 0,

or
t(1) = 6, t(n) = 2 · t(n-1), n ≥ 1.

The formula and the domain have to match. Starting 6 · 2ⁿ at n = 1 would make the first term 12, which is not the given sequence.

### Sequences: FAQ

- Arithmetic sequences add a common difference. Geometric sequences multiply by a common ratio.
- Example arithmetic sequence: start at 5 and add 3, giving 5, 8, 11, 14, 17, 20, ....
- Example geometric sequence: start at 2 and multiply by 3, giving 2, 6, 18, 54, 162, 486, ....
- An explicit formula finds a term from the term number. A recursive formula finds a term from earlier terms.
- Fibonacci example: 0, 1, 1, 2, 3, 5, 8, 13, 21, ..., with Fₙ = Fₙ₋₁ + Fₙ₋₂.
- Arithmetic explicit formula: aₙ = a₁ + (n - 1)d.
- Geometric sequences model compound growth. Arithmetic sequences model a constant rate of change.

---

## 7. What to practice after this unit

- Extend an arithmetic sequence and a geometric sequence by one term.
- Decide whether a sequence is arithmetic, geometric, or neither.
- Use an explicit formula or a recursive formula to find a given term.
- Write both formulas from the first few terms.
- Convert between recursive and explicit form.
- Match a word problem to an arithmetic or geometric sequence, and write the formula.
- Evaluate a recursive sequence that is not arithmetic or geometric.
- Pair a sequence formula with the domain that produces the intended first term.
