# Day 27: Business Logic Vulnerabilities & Workflow Abuse

## 1. Introduction

Have you ever used an e-commerce application where you can:

- Add products to your shopping cart.
- Apply discount coupons.
- Make payments.
- Cancel orders.
- Request refunds.

Now imagine that a user finds a way to apply the same discount multiple times, purchase an item without completing payment, or request a refund for an order that was never paid for.

These issues may not involve SQL Injection, XSS, or other traditional vulnerabilities.

They are examples of **Business Logic Vulnerabilities**.

In this lesson, we will understand how business logic works, how attackers abuse application workflows, and how security testers identify these weaknesses.

## 2. What Is Business Logic?

Business logic refers to the rules and processes that control how an application operates.

It defines what users can do and under which conditions.

**Example: E-commerce application**

A typical shopping process may follow these rules:

1. User selects a product.
2. User adds the product to the cart.
3. User applies a valid discount coupon.
4. User completes payment.
5. Application confirms the order.
6. User receives an order confirmation.

These steps represent the application's business workflow.

The application should ensure that every step follows the defined business rules.

## 3. What Is a Business Logic Vulnerability?

A Business Logic Vulnerability occurs when an application allows users to misuse or bypass its intended business rules.

The application may function correctly from a technical perspective, but its workflow does not enforce the expected restrictions.

**Example:**

Suppose an application allows a customer to purchase a product only after successful payment.

However, due to improper validation, the application accepts an order even when payment has not been completed.

This is a business logic weakness.

**Remember:** A feature behaving unexpectedly is not automatically a vulnerability. You must demonstrate that the behavior violates a security or business requirement and creates a meaningful impact.

## 4. Understanding Application Workflows

Before testing business logic, understand how the application is supposed to work.

Let's take an online shopping application as an example.

```text
User Login
    |
    v
Select Product
    |
    v
Add to Cart
    |
    v
Apply Discount
    |
    v
Checkout
    |
    v
Payment
    |
    v
Payment Verification
    |
    v
Order Confirmation
    |
    v
Order Completed
```

A security tester should examine whether the application correctly enforces every transition.

For example:

- Can checkout happen without a valid cart?
- Can an order be confirmed without successful payment?
- Can a completed order be cancelled improperly?
- Can a discount be applied beyond its allowed conditions?

Understanding the intended workflow is the first step in identifying business logic weaknesses.

## 5. Common Types of Business Logic Vulnerabilities

Some common categories include:

1. Workflow bypass.
2. Price manipulation.
3. Discount and coupon abuse.
4. Quantity manipulation.
5. Payment verification weaknesses.
6. Refund abuse.
7. Race conditions.
8. Account and subscription abuse.
9. Improper limit enforcement.
10. Unauthorized state changes.

These weaknesses depend heavily on the application's functionality and business requirements.

## 6. Workflow Bypass

Workflow bypass occurs when an application allows a user to skip a required step in a business process.

**Example:**

Suppose an application follows this process:

```text
Registration
    |
    v
Email Verification
    |
    v
Account Activation
    |
    v
Application Access
```

The intended rule is that users must verify their email before accessing certain features.

If an unverified account can access those features by directly requesting the relevant application endpoint, the application may have a workflow enforcement weakness.

**Security testing perspective:**

Verify whether the server checks the required account state at every relevant endpoint instead of relying only on the frontend.

## 7. Price Manipulation

Price manipulation occurs when an application trusts price-related information supplied by the client.

**Example:**

An application displays a product price of ₹5,000.

The browser sends a checkout request containing product and price information.

If the server accepts a client-supplied price without independently verifying the actual product price, a user may be able to manipulate the transaction.

**Security testing perspective:**

Check whether:

- Product prices are calculated on the server.
- The server validates the product identifier.
- Discounts are calculated using trusted business rules.
- The final payable amount is independently verified.

The server should determine the actual payable amount rather than trusting the browser.

## 8. Discount and Coupon Abuse

Applications often provide promotional offers to attract customers.

However, improper coupon validation can create business logic weaknesses.

**Example:**

A shopping application provides a coupon with the following rules:

- Coupon discount: 20%.
- Maximum discount: ₹500.
- One-time use per eligible customer.

Possible testing scenarios:

1. Apply the same coupon multiple times.
2. Check whether an expired coupon is accepted.
3. Verify whether the maximum discount is enforced.
4. Check whether the coupon can be used on excluded products.
5. Verify whether the same coupon can be reused after successful redemption.

**Security testing perspective:**

Understand the coupon's intended conditions before testing.

A coupon working more than once is not automatically a vulnerability if its business rules allow repeated use.

## 9. Quantity and Limit Manipulation

Applications may restrict how many items a user can purchase.

**Example:**

An application allows a maximum of five units of a product per customer.

The frontend displays a quantity limit of five.

A security tester should verify whether the backend independently enforces this restriction.

Important checks:

- Does the server validate the requested quantity?
- Can the limit be bypassed through direct API requests?
- Is the restriction enforced across multiple carts or sessions?
- Does the application correctly handle inventory availability?

A restriction implemented only in the user interface is not sufficient.

