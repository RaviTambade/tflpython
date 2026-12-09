# **Day 4 – Advanced Locators, Dynamic Web Elements and Browser Inspection**

## **Python + Pytest + Playwright | Transflower TAP QA Automation**

Practical learning day

**Today's mission:** Learn how to identify, locate and interact with elements on real-world dynamic web pages.

Yesterday, we learned assertions, positive and negative testing, and synchronization.

Today, we will go deeper into one of the most important skills in browser automation: **finding the correct element reliably.**

## **1. A classroom story: Finding a product in a supermarket**

Imagine visiting a supermarket.

You want to purchase a laptop.

You might identify it by:

- Product name.
- Product category.
- Brand.
- Price.
- Shelf location.

Now imagine the supermarket has 10,000 products. Searching randomly is not practical.

A browser page is similar. It may contain hundreds of HTML elements.

A tester must identify the correct element using its properties, relationships and behaviour.

**Mentor:** "How does Playwright identify a Login button?"

**Student:** "Using a locator, Sir."

**Mentor:** "Correct. But what if the page contains three buttons named Login? How will you identify the correct one?"

That is where advanced locator strategies become important.

## **2. Understand the DOM structure**

Consider this HTML:

```
<div class="login-container">

    <h2>Customer Login</h2>

    <form id="loginForm">

        <label for="username">Username</label>
        <input
            type="text"
            id="username"
            name="username"
        />

        <label for="password">Password</label>
        <input
            type="password"
            id="password"
            name="password"
        />

        <button type="submit">
            Login
        </button>

    </form>

</div>
```

Its DOM hierarchy looks like this:

```
HTML
 |
 └── BODY
      |
      └── DIV.login-container
           |
           ├── H2
           |
           └── FORM#loginForm
                |
                ├── LABEL[username]
                ├── INPUT#username
                |
                ├── LABEL[password]
                ├── INPUT#password
                |
                └── BUTTON
                     |
                     └── Login
```

Playwright locators help us identify these elements.

## **3. Locator strategies**

### **A. Locate by role**

This is generally a preferred strategy because it reflects how users perceive the interface.

```
page.get_by_role(    "button",    name="Login")
```

Other examples:

```
page.get_by_role("heading", name="Customer Login")page.get_by_role("link", name="Forgot Password")page.get_by_role("checkbox", name="Remember Me")
```

### **B. Locate by label**

Useful for form controls with properly associated labels.

```
page.get_by_label("Username").fill("customer1")page.get_by_label("Password").fill("Password@123")
```

### **C. Locate by placeholder**

```
page.get_by_placeholder(    "Search products").fill("Laptop")
```

### **D. Locate by text**

```
page.get_by_text("Welcome to Transflower Retail Store")
```

### **E. Locate by test ID**

For enterprise applications, developers can provide stable test-specific identifiers.

HTML:

```
<button data-testid="checkout-button">
    Checkout
</button>
```

Python:

```
page.get_by_test_id("checkout-button").click()
```

### **F. Locate using CSS selectors**

```
page.locator("#username")page.locator(".login-container")page.locator("input[name='password']")page.locator("button[type='submit']")
```

### **Locator strategy comparison**

| Strategy    | Example                | Recommended use          |
| ----------- | ---------------------- | ------------------------ |
| Role        | `get_by_role()`        | Buttons, links, headings |
| Label       | `get_by_label()`       | Form fields              |
| Placeholder | `get_by_placeholder()` | Search and input fields  |
| Text        | `get_by_text()`        | Text content             |
| Test ID     | `get_by_test_id()`     | Stable automation hooks  |
| CSS         | `locator()`            | Specific DOM structures  |

**Mentor's advice:** Prefer user-facing locators first. Use CSS selectors when the UI does not expose a suitable accessible locator.

## **4. Handling multiple matching elements**

Consider a retail store with several Add to Cart buttons.

```
<div class="product-card">
    <h3>Laptop</h3>
    <button>Add to Cart</button>
</div>

<div class="product-card">
    <h3>Mobile</h3>
    <button>Add to Cart</button>
</div>

<div class="product-card">
    <h3>Keyboard</h3>
    <button>Add to Cart</button>
</div>
```

