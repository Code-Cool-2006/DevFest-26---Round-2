# Problem 1: SplitFast

## What It Is About
Bill splitting for groups from pasted receipt text. Run as a standard console program: read from `stdin` and write to `stdout`. You may use any programming language.

---

## Input Format
* **Line 1:** Three space-separated numbers: `N tax tip`
  * `N`: The number of items on the receipt.
  * `tax`: Tax percentage (e.g., `10` means $10\%$).
  * `tip`: Tip percentage (e.g., `5` means $5\%$).
* **Next `N` lines:** `item price person1,person2,...`
  * `item`: Name of the item (single word/no spaces).
  * `price`: Numeric cost of the item.
  * `person1,person2,...`: Comma-separated list of people sharing that item (no spaces around commas).

---

## Rules

### Core Rule
Each item's price is split equally among the people listed on that item. Calculate every person's total, sort the output alphabetically by person's name, and round **half-up** to 2 decimal places. 
*(Note: In Core test cases, `tax = 0` and `tip = 0`.)*

### Twist Rule
When `tax` or `tip` is non-zero, tax and tip are added in proportion to what each person ordered. Specifically, each person's subtotal is multiplied by:

$$\text{Total} = \text{Subtotal} \times \left(1 + \frac{\text{tax} + \text{tip}}{100}\right)$$

Round the final amount **half-up** to 2 decimal places.

---

## Output Format
Print one line per person, sorted alphabetically by name, in the format:
```text
Name Amount
```
*(Ensure `Amount` is always formatted to 2 decimal places, e.g., `287.50`.)*

---

## Sample Case

### Sample Input
```text
3 10 5
Pizza 300 A,B
Pasta 200 B
Salad 100 A
```

### Sample Output
```text
A 287.50
B 402.50
```

### Explanation
* **A's Subtotal:** $\frac{300}{2} \text{ (Pizza)} + 100 \text{ (Salad)} = 250.00$
* **B's Subtotal:** $\frac{300}{2} \text{ (Pizza)} + 200 \text{ (Pasta)} = 350.00$
* **Multiplier:** $1 + \frac{10 + 5}{100} = 1.15$
* **A's Final Total:** $250.00 \times 1.15 = 287.50$
* **B's Final Total:** $350.00 \times 1.15 = 402.50$