## 10. Payment Verification Weaknesses

Payment processing is a sensitive part of e-commerce applications.

A payment workflow may look like this:

```text
Customer Checkout
       |
       v
Payment Gateway
       |
       v
Payment Processing
       |
       v
Payment Result
       |
       v
Server-Side Verification
       |
       v
Order Confirmation
```

A security weakness may occur when the application marks an order as paid based only on an untrusted browser response.

**Security testing perspective:**

Verify whether:

- Payment status is validated by the backend.
- The payment gateway response is authenticated.
- Transaction identifiers are validated.
- The amount and currency match the order.
- Duplicate payment notifications are handled safely.
- Failed or pending payments do not incorrectly complete orders.

The application should not trust a success message coming only from the browser.

## 11. Refund and Cancellation Abuse

Refund and cancellation processes also contain business rules.

**Example:**

An application allows a customer to request a refund only after a successful payment.

Possible testing scenarios:

- Request a refund for an unpaid order.
- Attempt to refund an already refunded order.
- Check whether a cancelled order can be refunded again.
- Verify whether refund amounts exceed the original payment.
- Check whether users can request refunds for orders belonging to other users.

The application should verify order ownership, payment status, refund eligibility, and previous refund transactions.

## 12. Race Conditions

A race condition occurs when multiple operations happen at nearly the same time and the application does not handle their execution safely.

**Example:**

Suppose an online store has only one unit of a product remaining.

Two users attempt to purchase it simultaneously.

If the application does not handle inventory updates atomically, both transactions may incorrectly succeed.

This may result in overselling.

Other possible examples:

- Duplicate coupon redemption.
- Multiple refund requests.
- Repeated reward claims.
- Duplicate order creation.

**Security testing perspective:**

Look for operations where simultaneous requests may bypass limits or cause inconsistent application states.

## 13. Account, Subscription and Reward Abuse

Business logic weaknesses are not limited to shopping applications.

They can also occur in subscription platforms, financial applications, loyalty programs, and account management systems.

**Examples:**

- Accessing paid features without an active subscription.
- Claiming a one-time reward repeatedly.
- Changing account details without proper verification.
- Reusing an expired promotional benefit.
- Receiving referral rewards for ineligible accounts.

A tester should understand the application's rules and verify whether the backend enforces them consistently.

## 14. Frontend Validation vs Backend Validation

One of the most important concepts in business logic testing is understanding the difference between frontend and backend validation.

### Frontend Validation

Frontend validation happens in the browser or client application.

Examples:

- Hiding a button.
- Disabling a field.
- Displaying a maximum quantity.
- Checking whether a required field is completed.

### Backend Validation

Backend validation happens on the server.

Examples:

- Verifying user permissions.
- Checking account status.
- Calculating product prices.
- Validating payment status.
- Enforcing transaction limits.

**Remember:** Frontend validation improves user experience, but security-critical business rules must be enforced by the backend.

## 15. How to Identify Business Logic Issues Using Burp Suite

Burp Suite helps security testers understand application workflows and inspect HTTP requests.

A basic approach:

1. Open an authorized test application.
2. Configure the browser through Burp Proxy.
3. Perform a normal business transaction.
4. Capture the requests in HTTP history.
5. Identify important parameters and endpoints.
6. Understand the expected workflow.
7. Review which values are supplied by the client.
8. Compare the application's behavior with its documented business rules.
9. Test permitted edge cases in the authorized environment.
10. Record the results.

Pay attention to parameters such as:

```text
user_id
product_id
quantity
price
discount
coupon_code
order_id
payment_status
subscription_id
refund_amount
```

These are examples of parameters that may be relevant depending on the application.

**Important:** A parameter being editable does not automatically make it vulnerable. The server's validation and the actual business impact determine whether a vulnerability exists.

## 16. Practical Lab: Testing a Shopping Workflow

**Objective:** Understand how business rules are enforced during an e-commerce transaction.

Use a dedicated training application such as OWASP Juice Shop or another application that you own or are explicitly authorized to test.

### Step 1: Open the Application

Start your authorized lab and open it in the browser.

### Step 2: Configure Burp Suite

- Start Burp Suite.
- Configure the browser proxy.
- Open Proxy HTTP history.
- Enable interception when required.

### Step 3: Perform a Normal Transaction

Complete a normal shopping workflow:

- Select a product.
- Add it to the cart.
- Review the quantity.
- Proceed to checkout.
- Observe the application requests.

Use the lab's supported payment simulation if available. Do not use real payment details.

### Step 4: Understand the Requests

Identify relevant information such as:

```text
Product ID
Quantity
Price
Discount
Cart ID
Order ID
Payment Status
```

### Step 5: Review Business Rules

Ask yourself:

- Is the price calculated by the server?
- Is quantity validated by the server?
- Is the order linked to the correct user?
- Is payment status independently verified?
- Are duplicate transactions handled correctly?

### Step 6: Document Your Findings

Record the expected behavior, actual behavior, supporting request and response, and business impact.

Do not manipulate real purchases, refunds, or other users' accounts.

## 17. Business Logic Testing Checklist

