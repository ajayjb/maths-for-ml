# Unit 8: Functions

These notes follow the Khan Academy Algebra 1 unit [Functions](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:functions). Each section matches a Learn video or article, and the worked examples are the ones used in those lessons.

Khan Academy’s unit description: a function is like a machine that takes an input and gives an output. This unit covers graphing, analyzing, and creating functions, including domain and range, features of graphs, average rate of change, and inverse functions.

The creativity-break video in the graph-interpretation lesson is skipped because it does not contain math instruction.

---

## 1. Evaluating functions

### What is a function?

A **function** takes an input, does something to it, and produces an output. The input is often called \(x\), and the function is often called \(f\), but other letters work too.

One example:

\[
f(x) =
\begin{cases}
x^2 & \text{if \(x\) is even} \\
x + 5 & \text{if \(x\) is odd}
\end{cases}
\]

- \(f(2)\): 2 is even, so \(f(2) = 2^2 = 4\).
- \(f(3)\): 3 is odd, so \(f(3) = 3 + 5 = 8\).

A function can also be defined in a less traditional way. Let \(h(a)\) be the next largest number that starts with the same letter as \(a\), using English number names.

- \(h(2)\): 2 starts with T, and the next largest number starting with T is 3, so \(h(2) = 3\).
- \(h(8)\): 8 starts with E, and the next largest number starting with E is 11, so \(h(8) = 11\).

You have already used functions without the notation. The equation \(y = x + 1\) can be written \(f(x) = x + 1\). Then \(f(0) = 1\) and \(f(2) = 3\). A table of \(x\) and \(y\) is the same idea.

A function must produce **exactly one** output for each allowed input. The circle \(x^2 + y^2 = 4\) is **not** a function of \(x\). When \(x = 1\),

\[
1 + y^2 = 4 \implies y^2 = 3 \implies y = \sqrt{3} \text{ or } y = -\sqrt{3}.
\]

One input is associated with two outputs, so the relation is not a function.

### Worked example: Evaluating functions from equation

The function \(f\) is defined by \(f(x) = 49 - x^2\). Find \(f(5)\).

Replace every \(x\) with the input 5:

\[
f(5) = 49 - 5^2 = 49 - 25 = 24.
\]

### Worked example: Evaluating functions from graph

The function \(f\) is graphed. Find \(f(-1)\).

The graph is the definition of the function. At \(x = -1\), the graph is at height 6, so

\[
f(-1) = 6.
\]

### Evaluating discrete functions

A graph of \(y = H(x)\) shows isolated points.

- \(H(4) = 3\), because the point at \(x = 4\) has \(y = 3\).
- \(H(0) = 4\), because the point at \(x = 0\) has \(y = 4\).

A function still requires one output per input. If \(x = 6\) had two points, one at \(y = 1\) and one at \(y = 3\), then \(H(6)\) would be undefined and the graph would not be a function.

Two different inputs may share an output:

- \(H(-4) = 2\)
- \(H(2) = 2\)

That is allowed. What is not allowed is one input with two outputs.

### Worked example: evaluating expressions with function notation

Evaluate \(-2f(-6) + g(1)\) using the graphs of \(f\) and \(g\).

From the graphs:

\[
f(-6) = 7, \qquad g(1) = -5.
\]

Then

\[
-2f(-6) + g(1) = -2(7) + (-5) = -14 - 5 = -19.
\]

---

## 2. Inputs and outputs of a function

### Worked example: matching an input to a function's output (equation)

The function \(f\) is defined by \(f(t) = -2t + 5\). For which input is \(f(t) = 13\)?

Solve

\[
-2t + 5 = 13.
\]

Subtract 5: \(-2t = 8\). Divide by \(-2\): \(t = -4\).

The input is \(-4\), and \(f(-4) = 13\).

### Worked example: matching an input to a function's output (graph)

The graph of \(g\) is shown. For which input is \(g(x) = -2\)?

The graph is \(y = g(x)\). Sample readings from the video: \(g(7) = 1\), \(g(9) = 2\), and \(g(6) = 0\).

The output \(-2\) occurs when the input is \(-9\):

\[
g(-9) = -2.
\]

The input is \(-9\).

### Worked example: two inputs with the same output (graph)

The graph of \(f\) is shown. What input other than \(-5\) gives the same output as \(f(-5)\)?

