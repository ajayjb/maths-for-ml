# Unit 12: Exponential growth & decay

These notes follow the Khan Academy Algebra 1 unit [Exponential growth & decay](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:exponential-growth-decay). Each section matches a Learn video or article, and the worked examples are the ones used in those lessons.

Khan Academy’s unit description: learn what it means for something to change exponentially, and use exponential functions to analyze real-world scenarios.

---

## 1. Exponential vs. linear growth

### Intro to exponential functions

An **exponential function** has the input in the exponent. Example:

\[
y = 3^x.
\]

This is \(3\) to the \(x\) power, not \(x\) to the third power.

| \(x\) | \(-4\) | \(-3\) | \(-2\) | \(0\) | \(1\) | \(2\) | \(3\) | \(4\) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| \(y = 3^x\) | \(1/81\) | \(1/27\) | \(1/9\) | \(1\) | \(3\) | \(9\) | \(27\) | \(81\) |

\(3^5 = 243\). As \(x\) becomes a large negative number, \(3^x\) gets closer and closer to \(0\) without reaching \(0\). Once \(x\) is positive, the outputs grow very quickly. With a positive base, every output is positive.

**Chain letter.** In week 1, a letter is sent to 10 people. Each person then sends it to 10 new people. In week \(n\), \(10^n\) people receive the letter.

- Week 2: \(100\) people
- Week 3: \(1{,}000\) people
- Week 6: \(10^6 = 1{,}000{,}000\) people
- Week 9: \(10^9 = 1{,}000{,}000{,}000\) people

### Exponential vs. linear growth

When \(x\) increases by a constant amount:

- a **linear** relationship changes \(y\) by a constant difference
- an **exponential** relationship multiplies \(y\) by a constant ratio

**Linear example.**

| \(x\) | \(12\) | \(15\) | \(18\) | \(21\) |
| --- | --- | --- | --- | --- |
| \(y\) | \(-2\) | \(5\) | \(12\) | \(19\) |

Each time \(x\) increases by \(3\), \(y\) increases by \(7\). If these points are samples from a line, the slope is \(7/3\).

**Exponential example.**

| \(x\) | \(0\) | \(1\) | \(2\) | \(3\) |
| --- | --- | --- | --- | --- |
| \(y\) | \(1\) | \(3\) | \(9\) | \(27\) |

Each time \(x\) increases by \(1\), \(y\) is multiplied by \(3\). The differences \(2\), \(6\), and \(18\) are not constant, so the relationship is not linear.

### Warmup: exponential vs. linear growth

Linear relationships have equal differences. Exponential relationships have equal ratios.

The linear and exponential tables above are the first two examples.

**Neither.** 

| \(x\) | \(2\) | \(4\) | \(6\) | \(8\) |
| --- | --- | --- | --- | --- |
| \(y\) | \(4\) | \(9\) | \(16\) | \(25\) |

\(x\) increases by \(2\) each time. The differences in \(y\) are \(5\), \(7\), and \(9\). The ratios are \(9/4\), \(16/9\), and \(25/16\). Neither is constant, so the relationship is neither linear nor exponential.

**Check.**

| \(x\) | \(0\) | \(1\) | \(2\) | \(3\) |
| --- | --- | --- | --- | --- |
| \(y\) | \(5\) | \(10\) | \(15\) | \(20\) |

This is linear: each \(y\)-value is \(5\) more than the one before it.

| \(x\) | \(0\) | \(1\) | \(2\) | \(3\) |
| --- | --- | --- | --- | --- |
| \(y\) | \(2\) | \(6\) | \(18\) | \(54\) |

This is exponential: each \(y\)-value is \(3\) times the one before it.

### Exponential vs. linear models: verbal

**Calf.** A newborn calf weighs \(40\) kilograms. Each week its weight increases by \(5\%\). Let \(W\) be the weight after \(t\) weeks.

If the weight increased by \(5\) kilograms each week, the function would be linear. A \(5\%\) increase means multiplying by \(1.05\):

\[
W = 40(1.05)^t.
\]

The function is exponential because \(W\) increases by a factor of \(1.05\) each time \(t\) increases by \(1\).

**Other descriptions.**

- A rare coin worth \(\$550\) increases in value by \(10\%\) each year. Exponential: multiply by \(1.1\). An increase of \(\$10\) per year would be linear.
- A car bought for \(130{,}000\) Mexican pesos decreases in value by \(10{,}000\) pesos each year. Linear.
- The number of wild hogs increases by a factor of \(3\) every \(5\) years. Exponential.
- A waiter earns \(\$50\) in tips each day worked. Linear.