This locator is ambiguous:

```
page.get_by_role(    "button",    name="Add to Cart")
```

There are three matching buttons.

We need to narrow the search.

```
product = page.locator(".product-card").filter(    has_text="Laptop")product.get_by_role(    "button",    name="Add to Cart").click()
```

Here:

- `locator()` identifies product cards.
- `filter()` narrows the matching cards.
- `get_by_role()` identifies the button inside the selected card.

This is called **locator chaining**.

## **5. Working with dynamic web elements**

Modern web applications change their DOM frequently.

Examples:

- Search suggestions appear after typing.
- Product lists update after an API response.
- Shopping cart totals change.
- Loading indicators disappear.
- Notifications appear temporarily.

Consider an autocomplete search box.

[How to Add a Smart Search Box With Suggestions to an E-Store](https://images.openai.com/static-rsc-4/ufjcbXPcwd2pcAI5mnN8LEG7sS1hDNnUuySeAlIY7YeLagNlqpk1kFyHzhbnfeDT7t5pPwv6XLDniHsUc8DkhSDxN1jkiHmPVfuOn32iNWHTP-0d3IFo0o0_o-rUz4JjyEAy5GK48GpokoIIKDxyTB_LOlRU0jZcqSWMESiuPVU?purpose=inline)

[searchanise.io](https://searchanise.io/blog/search-suggestions/?utm_source=chatgpt.com)

HTML example:

```
<input
    id="productSearch"
    placeholder="Search products"
/>

<div class="suggestions">
    <div class="suggestion">Laptop</div>
    <div class="suggestion">Laptop Bag</div>
    <div class="suggestion">Laptop Stand</div>
</div>
```

Playwright test:

```
from playwright.sync_api import expectdef test_product_autocomplete(page):    page.goto("http://localhost:5000")    search = page.get_by_placeholder(        "Search products"    )    search.fill("Laptop")    suggestion = page.get_by_text(        "Laptop Bag",        exact=True    )    expect(suggestion).to_be_visible()    suggestion.click()
```

Playwright's web-first assertion waits for the suggestion to become visible.

## **6. Handling tables**

Suppose the Admin Dashboard displays customer information.

Example HTML:

```
<table id="customers">
    <tr>
        <th>Name</th>
        <th>Email</th>
        <th>Status</th>
    </tr>

    <tr>
        <td>Rahul</td>
        <td>rahul@example.com</td>
        <td>Active</td>
    </tr>

    <tr>
        <td>Priya</td>
        <td>priya@example.com</td>
        <td>Inactive</td>
    </tr>
</table>
```

Find a particular customer row:

```
customer_row = page.locator(    "#customers tr").filter(has_text="Rahul")expect(customer_row).to_be_visible()
```

Verify the status:

```
expect(    customer_row).to_contain_text("Active")
```

Count the customer rows:

```
rows = page.locator("#customers tr")assert rows.count() == 3
```

Remember: this example counts the header row as well. For customer-only rows, use a more specific selector such as `#customers tr:has(td)`.

## **7. Handling dropdowns, checkboxes and radio buttons**

Consider a customer registration form.

```
<select id="country">
    <option value="india">India</option>
    <option value="usa">USA</option>
</select>

<input type="checkbox" id="terms"/>

<input
    type="radio"
    name="accountType"
    value="personal"
/>

<input
    type="radio"
    name="accountType"
    value="business"
/>
```

Python automation:

```
def test_registration_controls(page):    page.goto("http://localhost:5000/Register")    page.locator("#country").select_option("india")    page.locator("#terms").check()    page.locator(        "input[name='accountType'][value='business']"    ).check()
```

Verify the selected state:

```
from playwright.sync_api import expectexpect(page.locator("#terms")).to_be_checked()expect(    page.locator("#country")).to_have_value("india")
```

## **8. Browser inspection using DevTools**

A tester should know how to inspect the browser before writing automation.

[Inspect mode: Quickly analyze element properties  |  Chrome DevTools  |  Chrome for Developers](https://images.openai.com/static-rsc-4/lnvGkezTHsO_CiCCRHj2jr-Z-pzB_s1dxCHZhi9TskWImW0xSRX5QtDjFitqDGOMcW6SJnfBu-pbb8DPCi8NTw52UN8dbiMKpRT7K4c-SlAyY3rcAbIjyN-IKNJPIWV5cnwBShjfdtYGaZ22JukO3IGLZgJAHPyscj0_1_3iTcw?purpose=inline)

[How to fix NotFoundException error in Selenium?](https://images.openai.com/static-rsc-4/K5no5hITgJmLY-riYa3-L7QPed05JFdkb80eowyG8YCIM9WOsSMlj3kZ1Snyqy18hkd_pXw0zseOBo3OanVupU45ohSSGjjaUhZJN9AUYdsfF-uJ00cnz3kERWraPwF7WCXfhEu-F4cEuMiWgBspToGQRikpItd4_HHfApDNdeA?purpose=inline)

[DSGVO – Fonts und Scripts – Abmahnungen vermeiden](https://images.openai.com/static-rsc-4/FefCYoxX_fbR-B23K0TL9eC9WrbTpa_iMbB1hENj5YrhI9FxDkcfemkWM9lKoIutXqxae1gWkqPuwwU-w66eUkS4dKRgyLTBIkj2XH2t43nUvLo0kK_XfJXSGMgmumxJ2awMLf6zSK4r6qr_2aQX_KLTIcLBrnXauH8cdIVVE8c?purpose=inline)

8

### **Important DevTools panels**

| Panel       | Purpose                                            |
| ----------- | -------------------------------------------------- |
| Elements    | Inspect HTML and DOM                               |
| Console     | Check JavaScript errors and test selectors         |
| Network     | Inspect API calls and responses                    |
| Application | Inspect cookies, local storage and session storage |
| Sources     | Debug JavaScript                                   |

### **Practical inspection exercise**

1. Open Transflower Retail Store.
2. Press F12.
3. Select the Elements panel.
4. Click the element selector icon.
5. Select the Login button.
6. Inspect its HTML.
7. Identify its accessible role, text, ID or test ID.
8. Write a Playwright locator for it.

You can also use Playwright's Inspector:

```
pytest --headed
```

For interactive debugging, set the environment variable:

**Windows PowerShell**

```
$env:PWDEBUG="1"
pytest tests/test_login.py
```

**Windows CMD**

```
set PWDEBUG=1
pytest tests/test_login.py
```

## **9. Advanced browser inspection with Playwright**

Playwright also provides methods to inspect elements and their properties.

```
def test_inspect_login_form(page):    page.goto("http://localhost:5000/Account/Login")    username = page.get_by_label("Username")    print("Visible:", username.is_visible())    print("Enabled:", username.is_enabled())    print("Count:", username.count())
```

Read an element's text:

```
heading = page.get_by_role(    "heading",    name="Customer Login")print(heading.text_content())
```

Get an attribute:

```
login_button = page.get_by_role(    "button",    name="Login")print(login_button.get_attribute("type"))
```

For assertions, prefer `expect()` where you need waiting and retries.

## **10. Practical TAP Lab – Product Catalogue Automation**

[Tienda en Línea  |  Tiendana](https://images.openai.com/static-rsc-4/Qx7nqe27QlgpNGJWdulfVoAmPvBqtaBJrrzMAtmPIBX0dx9oMaAgIVFKdspBS_81HS_IMmrzdtd67v4cL3i6aFyhHCCPDaQoMBRVbFSgSxT-Y-HHvSYxH6iY2q_NZuHg1dxNZ9XoS_e685j0i0UMQvg0OLekNn7fvZxZ1ZVQ03g?purpose=inline)

[15+ Shopping Cart Template HTML and CSS(Free Code + Demo)](https://images.openai.com/static-rsc-4/BJwAy00mQ6uCtm-9bzDR3CbUizDVGTcQD8waW1KxEo2_9GV6f5c5nwtcDQKiWKD7Qjk2xbnli-OHejYe0RzbeBVmiYI20Oy9YqSvWMHwrwfZHI8bWKzWB5D0vYUV-sTQ8tHRAKlhEoMwwtKLDc7zmG0ySNd7HgoIRGr8BhLFnMQ?purpose=inline)

[Best Electronics Ecommerce Marketplace Platform Software](https://images.openai.com/static-rsc-4/5Il73ZXWgGFnc081c_4FDHxHuxx_iWtp2jPj9k2zMWn39_XYQbNoq0JaVwA9bwJihSuJU7z9hzfbolR56dRFlEO_FraxVNQzj3-OmhISqWNxuaHRcaBJfW4b-dB3gheRFC_vZ9drWl_yi0yFcGFSfDLUQBTVLP9ZpmxLaOOs4xU?purpose=inline)

10

**Business requirement**

The Transflower Retail Store has a product catalogue. Customers should be able to:

- Search products.
- View product details.
- Filter by category.
- Add a selected product to the cart.
- Verify the cart count.

### **Student assignment**

Build a Playwright test suite using Python and Pytest.

**Test scenarios**

| Test ID | Scenario                   | Expected result                       |
| ------- | -------------------------- | ------------------------------------- |
| CAT001  | Open product catalogue     | Products displayed                    |
| CAT002  | Search Laptop              | Matching products displayed           |
| CAT003  | Select product category    | Products filtered                     |
| CAT004  | Add Laptop to cart         | Cart updated                          |
| CAT005  | Add two products           | Cart count becomes 2                  |
| CAT006  | Search unavailable product | No products message                   |
| CAT007  | Open product details       | Correct product information displayed |

### **Example automation**

```
from playwright.sync_api import expectdef test_add_laptop_to_cart(page):    page.goto("http://localhost:5000/Products")    laptop = page.locator(        ".product-card"    ).filter(        has_text="Laptop"    )    expect(laptop).to_be_visible()    laptop.get_by_role(        "button",        name="Add to Cart"    ).click()    expect(        page.get_by_test_id("cart-count")    ).to_have_text("1")
```

This example assumes the application uses `.product-card` and `data-testid="cart-count"`. Adjust the selectors to match your actual application.

## **11. Day 4 assignment – Build a Locator Repository**

Ask each TAP student to create a document named `LocatorRepository.md`.

Example:

```
# Transflower Retail Store
## Locator Repository

### Login Page

| Element | Locator |
|---|---|
| Username | get_by_label("Username") |
| Password | get_by_label("Password") |
| Login | get_by_role("button", name="Login") |

### Product Catalogue

| Element | Locator |
|---|---|
| Search | get_by_placeholder("Search products") |
| Product Card | locator(".product-card") |
| Add to Cart | get_by_role("button", name="Add to Cart") |
| Cart Count | get_by_test_id("cart-count") |
```

Students must inspect the actual application and document the real locators, rather than blindly copying these examples.

## **12. Classroom assessment**

**Check your understanding**

Answer all four questions

0/4

**1. Which locator is generally preferred for a Login button?**

get_by_role()

time.sleep()

page.title()



**2. How do we narrow down a product card containing Laptop?**

filter(has_text='Laptop')

browser.close()

page.reload()



**3. Which DevTools panel helps inspect API requests?**

Elements

Network

Sources



**4. What is a stable test-specific locator?**

data-testid

random CSS class

nth-child(7)



Check answers

## **13. Day 4 learning outcomes**

By the end of today's session, students should be able to:

1. Understand DOM hierarchy.
2. Select elements using multiple locator strategies.
3. Handle duplicate elements using locator chaining and filtering.
4. Automate dynamic search suggestions.
5. Work with tables, dropdowns and checkboxes.
6. Inspect elements using browser DevTools.
7. Build reusable locator documentation.

## **14. Mentor's closing thought**

A browser automation engineer should not start by asking:

"How do I click this button?"

The better questions are:

- What business operation does this button represent?
- Which DOM element represents that operation?
- How can I identify it reliably?
- What should happen after clicking it?
- How can I prove that the expected result occurred?

**Remember: Good automation begins with understanding the application, not writing selectors.**

**Next: Day 5 – Page Object Model (POM), reusable test architecture, fixtures and test data management using Python Pytest + Playwright.**