Sample readings: \(f(1) = 1\), \(f(7) = 5\), \(f(9) = 6\).

From the graph, \(f(-5) = 4\). Moving horizontally, the graph also reaches height 4 at \(x = 4\):

\[
f(4) = 4 = f(-5).
\]

The other input is \(4\).

---

## 3. Functions and equations

### Equations vs. functions

An **equation** states that two expressions are equal. A **function** is a relationship that assigns exactly one output to each allowed input.

Some equations are not functions. For example, \(x + 3 = 10\) is an equation that states an equivalence. It is not describing inputs and outputs.

Some functions are not written as equations. A graph can define a function: if \(x = 2\), the graph might show \(y = 3\). A rule such as “if the day is Monday, eat cereal; otherwise eat meatloaf” is also a function, because each day has exactly one meal.

Some objects are both. The equation \(y = 4x - 10\) can define \(y\) as a function of \(x\): each input \(x\) determines exactly one output \(y\).

### Obtaining a function from an equation

For a given input \(b\), the function \(f\) outputs a value \(a\) that satisfies

\[
4a + 7b = -52.
\]

Write a formula for \(f(b)\) in terms of \(b\). Solve for \(a\):

\[
4a = -52 - 7b,
\]

\[
a = -13 - \frac{7}{4}b.
\]

The output of the function is that \(a\), so

\[
f(b) = -13 - \frac{7}{4}b.
\]

---

## 4. Interpreting function notation

### Function notation word problem: bank

Arjun opened a savings account. \(M(t)\) is the balance in dollars \(t\) days after the account was opened. What does

\[
M(30) - M(0) = 100
\]

mean?

- \(M(30)\) is the balance after 30 days.
- \(M(0)\) is the initial balance.

The difference is 100, so the balance after 30 days is **\$100 more** than the initial balance. He added \$100 in the first 30 days, perhaps from a deposit or interest.

The statement does **not** say that the balance after 30 days was \$100. That would be \(M(30) = 100\). It also does not say that the balance after 30 days equaled the initial balance. That would be \(M(0) = M(30)\).

### Function notation word problem: beach

\(P(t)\) is the number of people at Copacabana beach \(t\) hours past midnight. What does

\[
P(5) < P(9)
\]

mean?

The inputs 5 and 9 are times, not numbers of people. \(P(5)\) is the number of people at 5 a.m., and \(P(9)\) is the number of people at 9 a.m. The inequality says there were **more people at the beach at 9 a.m. than at 5 a.m.**

It does not say that the time with 5 people was earlier than the time with 9 people. It also does not merely say that 5 a.m. is earlier than 9 a.m.; that is true, but it is not what the inequality states.

---

## 5. Introduction to the domain and range of a function

### Intervals and interval notation

An **interval** is a set of numbers on the number line. You must say whether the endpoints are included.

**Closed interval.** All \(x\) from \(-3\) to \(2\), including both endpoints:

\[
-3 \le x \le 2, \qquad [-3, 2].
\]

Brackets mean the endpoints are included. Filled circles on a number line mean the same thing. Set notation:

\[
\{ x \in \mathbb{R} : -3 \le x \le 2 \}.
\]

**Open interval.** All \(x\) strictly between \(-1\) and \(4\):

\[
-1 < x < 4, \qquad (-1, 4).
\]

Parentheses and open circles mean the endpoints are excluded. Values such as \(-0.999\) and \(3.999\) are included; \(-1\) and \(4\) are not.

**Half-open interval.**

\[
-4 < x \le -1, \qquad (-4, -1].
\]

The left endpoint is excluded; the right endpoint is included.

**All real numbers except 1.**

\[
x \ne 1, \qquad x < 1 \text{ or } x > 1, \qquad (-\infty, 1) \cup (1, \infty).
\]

Infinity always uses a parenthesis, because infinity is not an endpoint that can be included.

### What is the domain of a function?

The **domain** of a function is the set of all inputs for which the function is defined.

For \(f(x) = \dfrac{2}{x}\):

- \(f(3) = \dfrac{2}{3}\)
- \(f(\pi) = \dfrac{2}{\pi}\)
- \(f(0) = \dfrac{2}{0}\) is undefined

So the domain is all real numbers except 0:

\[
\{ x \in \mathbb{R} : x \ne 0 \}.
\]

For \(g(y) = \sqrt{y - 6}\), the expression under the principal square root must be nonnegative:

