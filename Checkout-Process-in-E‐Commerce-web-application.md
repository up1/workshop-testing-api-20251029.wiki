# Checkout Process in E-Commerce web application

## Checkout Process Overview
1. Add items to cart
2. Review cart
3. Enter shipping address
4. Choose delivery method
5. Choose payment method
6. Apply coupon or discount (optional)
7. Confirm order
8. View order confirmation or receipt

## Test Scenarios for Checkout Process

Scenario ID | Test Scenario | Objective
-- | -- | --
TS001 | Verify checkout flow with valid details | Ensure complete flow works from cart to confirmation
TS002 | Verify checkout with multiple items in cart | Ensure total, tax, and discount are correctly calculated
TS003 | Verify shipping address validation | Ensure mandatory fields and formats are validated
TS004 | Verify payment with valid credit/debit card | Ensure successful transaction and redirection
TS005 | Verify payment with invalid card details | Ensure system rejects invalid payment
TS006 | Verify coupon/discount application | Ensure valid coupons apply correctly and expired ones fail
TS007 | Verify shipping method selection | Ensure cost and delivery time update correctly
TS008 | Verify order summary before confirmation | Ensure details match cart contents
TS009 | Verify order confirmation and receipt generation | Ensure confirmation page and email are sent
TS010 | Verify checkout without login (guest checkout) | Ensure guest checkout works properly
TS011 | Verify checkout with saved address and payment | Ensure saved user data pre-fills correctly
TS012 | Verify stock availability before checkout | Ensure out-of-stock items are handled gracefully
TS013 | Verify error handling for payment gateway failure | Ensure proper error messages on failure
TS014 | Verify cart price updates during checkout (if price changes) | Ensure correct final total
TS015 | Verify security: sensitive data (card info) not stored in logs | Ensure compliance with data protection (PCI DSS)

## Test Cases

Test Scenario ID | Test Case ID | Test Case Description | Test Steps | Test Data | Expected Result
-- | -- | -- | -- | -- | --
TS001 | TC001 | Successful checkout with valid details | 1. Add items to cart <br/> 2. Click “Checkout”  <br/>3. Enter valid shipping info <br/> 4. Select payment method<br/>  5. Confirm order | Product: “Shoes”, Qty: 2  Card: 4111111111111111 | Order confirmed; confirmation page + email sent
TS002 | TC002 | Checkout with multiple items | Add 3 items of different prices to cart | Products: A, B, C | Total = Sum(price × qty) + tax – discount
TS002 | TC003 | Empty cart checkout attempt | Click “Checkout” without items | — | Message: “Your cart is empty”
TS003 | TC004 | Missing mandatory shipping field | Leave “City” blank | Address missing field | Error: “City is required”
TS003 | TC005 | Invalid postal code format | Enter postal code “ABC” | — | Error: “Invalid postal code”
TS004 | TC006 | Valid payment with credit card | Enter valid card info | Card: Visa 4111 1111 1111 1111 | Payment processed successfully
TS005 | TC007 | Invalid card number | Enter “1234567890123456” | — | Error: “Invalid card number”
TS005 | TC008 | Expired card | Enter expired date | Expiry: 01/23 | Error: “Card expired”
TS005 | TC009 | Invalid CVV | Enter CVV = “12” | — | Error: “Invalid CVV”
TS006 | TC010 | Apply valid coupon | Apply coupon “SAVE10” | — | Discount 10% applied to total
TS006 | TC011 | Apply expired coupon | Apply coupon “OLD20” | — | Error: “Coupon expired”
TS007 | TC012 | Choose express delivery | Select “Express (1–2 days)” | — | Delivery fee + ETA displayed correctly
TS008 | TC013 | Review order summary before confirming | View final summary | — | Prices, shipping, taxes, and discounts correct
TS010 | TC014 | Guest checkout | Proceed without login | Guest email + address | Guest checkout successful; order created
TS011 | TC015 | Checkout with saved address | Use saved user info | — | Address auto-filled
TS012 | TC016 | Out-of-stock item during checkout | One item goes out of stock before payment | Product: “Shoes” (out of stock) | Error: “Item out of stock, please update your cart”
TS013 | TC017 | Payment gateway timeout | Simulate gateway failure | — | Error: “Payment failed, please try again”
TS014 | TC018 | Price change during checkout | Product price increases before order confirmation | Old price vs new price | Updated price reflected in total
TS015 | TC019 | Security: ensure no sensitive info stored | Review network logs | Card info | No full card number or CVV stored/logged
TS009 | TC020 | Order confirmation email validation | Complete checkout | — | Email confirmation sent to registered email


## Summary function areas

Functional Area | Test Scenarios | Example Test Cases
-- | -- | --
Cart & item validation | TS001–TS002, TS012, TS014 | TC001–TC003, TC016, TC018
Shipping details | TS003, TS007 | TC004–TC005, TC012
Payment | TS004–TS005, TS013 | TC006–TC009, TC017
Discounts & coupons | TS006 | TC010–TC011
Order confirmation | TS008–TS009 | TC013, TC020
User flow | TS010–TS011 | TC014–TC015
Security & error handling | TS015 | TC019

## Example in BDD (Gherkin) Format
```
Feature: E-commerce Checkout

Scenario: Successful checkout with valid details
  Given the user has added items to the cart
  And is on the checkout page
  When the user enters valid shipping information
  And selects "Credit Card" as payment method
  And enters valid card details
  And clicks "Place Order"
  Then the system should display "Order Confirmed"
  And send a confirmation email to the user

```

## More ...
* Non-functional test scenarios
  * performance
  * load
  * security
  * usability
  * accessibility


