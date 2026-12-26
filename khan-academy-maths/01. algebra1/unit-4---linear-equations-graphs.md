# Unit 4: Linear equations & graphs

These notes follow the Khan Academy Algebra 1 unit [Linear equations & graphs](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:linear-equations-graphs). Each section matches a lesson video or article, and the worked examples are the ones used in those lessons.

---

## 1. Two-variable linear equations intro

### Two-variable linear equations intro

A **linear equation** in two variables is an equation whose solutions, when graphed, form a straight line.

**Example.** y = 2x - 3.

| x | y = 2x - 3 | Point |
| ---: | ---: | :--- |
| 0 | -3 | (0, -3) |
| 1 | -1 | (1, -1) |
| 2 | 1 | (2, 1) |

Those points lie on a line. Integer values of x are enough to see the pattern, but every real x works. For x = -1/2:

y = 2(-1/2) - 3 = -4,

so (-1/2, -4) is also on the line.

A point on the line is a solution. A point off the line is not. If x = 5, the line shows y = 7, and 2(5) - 3 = 7, so (5, 7) is a solution. The point (5, 3) is not.

**Another linear equation.** 4x - 3y = 12.

- If x = 0, then -3y = 12, so y = -4. The point is (0, -4).
- If y = 0, then 4x = 12, so x = 3. The point is (3, 0).

Those two points determine the line.

**Not linear.** These equations do not graph as lines:

- y = x², a curve
- xy = 12
- 5/x + y = 10

A two-variable equation is linear when every term is either a constant or a constant times a variable to the first power. There is no x², no xy, and no division by a variable.

### Solutions to 2-variable equations

A solution of a one-variable equation is a number. A solution of a two-variable equation is an **ordered pair** (x, y).

**Example.** Which ordered pair solves -3x - y = 6?

Try (-4, 4):

-3(-4) - 4 = 12 - 4 = 8 ≠ 6.

That pair is not a solution.

Try (-3, 3):

-3(-3) - 3 = 9 - 3 = 6.

That pair is a solution.

### Worked example: solutions to 2-variable equations

**Example.** Which ordered pair solves 4x - 1 = 3y + 5?

Try (3, 2):

4(3) - 1 = 11, 3(2) + 5 = 11.

Both sides equal 11, so (3, 2) is a solution.

Try (2, 3):

4(2) - 1 = 7, 3(3) + 5 = 14.

7 ≠ 14, so (2, 3) is not a solution.

### Completing solutions to 2-variable equations

If one coordinate of a solution is given, substitute it and solve for the other coordinate.

**Example.** Complete the table so each row is a solution of

-3x + 7y = 5x + 2y.

Find y when x = -5:

-3(-5) + 7y = 5(-5) + 2y

15 + 7y = -25 + 2y

5y = -40

y = -8.

So (-5, -8) is a solution.

Find x when y = 8:

-3x + 7(8) = 5x + 2(8)

-3x + 56 = 5x + 16

40 = 8x

x = 5.

So (5, 8) is a solution. Those two points can be used to graph the line.

A faster method is to rewrite the original equation first. Collecting like terms gives

5y = 8x, y = (8/5)x.

Then x = -5 immediately gives y = -8, and y = 8 immediately gives x = 5.

---

## 2. Slope

### Intro to slope

**Slope** measures how steep a line is. It is the change in the vertical direction divided by the change in the horizontal direction:

slope = (Δ y)/(Δ x).

The Greek letter delta, Δ, means “change in.”

**Magenta line in the video.** Start at a point, move 1 unit right, and the line rises 2 units. So the slope is 2/1 = 2. Moving 3 units right, the line rises 6 units, and 6/3 = 2. The ratio is the same no matter where you start.

A slope of 2 means: for any increase in the horizontal direction, the vertical increase is twice as large.

**Blue line in the video.** Move 2 units right and the line rises 2 units. The slope is 2/2 = 1. For every 1 unit increase in x, y increases by 1. The same ratio holds when you move left: a change of -2 in x comes with a change of -2 in y, and (-2)/(-2) = 1.

