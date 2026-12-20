# Unit 3: Working with Units

## 1. Rate Conversion & Dimensional Analysis

**Dimensional analysis** is the technique of treating units (feet, seconds, dollars, grams) like algebraic variables that can multiply and cancel out.

### How Conversion Factors Work

Every conversion factor is a fraction equal to $1$ because the numerator and denominator represent the exact same physical quantity:

$$
\frac{12\text{ inches}}{1\text{ foot}} = 1 \quad \text{and} \quad \frac{1\text{ foot}}{12\text{ inches}} = 1
$$

* To cancel a unit in the **numerator**, put that same unit in the **denominator** of your conversion factor.
* To cancel a unit in the **denominator**, put that same unit in the **numerator** of your conversion factor.

**Worked Example (Multi-Step Rate Conversion):** A car travels at $45\text{ miles per hour}$. What is its speed in $\text{feet per second}$?

$$
\frac{45\text{ miles}}{1\text{ hour}} \cdot \frac{5280\text{ feet}}{1\text{ mile}} \cdot \frac{1\text{ hour}}{60\text{ minutes}} \cdot \frac{1\text{ minute}}{60\text{ seconds}}
$$

* Cancel `miles`, `hours`, and `minutes`:

$$
\frac{45 \cdot 5280\text{ feet}}{60 \cdot 60\text{ seconds}} = \frac{237600}{3600}\text{ ft/s} = 66\text{ ft/s}
$$

---

## 2. Appropriate Units & Formula Consistency

In real-world modeling, tracking units catches algebra mistakes immediately.

* **Checking Formulas:** Suppose you want to find distance using $d = r \cdot t$.
  * If $r$ is in $\frac{\text{km}}{\text{hr}}$ and $t$ is in $\text{hr}$, then:

    $$
    \frac{\text{km}}{\cancel{\text{hr}}} \cdot \cancel{\text{hr}} = \text{km}
    $$
  * If you accidentally divided $r$ by $t$, you'd get $\frac{\text{km}}{\text{hr}^2}$ (acceleration, not distance!), immediately alerting you to the error.
* **Choosing Appropriate Scale:**
  * Measuring a fingernail's growth: $\text{mm/month}$ (not $\text{km/sec}$).
  * Measuring a plane's speed: $\text{km/hr}$ or $\text{mph}$ (not $\text{inches/year}$).

---

## 3. Word Problems with Multiple Units

When a word problem mixes units (e.g., cost per pound, weight in ounces, and time in days), write out every given rate as a fraction with explicit units and chain them together.

**Worked Example:** A printer prints $30\text{ pages per minute}$. Ink costs $\$0.05\text{ per page}$. How much does it cost to run the printer continuously for $2\text{ hours}$?

$$
\frac{30\text{ pages}}{1\text{ min}} \cdot \frac{\$0.05}{1\text{ page}} \cdot \frac{60\text{ min}}{1\text{ hr}} \cdot 2\text{ hr}
$$

* Cancel `pages`, `min`, and `hr`:

$$
30 \cdot 0.05 \cdot 60 \cdot 2 = \$180
$$