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

## Technique 3: Decision Table Testing

### Concept:
* Use a table to handle complex business rules — combine conditions and results.

### Example (Checkout Flow):

Condition | Payment Method | Coupon Applied | Expected Discount
-- | -- | -- | --
1 | Credit Card | Yes | 10%
2 | Credit Card | No | 0%
3 | PayPal | Yes | 5%
4 | PayPal | No | 0%

### More
* Shipping method (Standard, Express)
* Order value (below or above $100)
* Membership level (Normal, VIP)

## Technique 4: State Transition Testing

### Concept:
* Test how the system changes state after user actions.

### Example States:
1. Cart Empty
2. Cart Not Empty
3. Checkout Started
4. Order Placed

From State | Event | To State | Expected Behavior
-- | -- | -- | --
Cart Empty | Add product | Cart Not Empty | Product added
Cart Not Empty | Click “Checkout” | Checkout Started | Display payment form
Checkout Started | Confirm order | Order Placed | Show confirmation screen
Checkout Started | Cancel | Cart Not Empty | Back to cart view

### More
* Draw a state diagram and write tests for transitions like “Order Cancelled” → “Cart Restored”

## Technique 5: Use Case Testing

### Concept:
* Create tests based on real user flow

### Example Use Case: “Successful Checkout”

Steps:
* User logs in
* Adds product to cart
* Applies valid coupon
* Proceeds to checkout
* Enters valid payment info
* Confirms order

### Expected Result:
* Order confirmation displayed, email sent, order recorded in DB

### Workshop Task:
* Design one alternate flow test case (e.g., payment failed, coupon invalid, address missing)