### Exponential vs. linear models: table

The cost of a small piece of land since 1990, in thousands of dollars:

| Years since 1990 | \(0\) | \(2\) | \(4\) | \(6\) | \(8\) | \(10\) |
| --- | --- | --- | --- | --- | --- | --- |
| Cost | \(30\) | \(36.9\) | \(44.1\) | \(51.1\) | \(57.9\) | \(65.1\) |

Time increases by \(2\) each step. The cost differences are \(6.9\), \(7.2\), \(7\), \(6.8\), and \(7.2\). Real data is never perfectly linear or perfectly exponential, but these differences stay close to \(7\). The ratios are not staying constant; the multiplying factor gets slightly smaller as the cost rises. A linear model fits this table better. Plotted, the points sit close to a line.

---

## 2. Exponential expressions

### Exponential expressions word problems (numerical)

\(\$3{,}800\) is deposited in an account that earns \(1.8\%\) interest each year. Write an expression for the amount after \(15\) years.

Start, year \(0\): \(3{,}800\).

After one year:

\[
3{,}800 + 3{,}800 \cdot 0.018 = 3{,}800(1 + 0.018) = 3{,}800(1.018).
\]

Growing by \(1.8\%\) is the same as multiplying by \(1.018\). After two years:

\[
3{,}800(1.018) \cdot 1.018 = 3{,}800(1.018)^2.
\]

After \(15\) years:

\[
3{,}800(1.018)^{15}.
\]

This is compound growth: each year the interest is earned on the amount already in the account.

### Initial value & common ratio of exponential functions

An exponential function has the input in the exponent:

\[
h(n) = \frac{1}{4} \cdot 2^n, \qquad f(t) = 5 \cdot 3^t.
\]

The **initial value** is the output when the input is \(0\):

\[
h(0) = \frac{1}{4} \cdot 2^0 = \frac{1}{4}, \qquad f(0) = 5 \cdot 3^0 = 5.
\]

The **common ratio** is the factor between successive whole-number inputs:

\[
h(0) = \frac{1}{4}, \quad h(1) = \frac{1}{4} \cdot 2, \quad h(2) = \frac{1}{4} \cdot 2^2.
\]

\[
\frac{h(n+1)}{h(n)} = \frac{\frac{1}{4} \cdot 2^{n+1}}{\frac{1}{4} \cdot 2^n} = 2.
\]

For \(f\), the common ratio is \(3\).

If an exponential function \(g\) has initial value \(5\) and common ratio \(6\),

\[
g(x) = 5 \cdot 6^x.
\]

### Exponential expressions word problems (algebraic)

There are \(170\) deer. The population increases by \(30\%\) per year. Write \(P(t)\), the population \(t\) years from now.

\[
P(0) = 170.
\]

\[
P(1) = 170 + 0.3 \cdot 170 = 170(1.3).
\]

Growing by \(30\%\) means multiplying by \(1.3\): keep the original \(100\%\) and add \(30\%\).

\[
P(2) = 170(1.3)^2, \qquad P(t) = 170(1.3)^t.
\]

After \(100\) years the model gives \(170(1.3)^{100}\).

### Interpreting exponential expression word problem

\[
5 \cdot 2^t
\]

gives the number of leaves on a plant \(t\) weeks after it was planted. What does the \(2\) represent?

\[
L(t) = 5 \cdot 2^t.
\]

\[
L(0) = 5, \qquad L(1) = 5 \cdot 2, \qquad L(2) = 5 \cdot 2^2.
\]

The initial value is \(5\), so the plant did not start with \(2\) leaves. Each week the number of leaves is multiplied by \(2\). The \(2\) is the common ratio: the number of leaves is multiplied by \(2\) each week. The expression does not say the plant was planted two weeks ago.

---

## 3. Graphs of exponential growth

### Exponential function graph

Graph \(y = 5^x\) by making a table:

| \(x\) | \(-2\) | \(-1\) | \(0\) | \(1\) | \(2\) |
| --- | --- | --- | --- | --- | --- |
| \(y\) | \(1/25\) | \(1/5\) | \(1\) | \(5\) | \(25\) |

Plot the points and connect them with a smooth curve. As \(x\) goes farther left, \(5^x\) gets closer to \(0\) but never reaches \(0\). At \(x = 0\), \(y = 1\). For positive \(x\), the graph rises at an ever-increasing rate. \(5\) to a large negative power is still positive, just very small.

