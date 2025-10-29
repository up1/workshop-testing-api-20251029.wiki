# Workshop with Test techniques
* Equivalence Partitioning (EP)
  * Divides input data into partitions and selects one value from each partition
* Boundary Value Analysis (BVA)
  * Tests the edges of input ranges, as errors often occur here
* Decision Table Testing
  * Used for complex business rules, testing all combinations of input conditions
* State Transition Testing
  * Tests how the software moves between different states
* Use Case Testing
  * Designs tests based on how users will interact with the system

## Scenario: Shopping Cart Checkout Flow
1. User adds products to cart
2. User reviews cart
3. User enters shipping and payment information
4. System validates input and calculates total price (including discounts and taxes)
5. User confirms the order
6. System creates an order and sends confirmation

## Technique 1: Equivalence Partitioning (EP)
### Concept:
* Divide input into valid/invalid partitions — pick one representative from each.

### Example (Checkout Flow):
```
Field: Quantity of product

Partition 1: Quantity < 1 → Invalid

Partition 2: Quantity = 1 to 100 → Valid

Partition 3: Quantity > 100 → Invalid
```

### Test cases
Test ID | Quantity | Expected Result
-- | -- | --
TC01 | 0 | Error: “Quantity must be at least 1”
TC02 | 5 | Product added successfully
TC03 | 150 | Error: “Quantity exceeds stock limit”

### More
* Discount code field (valid, invalid, expired)
* Payment type (credit card, PayPal, COD)

## Technique 2: Boundary Value Analysis (BVA)
### Concept:
* Test the edges of valid and invalid input ranges.

### Example (Checkout Flow):
```
Field: Total cart value eligible for free shipping = $50

Boundaries:

Just below: $49.99

Exact: $50.00

Just above: $50.01
```

### Test cases
Test ID | Cart Value | Expected Result
-- | -- | --
TC04 | 49.99 | Shipping fee applied
TC05 | 50.00 | Free shipping applied
TC06 | 50.01 | Free shipping applied

### More
* Design BVA tests for coupon discount thresholds, e.g., “10% off for orders above $100”.