\[
y - 6 \ge 0 \implies y \ge 6.
\]

The domain is \(\{ y \in \mathbb{R} : y \ge 6 \}\).

A function can be defined on only a few inputs. Suppose

\[
h(x) =
\begin{cases}
1 & \text{if \(x = \pi\)} \\
0 & \text{if \(x = 3\)}
\end{cases}
\]

Then \(h(\pi) = 1\) and \(h(3) = 0\), but \(h(4)\) and \(h(-1)\) are undefined. The domain is \(\{ \pi, 3 \}\).

### What is the range of a function?

The **range** is the set of all possible outputs of a function.

For \(f(x) = x^2\):

- Domain: all real numbers, because every real number can be squared.
- Range: all \(y \ge 0\). The graph is a parabola with vertex at the origin. Outputs can be \(0\), \(1\), \(\pi\), or \(e\), but never negative.

For \(g(x) = \dfrac{x^2}{x}\), simplify carefully:

\[
g(x) = x \quad \text{for } x \ne 0.
\]

At \(x = 0\) the original expression is \(\frac{0}{0}\), which is undefined. The graph looks like \(y = x\) with a hole at the origin.

- Domain: all real numbers except 0.
- Range: all real numbers except 0.

### Worked example: domain and range from graph

Assume each graph shows the entire function.

**Domain example 1.** The graph is not defined at \(x = -9\), \(-8.5\), or \(-8\). It starts at \(x = -6\), where \(f(-6) = 5\), and continues through \(x = 7\), where \(f(7) = 5\). Domain:

\[
-6 \le x \le 7.
\]

**Domain example 2.** The function is undefined through \(x = -1\) from the left. It starts at \(x = -1\), where \(f(-1) = -5\), and continues through \(x = 7\). Domain:

\[
-1 \le x \le 7.
\]

**Range example.** The lowest output is 0, and \(f(-4) = 0\). The highest output is 8, and \(f(7) = 8\). Range:

\[
0 \le f(x) \le 8.
\]

**Domain example 3.** The graph is defined from \(x = -2\) to \(x = 5\), including values between the integers. Sample readings: \(f(-2) = -4\) and \(f(-1) = -3\). Domain:

\[
-2 \le x \le 5.
\]

---

## 6. Determining the domain of a function

### Determining whether values are in domain of function

If \(x\) is in the domain, \(f(x)\) is a legitimate output. If the function is undefined at \(x\), then \(x\) is not in the domain.

**\(f(x) = \dfrac{x + 5}{x - 3}\)**

| \(x\) | \(f(x)\) | In the domain? |
| ---: | --- | --- |
| \(-5\) | \(\dfrac{0}{-8} = 0\) | yes |
| \(0\) | \(\dfrac{5}{-3} = -\dfrac{5}{3}\) | yes |
| \(3\) | \(\dfrac{8}{0}\) undefined | no |

A zero in the numerator is fine. A zero in the denominator is not.

**\(g(x) = \sqrt{3x}\)**

| \(x\) | \(g(x)\) | In the domain? |
| ---: | --- | --- |
| \(-3\) | \(\sqrt{-9}\) undefined | no |
| \(0\) | \(\sqrt{0} = 0\) | yes |
| \(2\) | \(\sqrt{6}\) | yes |

**\(h(x) = (x - 5)^2\)**

| \(x\) | \(h(x)\) | In the domain? |
| ---: | --- | --- |
| \(-1\) | \((-6)^2 = 36\) | yes |
| \(5\) | \(0^2 = 0\) | yes |
| \(10\) | \(5^2 = 25\) | yes |

Squaring zero is defined. All three values are in the domain.

### Examples finding the domain of functions

**\(f(x) = \dfrac{x + 5}{x - 2}\).** The denominator cannot be 0, so \(x \ne 2\). Domain: all real \(x\) except 2.

**\(g(x) = \sqrt{x - 7}\).** The radicand must be nonnegative:

\[
x - 7 \ge 0 \implies x \ge 7.
\]

Domain: all real \(x \ge 7\).

**\(h(x) = (x - 5)^2\).** Any real number can be squared. Domain: all real numbers.

### Worked example: determining domain word problem (real numbers)

Pooja’s plant began sprouting 2 days before she bought it. She had it for 98 days before it died. At its tallest it was 30 cm. Let \(h(t)\) be the height in centimeters \(t\) days after she bought it.