### Graphs of exponential growth

Choose the graph of \(f(x) = 2 \cdot 3^x\).

\[
f(0) = 2 \cdot 3^0 = 2,
\]

so the \(y\)-intercept is \(2\). The first graph has intercept \(1\) and triples each time \(x\) increases by \(1\), so it is \(y = 3^x\). The second graph has intercept \(3\) and doubles each time, so it is \(y = 3 \cdot 2^x\).

The third graph has intercept \(2\). Then

\[
f(1) = 2 \cdot 3 = 6, \qquad f(2) = 2 \cdot 3^2 = 18.
\]

Going one unit left divides by \(3\), so \(f(-1) = 2/3\). That matches the third graph.

---

## 4. Exponential vs. linear growth over time

Company A pays \(\$10{,}000\) in the first month and increases the payment by \(\$5{,}000\) each month. Company B pays \(\$500\) in the first month and doubles the payment each month. In which month does Company B first pay more?

| Month | Company A | Company B |
| --- | --- | --- |
| \(1\) | \(10{,}000\) | \(500\) |
| \(2\) | \(15{,}000\) | \(1{,}000\) |
| \(3\) | \(20{,}000\) | \(2{,}000\) |
| \(4\) | \(25{,}000\) | \(4{,}000\) |
| \(5\) | \(30{,}000\) | \(8{,}000\) |
| \(6\) | \(35{,}000\) | \(16{,}000\) |
| \(7\) | \(40{,}000\) | \(32{,}000\) |
| \(8\) | \(45{,}000\) | \(64{,}000\) |

Company B first exceeds Company A in month \(8\). Company A grows linearly. Company B grows exponentially. Any exponential growth eventually surpasses any linear growth, even if the exponential start is smaller or the growth factor is only a few percent.

---

## 5. Exponential growth & decay

### Exponential decay intro

**Growth example.** When \(x = 0\), \(y = 3\). Each time \(x\) increases by \(1\), \(y\) doubles:

| \(x\) | \(-1\) | \(0\) | \(1\) | \(2\) |
| --- | --- | --- | --- | --- |
| \(y\) | \(3/2\) | \(3\) | \(6\) | \(12\) |

\[
y = 3 \cdot 2^x.
\]

As \(x\) becomes more negative, the graph approaches the \(x\)-axis. As \(x\) becomes more positive, the graph rises quickly.

**Decay example.** Start at the same value, but multiply by \(1/2\) each time \(x\) increases by \(1\):

| \(x\) | \(-1\) | \(0\) | \(1\) | \(2\) |
| --- | --- | --- | --- | --- |
| \(y\) | \(6\) | \(3\) | \(3/2\) | \(3/4\) |

\[
y = 3 \cdot \left(\frac{1}{2}\right)^x.
\]

Because \(2\) and \(1/2\) are reciprocals, the two graphs are reflections of each other across the \(y\)-axis. Decay approaches \(0\) as \(x\) becomes more positive, and never quite reaches \(0\).

In general, for \(y = A r^x\):

- if \(|r| > 1\), the function grows as \(x\) increases
- if \(|r| < 1\), the function decays as \(x\) increases
- if \(r = 1\), then \(y = A\), a horizontal line

### Graphing exponential growth & decay

Graph \(h(x) = 27 \cdot \left(\dfrac{1}{3}\right)^x\).

- Initial value: \(h(0) = 27\)
- Next point: \(h(1) = 27 \cdot \dfrac{1}{3} = 9\)
- Check: \(h(2) = 27 \cdot \dfrac{1}{9} = 3\)

As \(x\) becomes large, \(\left(\dfrac{1}{3}\right)^x\) approaches \(0\), so \(h(x)\) approaches \(0\). The horizontal asymptote is \(y = 0\).

Graph \(g(x) = -30 \cdot 2^x\).

- Initial value: \(g(0) = -30\)
- Next point: \(g(1) = -30 \cdot 2 = -60\)

As \(x\) becomes more negative, \(2^x\) approaches \(0\), so \(g(x)\) approaches \(0\) from below. The horizontal asymptote is again \(y = 0\).

### Writing functions with exponential decay

**Phone.** A phone sells for \(\$600\) and loses \(25\%\) of its value each year. Losing \(25\%\) means retaining \(75\%\):

\[
V(0) = 600, \qquad V(1) = 600 \cdot 0.75, \qquad V(2) = 600 \cdot (0.75)^2.
\]

