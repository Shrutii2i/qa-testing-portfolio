# Bug Report: [Short, descriptive title of the issue]

## Environment Details
- **Application:** MindBridge
- **Environment:** Localhost (`http://localhost:3000`)
- **Test Account:** admin@mindbridge.local
- **Browser:** Chrome
- **Date/Time:** November 28, 2026

## Severity & Priority
- **Severity:** [Major]
- **Priority:** [High]
The zip code field accepts invlaid input without displaying validation errors, potentially compromising data integrity and affecting downstream processes such as address verification, shipping and billing. 

## Prerequisites / Pre-conditions
1. MindBridge application is running.
2. User is logged in using the admin test account.
3. At least one course is added to the cart.

## Steps to Reproduce
1. Navigate to `http://localhost:3000` and sign in.
2. Go to the **Catalogue** and open any course.
3. Click **Add to cart**, open the cart, and select **Checkout**.
4. In the **Zip code** field, enter the problematic value tested:
   * *Value used:* [e.g., letters, too short/long (12, 1234567890), symbols (@#%), empty]
5. Click **Place order**.

## Expected Result
The system should validate the input and either:
- Reach the order success page (if valid data).
- Display a clear, user-friendly error message preventing submission (if invalid/edge case data).

## Actual Result
The zip code accepted invaild inputs: letters, too short/long (12, 1234567890), symbols (@#%)
No validation erros are displayed when invalid inputs are entered.
Validation error is displayed when Zip code field is left blank. 

## Test Data / Edge Case Notes
This issue was identified while performing edge-case validation on the Zip Code field. Tested variations include:
- [Fail] Letters (e.g., "ABCDE")
- [Fail] Too short / too long length boundaries (e.g., "12", "1234567890")
- [Fail] Special symbols (e.g., "@#%")
- [Pass] Empty/Blank field

## Attachments
- **Screenshots/Video:**
### Evidence 1: Invalid Input Numbers and Symbols
- Input: 94105%
- Action: Clicked Submit
- Actual Result: No validation error displayed.
![ZipCode_Invalid](ZipCode_Invalid_Input_Testing.png)
![ZipCode_Invalid](ZipCode_Invalid_Input_Output.png) 

### Evidence 2: Invalid Input Letters
- Input: ABcD
- Action: Clicked Submit
- Actual Result: No validation error displayed.
![INPUT_LETTER.png](INPUT_LETTER.png)
![OUTPUT_LETTER.png](OUTPUT_LETTER.png)

- **Console Logs:** [Paste any relevant browser console error logs here]