### Positive & negative slope

- Slope 1: as x increases by 1, y increases by 1.
- Slope 2: as x increases by 1, y increases by 2. This line is steeper.
- Slope -1: as x increases by 1, y decreases by 1. The line slopes downward.
- Slope -2: as x increases by 1, y decreases by 2. The line slopes downward more steeply.

A larger positive slope means a faster increase. A more negative slope means a faster decrease.

### Worked example: slope from graph

Pick two points with easy-to-read integer coordinates.

From the video graph, one pair of points is (-3, -3) and (0, -1):

Δ x = 3, Δ y = 2, slope = 2/3.

Another pair, going the other way, is from x = 3 down to x = -3:

Δ y = -4, Δ x = -6, slope = -4/-6 = 2/3.

Any two points on the same line give the same slope, as long as the changes are measured consistently.

### Graphing a line given point and slope

**Example.** Graph the line with slope -2 that contains (4, -3).

Plot (4, -3). Slope -2 means that when x increases by 1, y decreases by 2. From (4, -3), that gives the second point (5, -5). Draw the line through those two points.

You can also move the other way: if x decreases by 1, y increases by 2. From (4, -3), that gives (3, -1). Both choices produce the same line.

### Calculating slope from tables

**First table in the video.** Points include (2, 4) and (3, 1).

Δ x = 3 - 2 = 1, Δ y = 1 - 4 = -3, slope = -3/1 = -3.

**Second table in the video.** The middle two pairs go from x = 1 to x = 5 and from y = 7 to y = 13:

Δ x = 4, Δ y = 6, slope = 6/4 = 3/2.

If the table represents a line, any two rows give the same slope.

### Worked example: slope from two points

Find the slope of the line through (4, 2) and (-3, 16).

From (4, 2) to (-3, 16):

Δ x = -3 - 4 = -7, Δ y = 16 - 2 = 14, slope = 14/-7 = -2.

From (-3, 16) to (4, 2):

Δ x = 7, Δ y = -14, slope = -14/7 = -2.

The slope is negative, so the line slopes downward: as x increases, y decreases.

The formula version of the same calculation is

m = (y₂ - y₁)/(x₂ - x₁).

### Slope review

- From a graph through (0, 5) and (4, 2): slope = (2 - 5)/(4 - 0) = -3/4.
- From two solutions (11.4, 11.5) and (12.7, 15.4):

(15.4 - 11.5)/(12.7 - 11.4) = 3.9/1.3 = 3.

- Practice graph through (1, 2) and (4, 4): slope = 2/3.

---

## 3. Horizontal & vertical lines

### Slope of a horizontal line

**Example.** Find the slope of the line through (7, -1) and (-3, -1).

Both points have y = -1, so the line is horizontal.

From (-3, -1) to (7, -1):

Δ x = 10, Δ y = 0, slope = 0/10 = 0.

From (7, -1) to (-3, -1):

Δ x = -10, Δ y = 0, slope = 0/-10 = 0.

A horizontal line has slope 0. The y-value never changes.

### Horizontal & vertical lines

**Equation of a horizontal line.** The horizontal line through (-4, 6) has equation y = 6. For every x, y stays 6.

**Slope of y = -4.** This is a horizontal line. As x changes, y stays -4, so the slope is 0.

**Slope of x = -3.** This is a vertical line. As y changes, x stays -3, so Δ x = 0. Slope would require dividing by 0, so the slope is **undefined**.

**Equation of a vertical line.** The vertical line through (-5, -2) has equation x = -5. For every y, x stays -5.

---

## 4. x-intercepts and y-intercepts

### Intro to intercepts

An **intercept** is a point where a graph meets an axis.

- The **x-intercept** is where the graph meets the x-axis. There, y = 0.
- The **y-intercept** is where the graph meets the y-axis. There, x = 0.

**Example.** y = (1/2)x - 3.

| x | y |
| ---: | ---: |
| 0 | -3 |
| 2 | -2 |
| 4 | -1 |