\[
V(t) = 600(0.75)^t.
\]

**Cells.** A sample has \(6{,}000\) cells. A virus kills \(1/3\) of the cells each week, so \(2/3\) remain:

\[
C(0) = 6{,}000, \qquad C(1) = 6{,}000 \cdot \frac{2}{3}, \qquad C(t) = 6{,}000\left(\frac{2}{3}\right)^t.
\]

---

## 6. Exponential functions from tables & graphs

### Writing exponential functions

\(g\) is exponential with initial value \(-2\) and common ratio \(1/7\):

\[
g(t) = -2 \cdot \left(\frac{1}{7}\right)^t.
\]

Then \(g(0) = -2\), and each increase of \(1\) in \(t\) multiplies the output by \(1/7\).

### Writing exponential functions from tables

A linear function \(f(x) = mx + b\) and an exponential function \(g(x) = a r^x\) are given by a table. The video uses:

- \(f(0) = 5\), \(f(1) = 7\)
- \(g(0) = 3\), \(g(1) = 2\)

For the line, \(b = f(0) = 5\). The slope is

\[
m = \frac{7 - 5}{1 - 0} = 2,
\]

so \(f(x) = 2x + 5\).

For the exponential function, \(a = g(0) = 3\). Then \(g(1) = 3r = 2\), so \(r = 2/3\):

\[
g(x) = 3 \cdot \left(\frac{2}{3}\right)^x.
\]

### Writing exponential functions from graphs

The graphs of \(f(x) = mx + b\) and \(g(x) = a r^x\), with \(r > 0\), both pass through \((-1, 9)\) and \((1, 1)\). The exponential graph decreases toward \(0\) as \(x\) increases, so \(0 < r < 1\).

Slope of the line:

\[
m = \frac{1 - 9}{1 - (-1)} = \frac{-8}{2} = -4.
\]

Using \((1, 1)\):

\[
1 = -4(1) + b \implies b = 5.
\]

So \(f(x) = -4x + 5\). The \(y\)-intercept is \(5\).

For the exponential function:

\[
g(-1) = \frac{a}{r} = 9 \implies a = 9r,
\]

\[
g(1) = ar = 1.
\]

Substitute: \(9r \cdot r = 1\), so \(r^2 = 1/9\). Since \(r > 0\), \(r = 1/3\). Then \(a = 9 \cdot \dfrac{1}{3} = 3\):

\[
g(x) = 3 \cdot \left(\frac{1}{3}\right)^x.
\]

### Analyzing tables of exponential functions

\(h(n) = a r^n\) with \(r > 0\), and

\[
h(2) = 144, \qquad h(4) = 324, \qquad h(6) = 729.
\]

The inputs \(2\) and \(4\) are two steps apart, so

\[
\frac{h(4)}{h(2)} = \frac{324}{144} = \frac{9}{4} = r^2.
\]

Since \(r > 0\), \(r = 3/2\).

Working backward, \(h(1) = 144 \div \dfrac{3}{2} = 96\), and \(h(0) = 96 \div \dfrac{3}{2} = 64\). So \(a = 64\).

The algebraic route: \(h(2) = a \left(\dfrac{3}{2}\right)^2 = 144\), so \(a \cdot \dfrac{9}{4} = 144\), and \(a = 64\).

\[
h(n) = 64 \cdot \left(\frac{3}{2}\right)^n.
\]

### Analyzing graphs of exponential functions

The graph of exponential function \(m(x)\) has \(m(0) = 9\) and \(m(1) = 3\). The common ratio is \(3/9 = 1/3\). Check: \(m(2) = 1\).

\[
m(x) = 9 \cdot \left(\frac{1}{3}\right)^x.
\]

\[
m(6) = 9 \cdot \left(\frac{1}{3}\right)^6 = \frac{3^2}{3^6} = \frac{1}{3^4} = \frac{1}{81}.
\]

Continuing the table also gives \(m(3) = 1/3\), \(m(4) = 1/9\), \(m(5) = 1/27\), \(m(6) = 1/81\).

### Analyzing graphs of exponential functions: negative initial value

Find \(x\) such that exponential function \(f(x)\) equals \(-1/25\). The graph is too close to the axis to read accurately, so find the formula first.

The \(y\)-intercept is \(f(0) = -25\). The graph also shows \(f(1) = -5\), so

\[
r = \frac{-5}{-25} = \frac{1}{5}.
\]

