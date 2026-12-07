# Lab: Excessive trust in client-side controls

**Difficulty:** Apprentice  
**Status:** Solved  
**Category:** Business Logic Vulnerabilities

### Objective
Exploit insufficient server-side input validation in the purchasing workflow to buy a "Lightweight l33t leather jacket" for less than its original price.

### Vulnerability
The application excessively trusts client-controlled input during the purchasing process.

When a product is added to the cart, the application sends its price through a `price` parameter in the request. The server fails to independently verify the actual product price, allowing users to manipulate the price before completing the purchase.

### Exploitation

1. Log in using the supplied credentials:

   - **Username:** `wiener`
   - **Password:** `peter`

2. Attempt to purchase the "Lightweight l33t leather jacket". The order is rejected because the account does not have sufficient store credit.

3. Open Burp Suite and navigate to **Proxy → HTTP history**.

4. Find the request generated when adding the product to the cart.

5. Identify the `POST /cart` request containing the `price` parameter.

6. Send the request to Burp Repeater.

7. Modify the `price` parameter to an arbitrary integer and send the request.

8. Refresh the cart and verify that the product price has changed.

9. Repeat the process to set the price to an amount within your available store credit.

10. Complete the checkout process.

### Key Finding
The application trusted a client-controlled price parameter instead of retrieving and validating the actual product price on the server.

This allowed price manipulation and unauthorized purchasing at an unintended price.

### Final Result

**<badge color="success">Lab Solved</badge>**

| Detail | Result |
|---|---:|
| Product | Lightweight "l33t" Leather Jacket |
| Original price | $1337.00 |
| Purchased quantity | 5 |
| Final order total | $4.00 |
| Remaining store credit | $96.00 |

**Order confirmation:** Your order is on its way!

### Remediation
- Never trust prices or other sensitive values supplied by the client.
- Retrieve product prices directly from the server-side database.
- Calculate cart totals on the server.
- Validate product IDs, quantities, discounts, and prices before checkout.
- Enforce server-side business rules throughout the purchasing workflow.

### References
- [PortSwigger - Business Logic Vulnerabilities](https://portswigger.net/web-security/logic-flaws)
- [PortSwigger - Lab: Excessive Trust in Client-Side Controls](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls)