The y-intercept is (0, -3). The graph meets the x-axis at (6, 0). Check: (1/2)(6) - 3 = 0.

**Example.** 5x + 6y = 30.

- Set x = 0: 6y = 30, so y = 5. The y-intercept is (0, 5).
- Set y = 0: 5x = 30, so x = 6. The x-intercept is (6, 0).

### x-intercept of a line

**Example.** The graph of 2y + 3x = 7 meets the x-axis a little past 2. Find the exact x-intercept.

Set y = 0:

2(0) + 3x = 7, 3x = 7, x = 7/3.

7/3 = 2 1/3, which matches the graph. The x-intercept is 7/3, or the point (7/3, 0).

### Intercepts from an equation

**Example.** Find the intercepts of -5x + 4y = 20, then graph the line.

x-intercept: set y = 0.

-5x = 20, x = -4.

The point is (-4, 0).

y-intercept: set x = 0.

4y = 20, y = 5.

The point is (0, 5). Two points determine the line, so connect (-4, 0) and (0, 5).

### Intercepts from a table

**Example.** A table of a linear function includes:

| x | y |
| ---: | ---: |
| -2 | 8 |
| 1 | 2 |
| 2 | 0 |
| 4 | -4 |

The table already shows the x-intercept: when x = 2, y = 0, so the x-intercept is 2, or the point (2, 0).

The y-intercept is the y-value when x = 0, which is not in the table. Because the relationship is linear, the rate of change is constant. From x = 1 to x = 2, y drops from 2 to 0, so y decreases by 2 when x increases by 1. Filling in the skipped values:

| x | y |
| ---: | ---: |
| -2 | 8 |
| -1 | 6 |
| 0 | 4 |
| 1 | 2 |
| 2 | 0 |
| 4 | -4 |

The y-intercept is 4, or the point (0, 4). The constant slope is -2.

### Intercepts of lines review

- Graph example: x-intercept (5, 0), y-intercept (0, 4).
- Table example:

| x | y |
| ---: | ---: |
| 1 | -9 |
| 3 | -6 |
| 5 | -3 |

Each time x increases by 2, y increases by 3. Continuing the pattern, y = 0 when x = 7, so the x-intercept is (7, 0). Going backward from (1, -9), the y-intercept is (0, -10.5).

- Equation example: 3x + 2y = 5.
  - y-intercept: 2y = 5, so y = 5/2. Point: (0, 5/2).
  - x-intercept: 3x = 5, so x = 5/3. Point: (5/3, 0).
- Practice graph: x-intercept (-7, 0), y-intercept (0, 2).

---

## 5. Applying intercepts and slope

In a real situation, the axes have meanings. The y-intercept is the starting amount. The slope is the constant rate of change. The x-intercept is when the quantity on the vertical axis reaches 0.

### Slope, x-intercept, y-intercept meaning in context

Glen drains a baby’s bathtub. The graph shows liters of water left against minutes since he started draining.

- **y-intercept:** 15 liters. That is how much water was in the tub when draining started.
- **Slope:** from 1 minute to 2 minutes, the water goes from 12 liters to 9 liters. The tub drains 3 liters per minute, or 6 liters every 2 minutes.
- **x-intercept:** 5 minutes. That is when the tub is empty. Check: 15 ÷ 3 = 5.

### Slope and intercept meaning in context

Flynn’s sister loans him money, and he pays her back over time. The graph shows weeks since the loan against money still owed.

- The **slope** is the repayment rate. From week 1 to week 2, the amount owed drops from \$15 to \$10, so he pays \$5 per week.
- The **x-intercept** is 4 weeks. That is how long it takes to pay the loan back, because the amount owed is then 0.
- The **y-intercept** is \$20. That is how much he owed at the start.

The question “How long did it take Flynn to pay back the loan?” is answered by the x-intercept.

### Slope and intercept meaning from a table

Felipe feeds his dog the same amount every day. After opening a bag:

| Days | Food remaining (kg) |
| ---: | ---: |
| 14 | 14 |
| 21 | 10.5 |
| 28 | 7 |