Use this checklist during an authorized assessment.

- [ ] Understand the application's business workflow.
- [ ] Identify important application endpoints.
- [ ] Review frontend and backend validation.
- [ ] Check whether required workflow steps can be skipped.
- [ ] Verify price calculation on the server.
- [ ] Review discount and coupon restrictions.
- [ ] Check quantity and transaction limits.
- [ ] Review payment verification.
- [ ] Check refund and cancellation rules.
- [ ] Review subscription and reward restrictions.
- [ ] Consider race conditions where relevant.
- [ ] Verify ownership and authorization.
- [ ] Document expected and actual behavior.
- [ ] Validate business impact before reporting.

## 18. How to Report Business Logic Vulnerabilities

Business logic findings should explain the intended rule, the observed behavior, and the resulting impact.

**Example Report:**

**Finding Title:** Improper Enforcement of Coupon Usage Limit

**Description:**

The application is designed to allow a promotional coupon to be redeemed only once per eligible customer. During authorized testing, the application allowed the same coupon to be redeemed multiple times.

**Impact:**

Repeated coupon redemption may result in unauthorized discounts and financial loss to the business.

**Evidence:**

- Document the coupon's intended usage restriction.
- Capture the relevant authorized test requests.
- Record the application responses.
- Demonstrate the repeated redemption in the test environment.

**Recommendation:**

- Enforce coupon eligibility on the server.
- Track coupon redemption against the customer and applicable campaign.
- Validate redemption limits during each transaction.
- Handle concurrent redemption requests safely.

**Severity:** Assess severity based on the financial impact, exploitability, affected users, and business requirements.

## 19. Assignment

Complete the following activities using an authorized training application.

1. Explain business logic in your own words.
2. Explain what a business logic vulnerability is.
3. Draw a typical e-commerce workflow.
4. Explain workflow bypass with an example.
5. Explain price manipulation.
6. Identify five possible coupon abuse scenarios.
7. Explain why frontend validation is insufficient.
8. Explain payment verification weaknesses.
9. Describe a race condition with an example.
10. Capture a normal shopping workflow using Burp Suite.
11. Prepare a basic business logic assessment checklist.
12. Write a sample finding report for one observed weakness.

## 20. Knowledge Check

**Q1. What is a business logic vulnerability?**

A. A weakness in application business rules  
B. A network connectivity issue  
C. A hardware failure  
D. A DNS configuration issue  

**Answer:** A. A weakness in application business rules

**Q2. Where should security-critical business rules be enforced?**

A. Only in HTML  
B. Only in JavaScript  
C. On the backend  
D. Only in the browser  

**Answer:** C. On the backend

**Q3. What is workflow bypass?**

A. Skipping or bypassing a required business process  
B. Encrypting application data  
C. Blocking network traffic  
D. Changing a DNS record  

**Answer:** A. Skipping or bypassing a required business process

**Q4. What can happen if an application trusts a price supplied by the client?**

A. Price manipulation  
B. DNS poisoning  
C. Port scanning  
D. Password hashing  

**Answer:** A. Price manipulation

**Q5. What is a race condition?**

A. A problem caused by concurrent operations  
B. A password complexity issue  
C. A file permission issue  
D. A browser compatibility issue  

**Answer:** A. A problem caused by concurrent operations

**Q6. What should an application verify before completing an order?**

A. Only the browser success message  
B. Server-side payment verification  
C. Only the product image  
D. Only the username  

**Answer:** B. Server-side payment verification

**Q7. Does changing a request parameter automatically prove a vulnerability?**

A. Yes  
B. No  

**Answer:** B. No

**Q8. What should a tester establish before reporting a business logic issue?**

A. Only the HTTP status code  
B. The expected business rule, actual behavior, and impact  
C. Only the application design  
D. Only the browser version  

**Answer:** B. The expected business rule, actual behavior, and impact

## 21. Key Takeaways

After completing Day 27, you should understand:

- What business logic is.
- What business logic vulnerabilities are.
- How application workflows operate.
- Workflow bypass.
- Price and quantity manipulation.
- Coupon and discount abuse.
- Payment verification weaknesses.
- Refund and cancellation abuse.
- Race conditions.
- Account, subscription, and reward abuse.
- Frontend versus backend validation.
- How to inspect business workflows using Burp Suite.
- How to document business logic findings.

### Further Learning Resources

1. OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
2. OWASP Business Logic Security Cheat Sheet: https://cheatsheetseries.owasp.org/
3. PortSwigger Web Security Academy: https://portswigger.net/web-security
4. OWASP Juice Shop: https://owasp.org/www-project-juice-shop/

---

### Day 27 Completion Checklist

- [ ] I understand business logic vulnerabilities.
- [ ] I can explain application workflows.
- [ ] I understand workflow bypass.
- [ ] I understand price and coupon manipulation.
- [ ] I understand payment and refund weaknesses.
- [ ] I understand race conditions.
- [ ] I can distinguish frontend and backend validation.
- [ ] I have inspected an authorized application workflow using Burp Suite.
- [ ] I have completed the assignment and knowledge check.

**Learn responsibly. Test ethically.**