The input \(t\) is time, so values such as 1.5 days or 97.99 days make sense. The more appropriate number type is **real numbers**.

The plant’s story starts 2 days before purchase, so \(t = -2\), and ends 98 days after purchase, so \(t = 98\). Both endpoints are included:

\[
-2 \le t \le 98, \qquad [-2, 98].
\]

### Worked example: determining domain word problem (positive integers)

Thomas has 400 candy bars at 50 cents each. Let \(p(b)\) be the price in dollars of \(b\) candy bars.

You cannot buy a fraction of a candy bar. The more appropriate number type is **integers**.

The fewest bars is 0, and the most is 400. Both are allowed:

\[
0 \le b \le 400, \qquad b \in \mathbb{Z}.
\]

### Worked example: determining domain word problem (all integers)

Mason stands on the 5th step of a 15-step vertical ladder. Consecutive steps are 0.5 meters apart, and the first step is 0.5 meters above the ground. Let \(h(n)\) be the height of his feet after moving \(n\) steps. Positive \(n\) means up; negative \(n\) means down.

- \(h(0) = 2.5\), because he is still on the 5th step: \(5 \times 0.5 = 2.5\).
- \(h(1) = 3\).

He cannot move a fraction of a step. The more appropriate number type is **integers**.

From the 5th step he can go down 5 steps, so the lowest \(n\) is \(-5\). He can go up 10 steps to the 15th step, so the highest \(n\) is \(10\). Both endpoints are included:

\[
-5 \le n \le 10, \qquad n \in \mathbb{Z}.
\]

---

## 7. Recognizing functions

### Recognizing functions from graph

A function associates each allowed input with exactly one output. If one input could produce two outputs, the relationship is a **relation** but not a function.

The graph in the video includes these points:

| \(x\) | \(y\) |
| ---: | ---: |
| \(-1\) | \(3\) |
| \(2\) | \(-2\) |
| \(3\) | \(2\) |
| \(4\) | \(5\) and \(-1\) |

The function is not defined at \(x = 1\). At \(x = 4\), there are two outputs, 5 and \(-1\). A vertical line at \(x = 4\) intersects the graph twice. That is the **vertical line test**: if a vertical line hits the graph more than once, the graph is not a function. This graph is not a function.

### Does a vertical line represent a function?

The graph is the vertical line \(x = -2\). The only input is \(-2\), but that input is paired with infinitely many outputs: \((-2, 9)\), \((-2, 8)\), \((-2, 7)\), \((-2, 3.14159)\), and so on.

\(y\) is **not** a function of \(x\).

### Recognizing functions from table

| Person | Height |
| --- | --- |
| Joelle | 5 ft 6 in |
| Nathan | 4 ft 11 in |
| Stewart | 5 ft 11 in |
| LJ | 5 ft 6 in |
| Tariq | 6 ft 1 in |

Each person has exactly one height, so height is a function of person. Joelle and LJ both have height 5 ft 6 in, which is allowed: two inputs may share an output.

If the table also listed Stewart as 5 ft 3 in, then Stewart would have two heights. That would not be a function.

### Recognizing functions from verbal description

“The value of \(y\) is always 3 more than twice \(x\)” means

\[
y = 2x + 3.
\]

For any input \(x\) there is exactly one \(y\). If \(x = 0\), then \(y = 3\). If \(x = 1\), then \(y = 5\). So \(y\) **is** a function of \(x\).

### Recognizing functions from verbal description word problems

Jada orders Mother’s Day gifts. Shipping is \$4 for orders less than \$20, and \$7 for orders of \$20 or more.

Can the dollar amount of the order be a function of the shipping cost? The possible shipping costs are only \$4 and \$7.

- If shipping is \$4, the order could be \$1, \$1.50, \$7, \$19.99, or any amount less than \$20.
- If shipping is \$7, the order could be \$20, \$800, \$1,000,000, or any amount of \$20 or more.

Each shipping cost corresponds to many order amounts. The order amount is **not** a function of the shipping cost.

---

## 8. Maximum and minimum points

### Introducing minimum and maximum points

On a closed interval from \(a\) to \(b\), an **absolute maximum** is the highest value on the whole interval, and an **absolute minimum** is the lowest value on the whole interval. In the video’s graph, the absolute maximum is at the left endpoint \(a = 0\), and the absolute minimum is at the right endpoint \(b\).