Every 7 days, 3.5 kg is used. Every 14 days, 7 kg is used.

- Going back 14 days from day 14, the remaining food increases by 7 kg. The bag started with **21 kg**. That is the y-intercept, (0, 21).
- Slope:

(-7 kg)/(14 days) = -1/2 kg per day.

The dog eats half a kilogram a day.

- After day 28, 7 kg remain. At 0.5 kg per day, that lasts 14 more days. The bag is empty on day **42**. That is the x-intercept.

### Finding slope and intercepts from tables

Kaya rides toward a tree at a constant speed.

| Tire rotations | Distance to tree (m) |
| ---: | ---: |
| 4 | 22.5 |
| 8 | 12.5 |
| 12 | 2.5 |

Every 4 rotations, she gets 10 meters closer.

- Starting distance: going back 4 rotations from 22.5 m adds 10 m, so the tree was **32.5 m** away at 0 rotations. That is the y-intercept.
- Distance per rotation: 10/4 = 2.5 meters. The slope is -2.5 meters per rotation, because the distance to the tree is decreasing.
- Rotations to reach the tree: after 12 rotations she is 2.5 m away, so one more rotation reaches the tree. Total: **13 rotations**. That is the x-intercept.

### Linear functions word problem: fuel

Karl fills his truck with 400 liters of fuel. The truck uses 0.8 liters per kilometer. Graph remaining fuel against distance driven.

- At 0 km, fuel is 400 L. Point: (0, 400).
- After 100 km, fuel used is 0.8 × 100 = 80 L, so 320 L remain. Point: (100, 320).

Those two points determine the line. Fuel decreases as distance increases, so the line slopes downward. The truck runs out of fuel at 500 km, because 400 / 0.8 = 500.

---

## 6. Modeling with linear equations and inequalities

### Comparing linear rates example

A gryphon flies east over a castle at 50 km/h. Forty-two minutes later, a dragon flies east over the same castle at 225 km/h. How many minutes after the dragon passes the castle does it catch the gryphon? How far east of the castle are they then?

Let t be the number of minutes the dragon has flown since the castle.

Dragon distance, converting minutes to hours:

225 (km)/h × t min × (1 h)/(60 min) = (225/60)t km.

Gryphon time is t + 42 minutes:

50 (km)/h × (t + 42) min × (1 h)/(60 min) = (5/6)(t + 42) = (5/6)t + 35 km.

They meet when the distances are equal:

(225/60)t = (5/6)t + 35.

5/6 = 50/60, so

(175/60)t = 35, t = 35 × 60/175 = 12.

The dragon catches the gryphon after **12 minutes**. The distance is

225/60 × 12 = 45 km.

If t instead means minutes since the **gryphon** passed the castle, the catch-up time is 12 + 42 = 54 minutes. After that, the dragon is farther east. The inequality depends on how t is defined: t > 12 if t starts when the dragon passes the castle, and t > 54 if t starts when the gryphon passes the castle.

### Linear equations & graphs: FAQ

- A two-variable linear equation graphs as a straight line.
- Slope is change in y divided by change in x.
- Horizontal lines have slope 0. Vertical lines have undefined slope.
- The x-intercept is where the graph crosses the x-axis. The y-intercept is where it crosses the y-axis.
- Modeling with linear equations and inequalities means using those ideas to describe real situations.
- These ideas appear throughout mathematics, science, engineering, and business.

---

## 7. What to practice after this unit

- Test whether an ordered pair satisfies a two-variable equation, and complete a missing coordinate.
- Find slope from a graph, a table, or two points, and graph a line from a point and a slope.
- Recognize horizontal lines as y = k with slope 0, and vertical lines as x = k with undefined slope.
- Find intercepts from a graph, an equation, or a table, including tables that skip x = 0 or y = 0.
- In a context, read the y-intercept as the starting amount, the slope as the rate, and the x-intercept as the time or input when the output is 0.
- Compare two constant rates by writing distances or amounts in the same units and setting them equal.