\[
f(x) = -25 \cdot \left(\frac{1}{5}\right)^x.
\]

Set this equal to \(-1/25\):

\[
-25 \cdot \left(\frac{1}{5}\right)^x = -\frac{1}{25} \implies \left(\frac{1}{5}\right)^x = \frac{1}{625} \implies 5^x = 625.
\]

Powers of \(5\): \(5, 25, 125, 625\). So \(x = 4\), and \(f(4) = -1/25\).

### Modeling with basic exponential functions word problem

Sarah Swift’s speeding-ticket fine \(F\), in euros, depends on the number of months \(t\) that payment is delayed. The table values form an exponential function:

| \(t\) | \(1\) | \(2\) | \(3\) | \(4\) |
| --- | --- | --- | --- | --- |
| \(F(t)\) | \(300\) | \(450\) | \(675\) | \(1{,}012.5\) |

The common ratio is

\[
\frac{450}{300} = \frac{675}{450} = \frac{1{,}012.5}{675} = 1.5.
\]

In general,

\[
\frac{F(t+1)}{F(t)} = r.
\]

So \(F(t) = a \cdot (1.5)^t\). Using \(F(1) = 300\):

\[
a \cdot 1.5 = 300 \implies a = 200.
\]

\[
F(t) = 200(1.5)^t.
\]

Paying on time means \(t = 0\):

\[
F(0) = 200.
\]

Going backward from \(t = 1\) also divides by \(1.5\): \(300 / 1.5 = 200\).

---

## 7. Exponential vs. linear models

### Linear vs. exponential growth: from data

Branch counts since 1950.

**Oak tree.** Time increases by \(3\) years. Branches: \(34\), \(46\), \(59\), \(70\), \(82\). The changes are \(+12\), \(+13\), \(+11\), \(+12\), averaging about \(12\) branches every \(3\) years, or \(4\) branches per year:

\[
B(t) = 34 + 4t.
\]

Check: \(B(0) = 34\), and \(B(12) = 34 + 48 = 82\).

**Birch tree.** Time increases by \(10\) years. Branches: \(8\), \(33\), \(128\), \(512\). The changes \(+25\) and \(+95\) are not constant, so a linear model is poor. The ratios are about \(4\): \(33/8\) is a little more than \(4\), \(128/33\) is a little less than \(4\), and \(512/128 = 4\). Every \(10\) years the count is multiplied by about \(4\):

\[
B(t) = 8 \cdot 4^{t/10}.
\]

Check: \(B(30) = 8 \cdot 4^3 = 8 \cdot 64 = 512\).

### Linear vs. exponential growth: from data (example 2)

Warm water is put in a freezer. Temperature is recorded every \(2\) minutes. The stated values include \(80\) at \(t = 0\), \(64.3\) at \(t = 2\), and \(52.7\) at \(t = 4\).

From \(80\) to \(64.3\), the temperature drops by \(15.7\), and \(64.3 / 80 \approx 0.8\). From \(64.3\) to \(52.7\), the drop is \(11.6\), and \(52.7 / 64.3 \approx 0.82\). The absolute changes are not close, but the multiplying factor stays near \(0.8\). The relationship is exponential, not linear.

Because the factor \(0.8\) applies every \(2\) minutes,

\[
C(t) = 80(0.8)^{t/2}.
\]

Check: at \(t = 4\), \(80(0.8)^2 = 51.2\), close to \(52.7\).

Rewrite the exponent:

\[
(0.8)^{t/2} = \bigl((0.8)^{1/2}\bigr)^t.
\]

\(\sqrt{0.8} \approx 0.89\), so

\[
C(t) \approx 80(0.89)^t.
\]

A choice that multiplies by about \(0.8\) or \(0.81\) every minute would be wrong, because that factor applies every two minutes. A factor of \(0.9\) each minute gives \(0.81\) every two minutes, which matches the data.

### Exponential growth & decay: FAQ

**Linear vs. exponential.** Linear growth adds or subtracts the same amount each period. Exponential growth multiplies by the same factor each period. Adding \(5\) each day is linear. Multiplying by \(2\) each day is exponential.

**Graphs.** An exponential growth graph gets steeper over time. A linear graph has constant slope.

**Growth vs. decay.** Both are exponential. Growth increases the quantity over time. Decay decreases it.

**From a table or graph.** Find the initial value, decide whether the function grows or decays, and find the growth or decay factor. Then write \(y = a b^x\).

**Real world.** Compound interest is exponential growth. Radioactive decay is exponential decay.