A **relative maximum** is a local high point: larger than the nearby values, even if the function is higher somewhere else. If that point is at \(x = c\), then \(f(c)\) is a relative maximum value.

A **relative minimum** is a local low point. If that point is at \(x = d\), then \(f(d)\) is a relative minimum value, even if the function is lower somewhere else on the interval.

More formally, \(f(c)\) is a relative maximum if there is some \(h > 0\) such that

\[
f(c) \ge f(x) \quad \text{for all \(x\) in } (c - h, c + h).
\]

\(f(d)\) is a relative minimum if there is some \(h > 0\) such that

\[
f(d) \le f(x) \quad \text{for all \(x\) in } (d - h, d + h).
\]

### Worked example: absolute and relative extrema

**Relative extrema.** A relative maximum looks like the top of a hill or the peak of a mountain. It does not have to be the highest point on the whole graph. A relative minimum looks like the bottom of a valley. It does not have to be the lowest point on the whole graph.

In the video’s first graph, the instructor marks the hilltops as relative maxima and the valley bottoms as relative minima. A point that still has higher values immediately to one side is not a relative maximum.

A flat stretch is an edge case: every point on a constant interval can be both a relative maximum and a relative minimum, because nearby values are neither higher nor lower.

**Absolute extrema.** \(f(c)\) is an absolute maximum if \(f(c) \ge f(x)\) for every \(x\) in the domain. \(f(c)\) is an absolute minimum if \(f(c) \le f(x)\) for every \(x\) in the domain.

In the video’s second graph, the absolute maximum is the highest point on the curve, and the absolute minimum occurs at an endpoint. If a graph later stayed flat at the highest value, every point on that flat stretch could be an absolute maximum.

---

## 9. Intervals where a function is positive, negative, increasing, or decreasing

### Increasing, decreasing, positive or negative intervals

A function is **positive** where its graph is above the \(x\)-axis, and **negative** where its graph is below the \(x\)-axis.

In the video, the graph crosses the \(x\)-axis at \(x = a\), \(x = b\), and \(x = c\).

- Positive: \(a < x < b\), or \(x > c\).
- Negative: \(x < a\), or \(b < x < c\).

At the intercepts the function equals 0, so those points are neither positive nor negative.

A function is **increasing** where the outputs rise as the inputs increase, and **decreasing** where the outputs fall as the inputs increase. The video labels the turning points \(x = d\) and \(x = e\).

- Increasing: \(x < d\), or \(x > e\).
- Decreasing: \(d < x < e\).

At \(d\) and \(e\) the graph changes direction, so the function is neither increasing nor decreasing there.

The intervals where a function is positive or negative are not the same as the intervals where it is increasing or decreasing. Those ideas have to be checked separately.

### Worked example: positive & negative intervals

\(f(x) < 0\) means the graph is below the \(x\)-axis. On the first graph, the function is negative on a left-hand dip and again on a later dip. Any interval inside one of those regions works.

\(f(x) > 0\) means the graph is above the \(x\)-axis. On the later graphs, any interval where the curve stays above the axis works, including a region that rises off the top of the picture.

---

## 10. Interpreting features of graphs

### Graph interpretation word problem: temperature

\(T(t)\) is the temperature in New York City, in degrees Celsius, \(t\) hours after midnight. The graph starts at midnight with \(T(0) = -3\). The temperature reaches \(0^\circ\)C at 8 a.m. and has a relative maximum at 2 p.m. (\(t = 14\)).

Match each true statement to a graph feature:

| Statement | Feature |
| --- | --- |
| At midnight the temperature was \(-3^\circ\)C | \(y\)-intercept |
| The temperature was above zero between 8 a.m. and 8 p.m. | positive interval |
| It was getting warmer between 2 a.m. and 2 p.m. | increasing interval |

The temperature is negative from midnight to 8 a.m. and positive from 8 a.m. to 8 p.m. The graph is increasing from 2 a.m. to 2 p.m.

### Graph interpretation word problem: basketball

\(y(x)\) is the height of a basketball, in feet, as a function of horizontal distance \(x\), in feet. Mr. Theisen stands at \(x = 0\). The graph meets the \(y\)-axis at about **6 feet**, rises to a maximum of about **16 feet**, and then drops sharply at about **26 feet** horizontally and **10 feet** high, which is the height of the hoop.

