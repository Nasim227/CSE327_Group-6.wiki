**1. Title :** Signup 

**Actor:** Customer (New User)  

**Scenario:**  
A new visitor creates an account to gain access to personalized features and purchasing capabilities.  
The user navigates to the registration page, fills in required details such as name, email, password, phone, and address, and submits the form.  
The system validates all inputs, checks if the email is unique, hashes the password for security, and creates a new account.  
If registration is successful, a confirmation message is displayed, and the user is redirected to the login page.  

If any validation errors occur, the system provides clear error messages so the user can correct them and resubmit.  
If the email already exists, the user is prompted to log in instead.  
In rare cases where a database or server error occurs, the system notifies the user to try again later while logging the issue for admin review.  

**Preconditions:**  
• User must have internet connectivity  
• User must have a valid email address  
• User is not already registered  

**Postconditions:**  
• A new user account is created and stored securely in the database  
• User can now log in using the registered credentials  
• Registration event is logged in the system  

**Exceptions:**  
• Email already registered — user prompted to log in  
• Invalid or missing input fields — system requests correction  
• Server or database error — registration temporarily unavailable  

---

**2. Title :** Login

**Actor:** Customer, Administrator  

**Scenario:**  
A registered user (customer or admin) authenticates to access their account and system features.  
The user visits the login page, enters their registered email and password, and optionally checks “Remember Me” for persistent login.  
The system validates the input format, verifies credentials against the database, and creates a session upon successful authentication.  
If “Remember Me” is enabled, a secure token is generated for automatic login on future visits.  
Once authenticated, users are redirected to the appropriate dashboard (customer or admin) based on their role.  

If the credentials are incorrect, the system displays “Invalid email or password” and logs the failed attempt for security monitoring.  
If the account has been suspended or locked, the user is informed and cannot proceed.  
If the session creation process fails due to technical reasons, the system displays an appropriate error and suggests retrying later.  

**Preconditions:**  
• User must already be registered  
• User must have internet connectivity  
• User is not currently logged in  

**Postconditions:**  
• A valid session is created and user gains access to authenticated features  
• Login event is logged for audit and security  
• System maintains correct user role and dashboard access  

**Exceptions:**  
• Invalid credentials — system denies access and logs attempt  
• Account locked or suspended — user cannot log in  
• Session creation or token failure — user prompted to retry  

---

**3. Title :** Search Products

**Actor :** User

**Scenario :**
1. The user enters one or more keywords in the search bar.
2. After the entry user is to redirected to a page where products are shown according to users search entry.
3. The product list updates in real time to reflect relevant results.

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

---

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

---

**5. Title:** Navigation Bar

**Actor:** User

**Scenario:**
1. User opens the website and sees the navigation bar at the top of the page.
2. User clicks on a menu option such as Home, Products, Categories, About, or Contact.
3. The system redirects the user to the selected page immediately.
4. The active page link is highlighted to indicate the current section.
5. On smaller screens, the navigation bar collapses into a hamburger menu that expands when clicked.

**Exception:**
1. If a page link is broken, the system displays a “Page not found” message.
2. If the navigation bar fails to load, the user is prompted to refresh the page.
3. Network delay may cause slow response when switching pages.

**Precondition:**
1. User must have an internet connection.
2. Website must be properly hosted and responsive.

**Postcondition:**
1. The selected page loads successfully.
2. The navigation bar remains visible and functional on all pages.

---

**6. Title:** Home Page

**Actor:** User

**Scenario:**
1. User clicks Home from the navigation bar or directly visits the website URL.
2. The system loads the home page containing the banner, featured products, and key sections.
3. User scrolls through banners and featured items.
4. User can click on any product or button like Shop Now or Learn More to view more details.
5. The page layout adjusts automatically to different screen sizes.

**Exception:**
1. If banners or featured products fail to load, placeholders or fallback messages appear.
2. If the page takes too long to load, a “Please wait” message is displayed.
3. If any link or button fails, the system advises the user to refresh the page.

**Precondition:**
1. User has a stable internet connection.
2. Browser supports JavaScript and responsive design.

**Postcondition:**
1. The home page displays successfully with all content visible.
2. User can interact with all home page elements and navigate to other sections smoothly.

---
**7. Title :** Show Products

**Actor:** User

**Scenario:**
1. The user navigates to the product listing page.
2. The system loads all available T-shirt products from the database.
3. Each product is displayed with its image, name, price, and short description.
4. The user can click on any product to view detailed information such as size, color, and stock availability.

**Exceptions :**
1. Page is not found/loaded.
2. Database is not connected.
3.  Product data (image, price, or description) is missing.

**Preconditions :**
1. The user is on the home or product listing page.
2. The database connection is active.

Postconditions:
1. All available T-shirts are displayed with their details.
2. If no T-shirts are available, a message “No products found” is shown.
3. If product information is missing, a default placeholder and message are displayed.
4. The user can click any product to view its full details.

---

**8. Title:** Shopping Cart

**Actor:** User

**Scenario :**
1. The user clicks “Add to Cart” on a T-shirt product.
2. The system adds the selected product to the cart or updates its quantity if it already exists.
3. A confirmation message appears after successfully adding the item.
4. The user can open the cart page to view all added items with images, names, prices, quantities, and subtotals.
5. The user can modify quantities or remove products.
6. The total price updates automatically as changes occur.
7. If the cart is empty, the system displays “Your cart is empty.”
8. The user can proceed to checkout from the cart page.

**Exceptions :**
1. The product is out of stock (“This item is currently unavailable”).
2. Product details (price or stock) change while in cart — system updates cart and notifies user.
3. Page or cart data fails to load — system suggests refreshing.

**Preconditions :**
1. The user is logged in or session is active.
2. The database connection is established.
3. At least one product exists in the catalog.

**Postconditions :**
1. Product(s) are successfully added or updated in the shopping cart.
2. The cart reflects real-time updates in price and quantity.
3. The user can manage items or proceed to checkout.
4. Appropriate messages are displayed for errors or empty states.
