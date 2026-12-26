# Unit 3: Working with units

These notes follow the Khan Academy Algebra 1 unit [Working with units](https://www.khanacademy.org/math/algebra/x2f8bb11595b61c86:working-units). Each section matches a lesson video or article, and the worked examples are the ones used in those lessons.

---

## 1. Rate conversion

### Intro to dimensional analysis

Units can be treated like algebraic objects. They cancel the same way variables do. This process is called **dimensional analysis**.

Distance equals rate times time:

d = rt.

**Example.** A rate of 5 meters per second for 10 seconds:

5 m/s × 10 s = 50 m.

The seconds cancel, and the result is in meters, a unit of distance.

**Example with mismatched time units.** The same rate for 1 hour:

5 m/s × 1 h

gives meter-hours per second, which is not a familiar distance unit. Convert the hour to seconds. There are 3,600 seconds in an hour:

5 m/s × 1 h × (3600 s)/(1 h) = 18,000 m.

Hours cancel, then seconds cancel, and the distance is 18,000 meters.

To express that distance in kilometers, multiply by a conversion factor equal to 1:

18,000 m × (1 km)/(1000 m) = 18 km.

A conversion factor such as 1 km/1000 m equals 1, because 1 kilometer is 1,000 meters. Multiplying by it changes the units without changing the quantity.

### Same rate with different units

A car travels 150 kilometers in 3 hours. Rate is distance divided by time:

(150 km)/(3 h) = 50 (km)/h.

50 kilometers per hour is a reasonable description: in one hour the car goes 50 kilometers.

**Convert to kilometers per second.** There are 3,600 seconds in an hour:

50 (km)/h × (1 h)/(3600 s) = 50/3600 (km)/s = 1/72 (km)/s.

The video simplifies 50/3600 as 5/360 = 10/720 = 1/72. One seventy-second of a kilometer per second is hard to picture, so this unit choice is not very useful for this car.

**Convert that result to meters per second:**

1/72 (km)/s × (1000 m)/(1 km) = 1000/72 m/s ≈ 13.9 m/s.

About 13.9 meters per second is easy to picture, so this is a reasonable way to describe the same rate.

**Convert 50 km/h to meters per hour:**

50 (km)/h × (1000 m)/(1 km) = 50,000 m/h.

50,000 meters per hour is a large, awkward number. For this car, kilometers per hour and meters per second are the useful descriptions. Kilometers per second and meters per hour are less useful.

The practice exercise also asks you to convert rates such as 10 km/h. Using the same method:

10 (km)/h × (1000 m)/(1 km) × (1 h)/(3600 s) = (10,000)/3600 m/s ≈ 2.78 m/s.

---

## 2. Appropriate units

### Defining appropriate quantities for modeling

**Productivity** means how much output you get for a given input. There is more than one reasonable way to define it, and different definitions can rank the same two cases differently.

**Video data.** Two websites, A and B.

| Quantity | Website A | Website B | Input or output? |
| :--- | ---: | ---: | :--- |
| Writers | 5 | 11 | Input for making the site |
| Posts | 110 | 200 | Output |
| Profit | \$10,000 | \$28,000 | Output |

Writers are an input if the question is about producing the website. For a hiring manager, the number of writers hired could instead be an output. Posts, likes, comments, subscribers, revenue, and profit are outputs of a well-run site. Expenses are an input because money is spent to produce the site. The video also lists expenses and revenue, but the productivity calculations use the writers, posts, and profit shown above.

**Profit per writer**

- Website A: 10,000 / 5 = 2,000 dollars of profit per writer
- Website B: 28,000 / 11 ≈ 2,545 dollars of profit per writer

By this definition, website B is more productive.

**Posts per writer**

- Website A: 110 / 5 = 22 posts per writer
- Website B: 200 / 11 ≈ 18 posts per writer

By this definition, website A is more productive.

You can also combine several outputs and divide by one or more inputs. The important step is to decide which quantities are inputs, which are outputs, and which rate answers the question being asked.

### Formulas and units: volume of a pool

Marvin’s cylindrical wading pool has a base area of 4 square meters and a height of 60 centimeters. Find the volume in cubic meters.

The volume of a cylinder is base area times height:

V = Bh.

Do **not** multiply 4 × 60 and call the result 240 cubic meters. The 4 is in square meters and the 60 is in centimeters, so the product would have units of square-meter-centimeters.

Convert the height:

60 cm = 60/100 m = 0.6 m.

Then

V = 4 m² × 0.6 m = 2.4 m³.

Square meters times meters gives cubic meters. The base area was already given, so the formula does not need π r².

### Formulas and units: comparing rates

Hannah’s plant grows 2 centimeters per week. Martine’s plant grows 3 millimeters per day. Which plant grows faster?

Comparing 3 with 2 is not valid, because the units are different. Convert both rates to the same units. The video converts Martine’s rate to centimeters per week.

First convert days to weeks:

3 (mm)/(day) × (7 days)/(1 week) = 21 (mm)/(week).

Then convert millimeters to centimeters. One centimeter is 10 millimeters:

21 (mm)/(week) × (1 cm)/(10 mm) = 2.1 (cm)/(week).

Martine’s plant grows 2.1 cm per week, and Hannah’s grows 2 cm per week, so Martine’s plant grows a little faster.

### Reporting measurements

No everyday measurement is perfectly exact. The inner diameter of a gear might read as 1 cm on a ruler, 1.1 cm with a better ruler, and 1.089 cm under a microscope. You can keep asking for more precision.

How much precision you need depends on the use:

- If a chain only needs a hole of at least three quarters of a centimeter, the first measurement may be enough.
- If the gear is part of finely engineered machinery, even 1.089 cm may not be enough.

Mount Everest is often reported as 8,848 meters, rounded to the nearest meter. For many purposes, “about 9,000 meters” is enough. It is not enough to compare Everest with K2, reported as 8,611 meters, because both round to about 9 kilometers. A slide from the top of K2 that is off by a few meters would be too long or too short in a dangerous way.

The takeaway: choose a precision that matches the question you are trying to answer.

---

## 3. Word problems with multiple units

Use the units to decide which quantities to multiply or divide. Cancel units until the remaining unit is the one the question asks for. Extra information that does not help produce that unit can be ignored.

### Using units to solve problems: toy factory

A factory sells toys for \$10 each. It has 40 workers, and each worker produces 25 toys a day. The factory is open 5 days a week. What is the total value of toys produced in a day?

($10)/(toy) × 40 workers × (25 toys)/(worker) = $10,000.

Toys cancel and workers cancel, leaving dollars. The “5 days a week” fact is not needed for a one-day value. It would be needed for a weekly value:

\$10,000/day × 5 days/week = \$50,000/week.

### Using units to solve problems: road trip

Ricky’s trip is 100 kilometers. His average speed is 70 km/h. At that speed he drives 5 kilometers per liter. Fuel costs \$0.60 per liter. What is the fuel cost of the trip?

The speed is context for the given fuel efficiency. The cost calculation uses distance, fuel efficiency, and price.

Five kilometers per liter means 1/5 liter per kilometer:

100 km × 1/5 L/(km) = 20 L.

20 L × ($0.60)/L = $12.

### Using units to solve problems: drug dosage

A doctor orders 5 milligrams of drug X per pound of patient weight, every 12 hours. The supply is a solution of 0.9 grams per milliliter. The patient weighs 72.7 kilograms. How many milliliters of solution are needed per dose?

The “every 12 hours” fact identifies one dose. It is not needed to compute milliliters per dose.

Use 1 kg ≈ 2.2 lb.

Convert the ordered dose from milligrams per pound to milligrams per kilogram:

5 (mg)/(lb) × 2.2 (lb)/(kg) = 11 (mg)/(kg).

Convert milligrams to grams:

11 (mg)/(kg) × (1 g)/(1000 mg) = 11/1000 g/(kg).

Convert grams of drug to milliliters of solution. The solution has 0.9 g per mL, so 1 mL per 0.9 g:

11/1000 g/(kg) × (1 mL)/(0.9 g) = 11/900 (mL)/(kg).

Multiply by the patient’s mass:

11/900 (mL)/(kg) × 72.7 kg = (11 × 72.7)/900 mL ≈ 0.889 mL.

The dose is about 0.889 milliliters of solution. A 2-day total would use the 12-hour schedule: 4 doses in 48 hours.

### Working with units: FAQ

- Convert rates when you need to compare two rates written in different units.
- Choose modeling quantities that are relevant and that you can measure directly or indirectly. Speed, for example, can be modeled from distance and time.
- Formulas relate quantities. Units show what each quantity represents and help check the work.
- These skills appear in engineering, science, cooking, travel, medicine, and currency conversion.

---

## 4. What to practice after this unit

- Convert a rate by multiplying by conversion factors equal to 1, and cancel units.
- Decide whether a converted rate is expressed in useful units.
- Define productivity as an output rate per input, and notice that different definitions can change which case looks more productive.
- Make units consistent before using a formula, including square and cubic units.
- Compare growth rates only after converting them to the same length unit and the same time unit.
- In a multi-step word problem, keep the units visible, cancel them, and ignore information that does not affect the requested quantity.