The significance of the **\(y\)-intercept** is: the ball is released from Mr. Theisen’s hand at a height of 6 feet.

The other statements in the video are true, but they describe other features:

- He is shooting from 26 feet away: the location of the hoop, not the \(y\)-intercept.
- The rim is 10 feet high: the height where the ball meets the hoop.
- The maximum height is 16 feet: the maximum point of the graph.

---

## 11. Average rate of change

### Introduction to average rate of change

If \(d(t)\) is distance and the graph is a line, the rate of change is the slope. For the line on the left of the video, from \(t = 1\) to \(t = 2\) the distance goes from 4 meters to 7 meters:

\[
\frac{\Delta d}{\Delta t} = \frac{3}{1} = 3 \text{ meters per second}.
\]

On a line, that rate is the same between any two points.

The curve on the right does not have a constant rate. Instantaneous rate of change is the slope of a tangent line, which is a calculus idea. Algebra 1 uses **average rate of change**, the slope of a **secant line** through two points.

From \(t = 0\) to \(t = 1\): \(d(0) = 1\) and \(d(1) = 2\), so the average rate is

\[
\frac{2 - 1}{1 - 0} = 1 \text{ meter per second}.
\]

From \(t = 2\) to \(t = 3\): \(d(2) = 5\) and \(d(3) = 10\), so the average rate is

\[
\frac{10 - 5}{1} = 5 \text{ meters per second}.
\]

The average rate is higher on the second interval. If the two points get closer together, the secant slope gets closer to the tangent slope.

### Worked example: average rate of change from graph

Over which interval does \(y(x)\) have an average rate of change of \(-4\)?

The average rate of change on an interval is the slope of the line joining the endpoints. One choice is \(-1 \le x \le 1\). From the graph,

\[
y(-1) = 7, \qquad y(1) = -1.
\]

The slope is

\[
\frac{-1 - 7}{1 - (-1)} = \frac{-8}{2} = -4.
\]

That interval works. On the bowl-shaped part of the graph, the net change from one side to the other is 0, so the average rate of change there is 0.

### Worked example: average rate of change from table

A table gives \(y(-5) = 6\) and \(y(-2) = 0\). Find the average rate of change of \(y\) on \(-5 < x < -2\).

\[
\frac{\Delta y}{\Delta x} = \frac{0 - 6}{-2 - (-5)} = \frac{-6}{3} = -2.
\]

On average, each increase of 1 in \(x\) decreases \(y\) by 2.

---

## 12. Average rate of change word problems

### Average rate of change word problem: table

\(T(t)\) is the temperature in Windhoek, Namibia, in degrees Celsius, \(t\) hours after midnight.

| \(t\) | \(T(t)\) |
| ---: | ---: |
| 6 | 19 |
| 9 | 25 |
| 13 | 31 |

From 6 a.m. to 9 a.m.:

\[
\frac{25 - 19}{9 - 6} = \frac{6}{3} = 2^\circ\text{C per hour}.
\]

From 9 a.m. to 1 p.m.:

\[
\frac{31 - 25}{13 - 9} = \frac{6}{4} = 1.5^\circ\text{C per hour}.
\]

Both intervals rose by \(6^\circ\)C, but the first interval was shorter. The temperature increased faster **between 6 a.m. and 9 a.m.**

### Average rate of change word problem: graph

Teresa jumps from 700 meters. Her height decreases, faster and faster, until about 10 seconds, when she deploys the parachute. After that her height still decreases, but more slowly.

Between 3 seconds and 8 seconds, the graph is approximately:

\[
H(3) \approx 650, \qquad H(8) \approx 375.
\]

The average rate of change is

\[
\frac{375 - 650}{8 - 3} = \frac{-275}{5} = -55 \text{ meters per second}.
\]

The sentence says her height **decreased** on average by approximately **55** meters per second. The word “decreased” already carries the negative sign, so the blank is 55, not \(-55\). If the question asked for the average rate of change of height, the answer would be \(-55\) meters per second.

### Average rate of change review

The average rate of change of \(f\) on \(a \le x \le b\) is

\[
\frac{f(b) - f(a)}{b - a}.
\]

It measures how much the function changed per unit, on average, and it equals the slope of the line joining the endpoints.

**Example 1: from a graph.** On \(0 \le x \le 9\), the graph shows \(f(0) = -7\) and \(f(9) = 3\):

