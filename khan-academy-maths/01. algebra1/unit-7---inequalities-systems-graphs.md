# Unit 7: Inequalities (systems & graphs)

These notes follow the Khan Academy Algebra 1 unit [Inequalities (systems & graphs)](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:inequalities-systems-graphs). Each section matches a Learn video or article, and the worked examples are the ones used in those lessons.

Khan Academy’s unit description: if it takes someone in a cooking competition 30 seconds to chop an onion and 18 seconds to chop a carrot, and their goal is to chop at least 20 of these vegetables in a time limit of 540 seconds, what can they do? Use a system of linear inequalities. This unit covers checking solutions, graphing one inequality, graphing a system of inequalities, and using inequalities to model constraints.

The creativity-break video at the end of the unit is skipped because it does not contain math instruction.

---

## 1. Checking solutions of two-variable inequalities

### Testing solutions to inequalities

Determine whether the ordered pairs (3, 5) and (1, -7) are solutions of

5x - 3y ≥ 25.

Substitute (3, 5):

5(3) - 3(5) = 15 - 15 = 0.

0 ≥ 25 is false, so (3, 5) is **not** a solution.

Substitute (1, -7):

5(1) - 3(-7) = 5 + 21 = 26.

26 ≥ 25 is true, so (1, -7) **is** a solution.

To visualize the inequality, rewrite it in slope-intercept form. Subtract 5x:

-3y ≥ -5x + 25.

Divide by -3 and reverse the inequality:

y ≤ (5/3)x - 25/3.

The boundary has y-intercept -25/3 = -8 1/3 and slope 5/3. Because of ≤, the boundary is included and the solution is the line together with everything **below** it. The point (3, 5) lies above the line. The point (1, -7) lies in the solution region.

### Testing solutions to systems of inequalities

Is (2, 5) a solution of

y ≥ 2x + 1
x > 1 ?

A solution must satisfy **both** inequalities.

First inequality:

5 ≥ 2(2) + 1 ⇒ 5 ≥ 5.

True, because of the “or equal to.”

Second inequality:

2 > 1.

True.

So (2, 5) **is** a solution of the system.

---

## 2. Graphing two-variable inequalities

### Intro to graphing two-variable inequalities

Graph y ≤ 4x + 3.

The boundary is y = 4x + 3: y-intercept 3, slope 4. Points on that line include (0, 3), (1, 7), and (-1, -1).

The inequality also includes y < 4x + 3:

- When x = 0, y < 3.
- When x = -1, y < -1.
- When x = 1, y < 7.

For any x, the point on the line is 4x + 3, and every smaller y also works. The graph is the **solid** line y = 4x + 3 with the region **below** it shaded. A solid line is used because the inequality includes equality.

If the inequality were only y < 4x + 3, the line would be **dashed**, because points on the line would not be solutions.

Graph y > -x/2 - 6.

First graph the boundary y = (-1/2)x - 6: y-intercept -6, slope -1/2. From (0, -6), move 2 right and 1 down, or 2 left and 1 up.

The inequality is strictly greater than, so the boundary is dashed. For any x, the y-values that work are the ones **above** the line. Shade above the dashed line.

### Graphing two-variable inequalities

Graph y < 3x + 5.

The related equation is y = 3x + 5: slope 3, y-intercept 5.

Check a sample x. When x = 1, 3(1) + 5 = 8, so the inequality says y < 8. The point (1, 8) is on the boundary and is **not** included. All smaller y-values for that x are included.

The same reasoning works for every x. Draw the boundary as a **dashed** line through (0, 5), (1, 8), (-1, 2), and so on, then shade **below** the line.

### Two-variable inequalities from their graphs

A graph shows a **solid** red line with the region **above** it shaded. The line is included, so the inequality uses ≥.

Read the line:

- y-intercept: (0, -2), so b = -2.
- Slope: from that intercept, moving 2 right drops 1, so m = -1/2. Moving 4 left rises 2, which gives the same slope 2/-4 = -1/2.

The line is y = (-1/2)x - 2.

Check a sample: when x = 2, the line gives y = -3. The shaded region includes y = -3 and every larger y. The inequality is

y ≥ (-1/2)x - 2.

### Intro to graphing systems of inequalities

Graph the solution set of

y > x - 8
y < 5 - x

The solution of a system is the set of points that satisfy **both** inequalities: the overlap of the two solution regions.

First inequality. The boundary is y = x - 8: y-intercept -8, x-intercept 8, slope 1. The inequality is strict, so the line is dashed. y > x - 8 means shade **above** the line. Check: (0, 0) works because 0 > -8. The point (10, 0) fails because 0 > 2 is false.

