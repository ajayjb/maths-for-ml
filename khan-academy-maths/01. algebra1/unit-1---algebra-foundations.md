
# Unit 1: Algebra Foundations

## 1. Overview & History of Algebra

* **Where the word "Algebra" comes from:** The word comes from the Arabic *al-jabr* (meaning "reunion of broken parts" or "balancing"), from the title of a 9th-century book by the Persian mathematician **Muhammad ibn Musa al-Khwarizmi**.
* **Why Algebra exists:** Arithmetic deals with specific, fixed numbers (e.g., $2 + 3 = 5$). Algebra lets us describe **general relationships** and **patterns** that hold true for *any* number, and it gives us a systematic way to solve for unknown values.

---

## 2. Introduction to Variables

* **What is a variable?** A symbol (usually a letter like $x, y, a, t$) that represents a quantity that can **vary** (change) or is currently unknown.
* **Why we stop using $\times$ for multiplication:**
  * Once $x$ is used as a variable, writing $2 \times x$ is confusing and error-prone.
  * Instead, algebra uses three cleaner notations for multiplication:
    1. **Juxtaposition (side-by-side):** $2x$ means $2$ times $x$.
    2. **Centered dot:** $2 \cdot x$ or $2 \cdot 3$.
    3. **Parentheses:** $2(x)$ or $(2)(3)$.
* **Expressions vs. Equations:**
  * An **expression** is a mathematical phrase (e.g., $3x + 5$). It has **no** equals sign. You *evaluate* or *simplify* expressions.
  * An **equation** states that two expressions are equal (e.g., $3x + 5 = 14$). You *solve* equations.

---

## 3. Substitution & Evaluating Expressions

Evaluating an expression means replacing each variable with a specific number (substitution) and simplifying using the **Order of Operations (PEMDAS)**:

1. **P**arentheses / Grouping symbols
2. **E**xponents
3. **M**ultiplication & **D**ivision (strictly left to right)
4. **A**ddition & **S**ubtraction (strictly left to right)

### Crucial Habit: Always Substitute with Parentheses

When substituting negative numbers, parentheses prevent sign errors.

**Example 1 (Single Variable):** Evaluate $5x^2 - 3x + 2$ when $x = -2$.

1. Substitute with parentheses: $5(-2)^2 - 3(-2) + 2$
2. Exponents first: $(-2)^2 = (-2)(-2) = 4 \implies 5(4) - 3(-2) + 2$
3. Multiplication: $20 - (-6) + 2 = 20 + 6 + 2$
4. Addition: $28$

**Example 2 (Multiple Variables & Fractions):** Evaluate $\frac{2a + b}{c}$ when $a = \frac{1}{2}$, $b = 4$, and $c = -5$.

1. Substitute: $\frac{2(\frac{1}{2}) + 4}{-5}$
2. Simplify numerator: $\frac{1 + 4}{-5} = \frac{5}{-5}$
3. Divide: $-1$

### Evaluating Expressions in Word Problems

* Identify what each variable represents (including units!).
* Plug the given real-world values into the formula.
* **Example:** The volume of a cylinder is $V = \pi r^2 h$. If $r = 3\text{ cm}$ and $h = 10\text{ cm}$:

  $$
  V = \pi (3)^2 (10) = 90\pi\text{ cm}^3
  $$

---

## 4. Writing Algebraic Expressions

Translating English phrases into math:

| English Phrase | Operation | Algebraic Example |
| :--- | :--- | :--- |
| "sum of", "more than", "increased by" | $+$ | $5$ more than $x \implies x + 5$ |
| "difference", "less than", "decreased by" | $-$ | $7$ less than $x \implies x - 7$ *(order flips!)* |
| "product of", "times", "twice" | $\cdot$ | twice $n \implies 2n$ |
| "quotient of", "divided by", "ratio of" | $\div$ | quotient of $y$ and $4 \implies \frac{y}{4}$ |

* **Watch out for "less than":** "5 less than $x$" means you start with $x$ and take away $5$: $x - 5$ (NOT $5 - x$).
* **Using Parentheses:** "Three times the sum of $x$ and $4$" $\implies 3(x + 4)$. Without parentheses, $3x + 4$ means "four more than three times $x$".

---

## 5. Combining Like Terms & Equivalent Expressions

* **Terms:** Parts of an expression separated by $+$ or $-$ signs.
  * In $4x^2 - 7x + 9$, the terms are $4x^2$, $-7x$, and $9$.
* **Coefficient:** The numerical factor multiplying a variable (e.g., in $-7x$, the coefficient is $-7$; in $x$, the invisible coefficient is $1$; in $-x$, it is $-1$).
* **Like Terms:** Terms with the **exact same variables raised to the exact same powers**.
  * $3x$ and $-8x$ are like terms.
  * $3x^2$ and $3x$ are **NOT** like terms ($x^2$ is area, $x$ is length).
  * $2xy$ and $5yx$ **ARE** like terms (multiplication is commutative: $xy = yx$).

### The Distributive Property

$$
a(b + c) = ab + ac
$$

* **Visualizing it:** $3(x + 2)$ means $(x + 2) + (x + 2) + (x + 2) = 3x + 6$.
* **Distributing a Negative:** Treat a minus sign in front of parentheses as $-1$.

  $$
  -(4x - 5) = -1(4x - 5) = -4x + 5
  $$

**Worked Example:** Simplify $2(3x - 4) - 5(x - 2)$.

1. Distribute $2$ and $-5$: $6x - 8 - 5x + 10$
2. Group like terms: $(6x - 5x) + (-8 + 10)$
3. Combine: $x + 2$

* **Equivalent Expressions:** Two expressions are equivalent if they produce the exact same value for *every* possible value of the variable (e.g., $2(3x - 4) - 5(x - 2)$ and $x + 2$ are equivalent).

---

## 6. Division by Zero

Why can't we divide by $0$?

1. **Non-zero divided by zero ($\frac{a}{0}$ where $a \ne 0$):**
   * Division is the inverse of multiplication: $\frac{8}{2} = 4$ because $2 \cdot 4 = 8$.
   * If $\frac{8}{0} = k$, then $0 \cdot k = 8$.
   * Since $0$ times *any* number is $0$, no such $k$ exists. Thus $\frac{8}{0}$ is **undefined**.
2. **Zero divided by zero ($\frac{0}{0}$):**
   * If $\frac{0}{0} = k$, then $0 \cdot k = 0$.
   * *Every* number $k$ makes this true ($k = 1, 5, -99, \dots$). Since there is no single unique answer, $\frac{0}{0}$ is **indeterminate**.