\[
\frac{3 - (-7)}{9 - 0} = \frac{10}{9}.
\]

**Example 2: from an equation.** For \(g(x) = x^3 - 9x\) on \(1 \le x \le 6\):

\[
g(1) = -8, \qquad g(6) = 162,
\]

\[
\frac{162 - (-8)}{6 - 1} = \frac{170}{5} = 34.
\]

**Practice.** From a graph, \(g(-8) = -8\) and \(g(-2) = 3\). On \(-8 \le x \le -2\),

\[
\frac{3 - (-8)}{-2 - (-8)} = \frac{11}{6}.
\]

**Practice.** For \(f(x) = x^2 + 10\) on \(-2 \le x \le 3\):

\[
f(-2) = 14, \qquad f(3) = 19,
\]

\[
\frac{19 - 14}{3 - (-2)} = 1.
\]

**Practice.** The Windhoek table from the previous video again shows that the temperature increased faster between 6 a.m. and 9 a.m., at \(2^\circ\)C per hour, than between 9 a.m. and 1 p.m., at \(1.5^\circ\)C per hour.

---

## 13. Intro to inverse functions

### Intro to inverse functions

If \(f(x) = 2x + 4\), then \(f(2) = 8\) and \(f(3) = 10\). The function maps 2 to 8 and 3 to 10. An **inverse function** \(f^{-1}\) maps those outputs back: 8 to 2, and 10 to 3.

To find the inverse, set \(y = 2x + 4\) and solve for \(x\):

\[
y - 4 = 2x \implies x = \frac{1}{2}y - 2.
\]

Rename the input as \(x\):

\[
f^{-1}(x) = \frac{1}{2}x - 2.
\]

The graph of \(f\) has \(y\)-intercept 4 and slope 2. The graph of \(f^{-1}\) has \(y\)-intercept \(-2\) and slope \(\frac{1}{2}\). The two graphs are reflections of each other across the line \(y = x\).

Check: \(f(0) = 4\), and \(f^{-1}(4) = \frac{1}{2}(4) - 2 = 0\).

### Intro to inverse functions

Inverse functions reverse each other. If \(f\) takes 1 to \(x\), 2 to \(z\), and 3 to \(y\), then \(f^{-1}\) takes \(x\) to 1, \(y\) to 3, and \(z\) to 2.

The inputs of \(f\) are the outputs of \(f^{-1}\), and the outputs of \(f\) are the inputs of \(f^{-1}\). Therefore:

- the domain of \(f\) is the range of \(f^{-1}\);
- the range of \(f\) is the domain of \(f^{-1}\).

The formal definition is

\[
f(a) = b \iff f^{-1}(b) = a.
\]

**Example 1: mapping diagram.** A diagram shows \(h(6) = 9\). Then \(h^{-1}(9) = 6\).

**Check.** A diagram shows \(g(-1) = 3\). Then \(g^{-1}(3) = -1\).

**Example 2: graph.** The graph of \(g\) shows \(g(-3) = -7\). Then \(g^{-1}(-7) = -3\).

**Check.** The graph of \(h\) shows \(h(-2) = 4\). Then \(h^{-1}(4) = -2\).

**Check.** If \(f(x) = 3x - 2\), find \(f^{-1}(7)\). Solve \(3x - 2 = 7\):

\[
3x = 9 \implies x = 3.
\]

So \(f(3) = 7\), and \(f^{-1}(7) = 3\).

**Graphical connection.** If \((a, b)\) is on \(y = f(x)\), then \((b, a)\) is on \(y = f^{-1}(x)\).

| \(x\) | \(f(x)\) |
| ---: | ---: |
| \(-2\) | \(\frac{1}{4}\) |
| \(-1\) | \(\frac{1}{2}\) |
| \(0\) | \(1\) |
| \(1\) | \(2\) |
| \(2\) | \(4\) |

| \(x\) | \(f^{-1}(x)\) |
| ---: | ---: |
| \(\frac{1}{4}\) | \(-2\) |
| \(\frac{1}{2}\) | \(-1\) |
| \(1\) | \(0\) |
| \(2\) | \(1\) |
| \(4\) | \(2\) |

The graphs of a function and its inverse are reflections across \(y = x\).

**Check.** The graph of \(y = h(x)\) passes through \((6, 0)\), so the inverse must pass through \((0, 6)\). The matching graph is the line through \((-2, 0)\) and \((0, 6)\).