Second inequality. The boundary is y = 5 - x, or y = -x + 5: y-intercept 5, x-intercept 5, slope -1. The inequality is strict, so the line is dashed. y < 5 - x means shade **below** the line. Check: (0, 0) works because 0 < 5. The point (0, 10) fails because 10 < 5 is false.

The system’s solution is the overlap: below the dashed line y = 5 - x and above the dashed line y = x - 8. Neither boundary is included.

### Graphing systems of inequalities

Determine the solution set of

y ≥ 2x + 1
y < 2x - 5
x > 1

First inequality. Boundary y = 2x + 1: intercept 1, slope 2. Greater than or equal to means a **solid** line and shade **above**.

Second inequality. Boundary y = 2x - 5: intercept -5, slope 2. These two lines are parallel. Strictly less than means a **dashed** line and shade **below**.

The first region is above y = 2x + 1. The second region is below y = 2x - 5. Those two regions do not overlap: they are separated by the strip between the parallel lines. Already the first two inequalities have **no** common solutions.

The third inequality, x > 1, is a dashed vertical line at x = 1 with shading to the right. Some points satisfy the first and third inequalities, and some satisfy the second and third, but nothing satisfies all three. The solution set is the **empty set**.

### Graphing inequalities (x-y plane) review

The graph of a two-variable linear inequality is a line with one side shaded. In the article’s opening example, the origin (0, 0) is a solution because it lies in the shaded region, while (4, 4) is not a solution because it lies outside the shaded region.

**Example 1.** Graph 4x + 8y ≤ -24.

4x + 8y ≤ -24
8y ≤ -4x - 24
y ≤ (-1/2)x - 3

Shade **below** because y is less than or equal to the other side. Draw a **solid** line because equality is included.

**Example 2.** Graph -12x - 4y < 5.

-12x - 4y < 5
-4y < 12x + 5
y > -3x - 5/4

Dividing by -4 reverses the inequality. Shade **above**. Draw a **dashed** line because equality is not included.

**Example 3.** A graph is shaded above a dashed line with y-intercept -2 and slope 4/1 = 4. Shading above means >. A dashed line means equality is excluded. The inequality is

y > 4x - 2.

**Practice.** Which graph represents 8x - 5y < 3?

8x - 5y < 3
-5y < -8x + 3
y > (8/5)x - 3/5

Dividing by -5 reverses the inequality. The correct graph is a dashed line through (-4, -7) and (6, 9), shaded **above**.

**Practice.** A graph is shaded above a solid line with y-intercept -6 and slope 6/3 = 2. The inequality is

y ≥ 2x - 6.

---

## 3. Modeling with linear inequalities

### Writing two-variable inequalities word problem

Fabiano wants to score **at least 6.5 points** in a chess tournament. A win is worth 1 point. A draw is worth 0.5 points. Let W be the number of wins and D the number of draws.

Points from wins: W.  
Points from draws: 0.5D.  
Total score: W + 0.5D.

“At least 6.5” includes 6.5, so the inequality is

W + 0.5D ≥ 6.5.

If the problem had said “more than 6.5,” the inequality would have been strict.

### Solving two-variable inequalities word problem

Ezra waters sunflowers and lilies. Each sunflower needs **0.7 liters**. Each lily needs **0.5 liters**. He has **11 liters**. Let S be sunflowers and L lilies:

0.7S + 0.5L ≤ 11.

The first term is water for sunflowers. The second term is water for lilies. The sum cannot exceed 11 liters.

Ezra waters **10 lily plants**, so L = 10:

0.7S + 0.5(10) ≤ 11 ⇒ 0.7S + 5 ≤ 11 ⇒ 0.7S ≤ 6.

Divide by the positive number 0.7:

S ≤ 6/0.7 = 60/7 = 8 4/7.

He waters whole plants, so the largest whole number that satisfies S ≤ 8 4/7 is **8**. He can water at most **8** sunflower plants.

### Interpreting two-variable inequalities word problem

Goku wants **over 9000** comments. Each cat video gets the same number of comments, and each dog video gets the same number of comments. The inequality is

750C + 450D > 9000,

where C is cat videos and D is dog videos.

Each cat video gets **750** comments, because 750C is the total from cat videos. Each dog video gets **450** comments, because 450D is the total from dog videos.

Can he reach the goal with **8 cat videos** and **7 dog videos**?

750(8) + 450(7) = 6000 + 3150 = 9150.

