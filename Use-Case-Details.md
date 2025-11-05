# Use Case Details
---

## Sign up


**Title:** Sign up

**Actor:** Customer (New User)

**Description:** A new visitor creates an account to access personalized features and make purchases.

**Precondition:**
* User must have internet connectivity
* User must have a valid email address
* User is not already registered

**Scenario (Main Flow):**
1.  User navigates to the registration (Sign Up) page.
2.  System displays the registration form.
3.  User enters required information (First Name, Last Name, Email address, Password).
4.  User optionally ticks the checkbox to "receive emails about our products, content updates, exclusive releases and more."
5.  User submits the form by clicking "CREATE ACCOUNT".
6.  System validates input data (e.g., email format, password strength).
7.  System checks if the email is unique.
8.  System creates a new user account with a hashed password, storing the marketing email preference.
9.  System creates a user session.
10. System displays a success message.
11. System redirects the user to their account dashboard (now logged in).

**Alternative Flows:**
* **AF1: Email Already Exists**
    1.  At step 7, if the email is already registered:
    2.  System displays an error message "Email already registered."
    3.  System highlights the email field.
    4.  User remains on the registration page (flow returns to step 3).
* **AF2: Invalid Input**
    1.  At step 6, if validation fails (e.g., password too weak, email invalid):
    2.  System displays specific error messages for each invalid field.
    3.  User corrects the information.
    4.  Flow continues from step 5.

**Exception:**
1.  **Server Error:** At step 8, if the database operation fails:
    * System displays a generic error message "An error occurred. Please try again later."
    * System logs the error for administrator review.
    * User is prompted to try again.

**Post condition:**
1.  **Successful:** New user account is created in the database, user session is active, and user can access authenticated features.
2.  **Unsuccessful:** User remains on the registration page (see Alternative Flows).
3.  **Exception:** User is prompted to try again (see Exception).

---

## Login

**Title:** Login

**Actor:** Customer, Administrator

**Description:** A registered user authenticates to access their account and system features.

**Precondition:**
* User must have a registered account
* User must have internet connectivity
* User is not already logged in

**Scenario (Main Flow):**
1.  User navigates to login page.
2.  System displays login form.
3.  User enters email and password.
4.  User optionally checks "Remember Me".
5.  User submits credentials.
6.  System validates input format.
7.  System verifies credentials against database.
8.  System creates user session.
9.  If "Remember Me" selected, system creates persistent token.
10. System redirects to appropriate dashboard (customer/admin).

**Alternative Flows:**
* **AF1: Invalid Credentials**
    1.  At step 7, if credentials don't match:
    2.  System displays "Invalid email or password".
    3.  User remains on login page.
    4.  Login attempt is logged.
    5.  Flow returns to step 3.
* **AF2: Account Locked**
    1.  At step 7, if account is suspended:
    2.  System displays "Account suspended. Contact support."
    3.  User cannot proceed.

**Exception:**
1.  **Session Creation Failure:** At step 8, if session cannot be created:
    * System displays technical error message.
    * User is prompted to try again.
    * Error is logged for administrator.

**Post condition:**
1.  **Successful:** User session is active, user has access to authenticated features, and the login event is logged.
2.  **Unsuccessful:** User remains on the login page (see Alternative Flows).
3.  **Exception:** User is prompted to try again (see Exception).


**Title:** Filter Products
**Actor:** User
**Description:**
User wants to filter products based on specific criteria such as category, price range, and brand to quickly find items that match their preferences and budget.

**Preconditions:**

The user is on the product listing page.

The system has already loaded the product list and available filter options (categories, brands, and price ranges).

Main Flow (Success Scenario):

The user selects one or more filter options (e.g., category, price range, brand).

The system dynamically updates the product list to show only the products matching the selected criteria.

The user may apply multiple filters simultaneously to refine the results.

The user can click the “Clear Filters” option to remove all filters and return to the full product list.

Alternative Flow (Failure Scenarios):

A1: No Matching Products

Condition: No products meet the selected filter criteria.

Action: The system displays a “No products found” message and provides an option to adjust or clear filters.

A2: Filter Load Failure

Condition: Filters fail to load due to a network or system issue.

Action: The system displays an error message notifying the user of the issue and suggests trying again later.

Postconditions:

The system displays the list of filtered products based on the user’s selections, or an appropriate message if no matches are found.