**Check.** The graph of \(y = h(x)\) is the segment from \((5, 1)\) to \((2, 7)\). The inverse is the segment from \((1, 5)\) to \((7, 2)\).

**Why study inverses?** The formula \(C = \frac{5}{9}(F - 32)\) converts Fahrenheit to Celsius. The reverse conversion, \(F = \frac{9}{5}C + 32\), is the inverse function. Solving an equation by isolating a variable also undoes the operations around that variable, which is the same idea.

### Inputs & outputs of inverse functions

A table defines an invertible function \(f\). From the video:

\[
f(-9) = 5, \qquad f(9) = 8.
\]

Then \(f(f(-9) + 1) = f(5 + 1) = f(6)\). The table gives \(f(6) = -7\).

The function is invertible because it is one-to-one: no two inputs share an output.

To evaluate \(f^{-1}(8)\), find the input whose output is 8. Since \(f(9) = 8\),

\[
f^{-1}(8) = 9.
\]

Swapping the table columns gives the inverse. The video lists:

| \(x\) | \(f^{-1}(x)\) |
| ---: | ---: |
| \(5\) | \(-9\) |
| \(7\) | \(-7\) |
| \(13\) | \(5\) |
| \(-7\) | \(6\) |
| \(8\) | \(9\) |
| \(12\) | \(11\) |

The original table, recovered by swapping those pairs, is:

| \(x\) | \(f(x)\) |
| ---: | ---: |
| \(-9\) | \(5\) |
| \(-7\) | \(7\) |
| \(5\) | \(13\) |
| \(6\) | \(-7\) |
| \(9\) | \(8\) |
| \(11\) | \(12\) |

Evaluate \(f(f^{-1}(7))\):

\[
f^{-1}(7) = -7, \qquad f(-7) = 7.
\]

Evaluate \(f^{-1}(f^{-1}(13))\):

\[
f^{-1}(13) = 5, \qquad f^{-1}(5) = -9.
\]

### Graphing the inverse of a linear function

The graph of \(h\) is a dashed segment. From the endpoints:

\[
h(-8) = 1, \qquad h(3) = -4.
\]

The inverse swaps those pairs:

\[
h^{-1}(1) = -8, \qquad h^{-1}(-4) = 3.
\]

The graph of \(h^{-1}\) is the segment from \((1, -8)\) to \((-4, 3)\). Reflecting the original segment across \(y = x\) gives the same segment.

### Finding inverse functions: linear

Find the inverse of \(f(x) = -x + 4\).

Set \(y = -x + 4\) and solve for \(x\):

\[
y - 4 = -x \implies x = -y + 4.
\]

So

\[
f^{-1}(x) = -x + 4.
\]

This function is its own inverse. Its graph is perpendicular to \(y = x\), so reflecting it across \(y = x\) gives the same line. Check: \(f(2) = 2\), \(f(4) = 0\), \(f(5) = -1\), and \(f^{-1}(-1) = 5\).

Find the inverse of \(g(x) = -2x - 1\).

Set \(y = -2x - 1\):

\[
y + 1 = -2x \implies x = -\frac{y}{2} - \frac{1}{2}.
\]

So

\[
g^{-1}(x) = -\frac{x}{2} - \frac{1}{2}.
\]

The inverse has \(y\)-intercept \(-\frac{1}{2}\) and slope \(-\frac{1}{2}\). Its graph is the reflection of the graph of \(g\) across \(y = x\).

### Functions: FAQ

- A function is a rule that matches inputs to outputs. Inputs and outputs do not have to be numbers.
- Functions model physical processes, such as the motion of a car or population growth, and they are used to analyze data, such as the rate of change of profits.
- The **domain** is the set of possible inputs. The **range** is the set of outputs the function can produce.
- A relationship is a function if every input corresponds to exactly one output.
- Function notation \(f(x)\) means the output of \(f\) when the input is \(x\).
- An **absolute** maximum or minimum is the highest or lowest point on the entire function. A **relative** maximum or minimum is a local high or low point.
- A function is **increasing** on an interval if the outputs get larger as the inputs increase, and **decreasing** if the outputs get smaller as the inputs increase.
- The **average rate of change** is the change in output divided by the change in input.
- **Inverse functions** undo each other. If you plug the output of a function into its inverse, you get back the original input.
