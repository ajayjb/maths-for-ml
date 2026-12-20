# Unit 9: Sequences

## 1. Introduction to Sequences

A **sequence** is an ordered list of numbers, such as $4, 7, 10, 13, \dots$

* You can think of a sequence as a **function** whose domain is the positive integers ($n = 1, 2, 3, \dots$), where $n$ is the **term number** and $a(n)$ (or $a_n$) is the **term value**.

---

## 2. Arithmetic Sequences

An **arithmetic sequence** increases or decreases by **adding** a constant **common difference ($d$)** to each term.

* Example: $10, 7, 4, 1, -2, \dots$ has first term $a_1 = 10$ and common difference $d = -3$.

### Two Ways to Write an Arithmetic Sequence

1. **Recursive Formula:** Defines the first term and tells you how to get from one term to the next.

   $$
   \begin{cases} a(1) = a_1 \\ a(n) = a(n-1) + d \end{cases}
   $$

   * *Example:* $a(1) = 10, \quad a(n) = a(n-1) - 3$.
   * *Limitation:* To find the $100\text{th}$ term, you'd have to find the first $99$ terms first!

2. **Explicit Formula:** Lets you jump directly to *any* term $n$.

   $$
   a(n) = a_1 + d(n - 1)
   $$

   * **Why $(n - 1)$?** To reach the $1\text{st}$ term, you add $d$ zero times. To reach the $2\text{nd}$ term, you add $d$ once. To reach the $n\text{th}$ term, you add $d$ exactly $(n - 1)$ times.
   * *Example:* $a(n) = 10 - 3(n - 1) = 13 - 3n$.
   * Notice that an arithmetic sequence is just a **linear function** restricted to integer inputs!

---

## 3. Geometric Sequences

A **geometric sequence** grows or shrinks by **multiplying** each term by a constant **common ratio ($r$)**.

* Example: $3, 6, 12, 24, \dots$ has first term $g_1 = 3$ and common ratio $r = 2$.
* Example: $80, 40, 20, 10, \dots$ has first term $g_1 = 80$ and common ratio $r = \frac{1}{2}$.

### Two Ways to Write a Geometric Sequence

1. **Recursive Formula:**

   $$
   \begin{cases} g(1) = g_1 \\ g(n) = g(n-1) \cdot r \end{cases}
   $$
2. **Explicit Formula:**

   $$
   g(n) = g_1 \cdot r^{n - 1}
   $$
   * **Why $r^{n - 1}$?** You multiply by $r$ exactly $(n - 1)$ times to get from the $1\text{st}$ term to the $n\text{th}$ term.
   * Notice that a geometric sequence is just an **exponential function** restricted to integer inputs!

---

## 4. Converting Between Recursive and Explicit Forms

**Worked Example:** Convert $a(1) = 5, \quad a(n) = a(n-1) + 4$ to explicit form.

* Identify $a_1 = 5$ and $d = 4$.
* Plug into $a(n) = a_1 + d(n - 1)$:

  $$
  a(n) = 5 + 4(n - 1) = 4n + 1
  $$