9150 > 9000, so **yes**.

### Modeling with systems of inequalities

Luis has a **\$25** gift card. Songs cost **\$0.89** and games cost **\$1.99**. He wants at least **15** items. Let s be songs and g games.

At least 15 items:

s + g ≥ 15.

Spend at most \$25:

0.89s + 1.99g ≤ 25.

Graph only the first quadrant, because he cannot buy a negative number of songs or games. In the video the axes are scaled by 2, with songs on the vertical axis and games on the horizontal axis.

For s + g = 15: when g = 0, s = 15; when s = 0, g = 15. The inequality s + g ≥ 15 is the region on and above that line. For example, 8 games and 16 songs is 24 items, which meets the first constraint.

For 0.89s + 1.99g = 25:

- When s = 0, g = 25/1.99 ≈ 12.56.
- When g = 0, s = 25/0.89 ≈ 28.08.

The inequality 0.89s + 1.99g ≤ 25 is the region on and below that line.

The possible purchases are the overlap: on or above s + g = 15 and on or below the cost line. Integer combinations in that region work. Two examples from the video: **4 games and 14 songs**, and **2 games and 16 songs**.

### Writing systems of inequalities word problem

A cupcake needs **35 grams of sugar** and **50 grams of flour**. A muffin needs **30 grams of sugar** and **65 grams of flour**. Shawna needs to use **at least 460 grams of sugar** and **at most 970 grams of flour**. Let C be cupcakes and M muffins.

Sugar:

35C + 30M ≥ 460.

Flour:

50C + 65M ≤ 970.

Pairs (C, M) that satisfy both inequalities are the combinations she can make.

### Solving systems of inequalities word problem

Fleur makes tables and chairs. She has **150 wooden boards** and **330 nails**. The board inequality is

17T + 6C ≤ 150,

so each table uses **17** boards and each chair uses **6** boards. The nail inequality is

34T + 27C ≤ 330,

so each table uses **34** nails and each chair uses **27** nails.

Does she have enough boards and nails for **3 tables** and **9 chairs**?

Boards:

17(3) + 6(9) = 51 + 54 = 105 ≤ 150.

She has enough boards.

Nails:

34(3) + 27(9) = 102 + 243 = 345.

345 ≤ 330 is false. She does **not** have enough nails. Unless she buys more nails, she cannot make 3 tables and 9 chairs.

### Graphs of systems of inequalities word problem

Ksenia chops broccoli and carrots. She wants to chop **at least 20 vegetables** in at most **540 seconds**.

- Inequality A, the blue region including the solid blue line, is the combinations with at least 20 vegetables.
- Inequality B, the green region including the solid green line, is the combinations she can finish within 540 seconds.

The combinations that meet both goals are the overlap.

What is the **least** number of carrots she can chop while achieving her goal? The point with 20 carrots and 0 broccoli is in the overlap, but fewer carrots are possible. The lines intersect at **10 carrots and 10 broccoli heads**. That point is included because both lines are solid. At 9 carrots there is no overlap. The least number of carrots is **10**.

### Graphs of two-variable inequalities word problem

Diana gets **5** dog biscuits for each frisbee and **3** dog biscuits for each ball. She wants at most D biscuits. The graph shows combinations of F frisbees and B balls that stay within that limit. The horizontal axis is F and the vertical axis is B.

Total biscuits:

5F + 3B.

The shaded region is below a solid line, so the maximum happens on the line.

- Intercept (0, 10): 0 frisbees and 10 balls give 3(10) = 30 biscuits.
- Intercept (6, 0): 6 frisbees and 0 balls give 5(6) = 30 biscuits.

Every point on the line corresponds to 30 biscuits, so D = 30. The inequality is

5F + 3B ≤ 30.

Can Diana fulfill her plan by fetching **4 frisbees** and **2 balls**? That point lies in the shaded region. Check:

5(4) + 3(2) = 20 + 6 = 26 ≤ 30.

**Yes.** She does not have to reach 30 biscuits; she only has to stay at or below 30.

### Inequalities (systems & graphs): FAQ

- Checking solutions of two-variable inequalities verifies whether a coordinate satisfies an inequality. That skill is needed for graphing and for modeling real situations.
- Linear inequalities model constraints such as manufacturing limits, personal budgets, optimization problems, and data analysis.
- To graph a two-variable inequality: graph the related equation, use a test point to decide which side to shade, and draw a solid or dashed line according to whether the boundary is included.
- To graph a system of linear inequalities: graph each inequality the same way, then take the region where all of the shaded regions overlap.
