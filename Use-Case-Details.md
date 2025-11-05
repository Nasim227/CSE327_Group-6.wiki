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

<br>
<br>

**3. Title :** Search Products

**Actor :** User

**Scenario :**

1. The user enters one or more keywords in the search bar.
2. After the entry user is to redirected to a page where products are shown according to users search entry.
3. The product list updates in real time to reflect relevant results.

4. The user selects a product from the search results to view its details page.


**Exceptions :**
1. Page is not found/loaded.
2. Database is not connected.

**Preconditions :**

1. The user is on the product listing or home page.
2. Database is connected to the page.

**Postconditions :**
1. Products are shown according to search result.
2. If no matching products are found a **“No products found”** is shown.
3. User can click on product and see details.
4. If database is not connected an error message is shown.


<br><br>
**4. Title :** Filter Products

**Actor :** User

**Scenario :**
1. User selects one or more filter options (e.g., category, price range, brand).
2. System dynamically updates the product list to show only the products matching the selected criteria.
3. User may apply multiple filters simultaneously to refine the results.
4. User can click the “Clear Filters” option to remove all filters and return to the full product list.

**Exceptions :**
1. Page is not found/loaded.
2. Database is not connected.

**Preconditions :**
1. The user is on the product listing page.
2. Database is connected to the page.

**Postconditions :**
1. Products are filterd and shown accordingly.
2. If no matching products are found after using the filters a **“No products found”** is shown.
3. User can click on product and see details.
4. If database is not connected an error message is shown.

<br><br>