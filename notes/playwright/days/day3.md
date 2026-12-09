# **Day 3 – Assertions, Test Design and Synchronization**

## **Python + Pytest + Playwright | TAP Browser Automation Series**

**Today's mission:** Teach the browser to distinguish between a successful user journey and a failed one.

Yesterday, we learned how to open a browser, navigate to a page, locate elements and perform actions. Today, we will teach our automation scripts to **verify application behaviour**.

## **1. Start with a real-world situation**

Imagine a customer visiting the Transflower Retail Store.

The customer:

1. Opens the login page.
2. Enters a username.
3. Enters a password.
4. Clicks Login.
5. Expects to reach the Dashboard.

Now ask the class:

**Mentor:** "If our automation script clicks the Login button successfully, does that mean login was successful?"

**Student:** "Not necessarily, Sir. We must verify whether the customer actually reached the Dashboard."

**Mentor:** "Exactly! Clicking is an action. Verifying the result is testing."

This is the central idea of assertions.

## **2. What is an assertion?**

An assertion checks whether the actual application behaviour matches the expected behaviour.

**Test execution flow**

**Arrange**

Prepare browser and test data

**Act**

Perform browser interaction

**Assert**

Verify expected result

This is called the **AAA pattern**:

- Arrange – prepare the test.
- Act – execute the action.
- Assert – verify the outcome.

## **3. Python assert vs Playwright expect**

Both are useful, but they serve slightly different purposes.

| Python `assert`              | Playwright `expect`                        |
| ---------------------------- | ------------------------------------------ |
| Checks a Python expression   | Checks browser/application state           |
| Executes immediately         | Retries supported assertions until timeout |
| Useful for calculated values | Useful for dynamic web elements            |

**Example – Python assert**

```
def test_calculation():    actual_total = 100 + 200    expected_total = 300    assert actual_total == expected_total
```

**Example – Playwright expect**

```
from playwright.sync_api import expectdef test_homepage(page):    page.goto("https://example.com")    heading = page.get_by_role(        "heading",        name="Example Domain"    )    expect(heading).to_be_visible()
```

Notice that `expect()` waits for the expected condition instead of checking only once.

## **4. Important Playwright assertions**

| Assertion           | Purpose                        |
| ------------------- | ------------------------------ |
| `to_be_visible()`   | Element is visible             |
| `to_be_hidden()`    | Element is hidden              |
| `to_be_enabled()`   | Control is enabled             |
| `to_be_disabled()`  | Control is disabled            |
| `to_have_text()`    | Element has expected text      |
| `to_contain_text()` | Element contains expected text |
| `to_have_value()`   | Input has expected value       |
| `to_have_url()`     | Browser has expected URL       |
| `to_have_title()`   | Page has expected title        |

Example:

```
from playwright.sync_api import expectdef test_login_page(page):    page.goto("http://localhost:5000/Account/Login")    expect(page).to_have_title("Customer Login")    expect(        page.get_by_label("Username")    ).to_be_visible()    expect(        page.get_by_label("Password")    ).to_be_visible()    expect(        page.get_by_role("button", name="Login")    ).to_be_enabled()
```

## **5. Design positive and negative test cases**

A good tester does not only ask:

"Does the application work when everything is correct?"

A good tester also asks:

"What happens when the customer makes a mistake?"

Consider our Retail Store login page.

| Test ID  | Scenario                              | Expected result           |
| -------- | ------------------------------------- | ------------------------- |
| LOGIN001 | Valid username and password           | Dashboard displayed       |
| LOGIN002 | Invalid password                      | Error message displayed   |
| LOGIN003 | Invalid username                      | Login rejected            |
| LOGIN004 | Empty username                        | Validation displayed      |
| LOGIN005 | Empty password                        | Validation displayed      |
| LOGIN006 | Both fields empty                     | Validation displayed      |
| LOGIN007 | Direct Dashboard access without login | Redirect or access denied |

**Positive testing:** Verify valid user journeys.

**Negative testing:** Verify invalid inputs, unauthorized access and failure conditions.

## **6. Implement login automation**

Assume our application provides:

- Login page: `/Account/Login`
- Dashboard: `/Dashboard`
- Username field: `Username`
- Password field: `Password`

Create `tests/test_login.py`.

```
import refrom playwright.sync_api import expectdef test_valid_customer_login(page):    # Arrange    page.goto("http://localhost:5000/Account/Login")    # Act    page.get_by_label("Username").fill("customer1")    page.get_by_label("Password").fill("Password@123")    page.get_by_role(        "button",        name="Login"    ).click()    # Assert    expect(page).to_have_url(        re.compile(r".*/Dashboard")    )    expect(        page.get_by_role(            "heading",            name="Dashboard"        )    ).to_be_visible()
```

This test verifies the result of the complete login journey, not just the button click.

### **Negative test – Invalid password**

```
def test_invalid_password(page):    page.goto("http://localhost:5000/Account/Login")    page.get_by_label("Username").fill("customer1")    page.get_by_label("Password").fill("WrongPassword")    page.get_by_role(        "button",        name="Login"    ).click()    expect(        page.get_by_text("Invalid username or password")    ).to_be_visible()    expect(page).to_have_url(        re.compile(r".*/Account/Login")    )
```

The error text and URL should match the actual application's behaviour.

## **7. Data-driven testing with pytest**

Suppose we want to test five different invalid passwords.

Should we write five separate test functions?

Not necessarily. Pytest provides `@pytest.mark.parametrize`.

```
import pytestfrom playwright.sync_api import expect@pytest.mark.parametrize(    "username, password",    [        ("customer1", "wrong123"),        ("customer1", "123456"),        ("unknown", "Password@123"),        ("", "Password@123"),        ("customer1", "")    ])def test_invalid_login(page, username, password):    page.goto("http://localhost:5000/Account/Login")    page.get_by_label("Username").fill(username)    page.get_by_label("Password").fill(password)    page.get_by_role(        "button",        name="Login"    ).click()    expect(        page.get_by_role("button", name="Login")    ).to_be_visible()
```

This is a basic illustration. Empty-field validation may behave differently from invalid credentials, so in a production test suite, separate those scenarios and assert their specific validation messages.

**Mentor's observation:** One test function can execute multiple test data combinations. This is called data-driven testing.

## **8. Understanding synchronization and auto-waiting**

Consider this situation:

The tester clicks the Search button. The application calls an API. The server takes two seconds to return the result. The browser updates the product list.

If our automation checks the result immediately, it may fail even though the application is working correctly.

This is a synchronization problem.

**Browser and server interaction**

**Playwright**

Click Search

**Web application**

Send API request

**Backend API**

Process request and return data

**Browser**

Render product results

**Playwright assertion**

Verify product results

Playwright automatically waits for many browser operations:

- Locator to become actionable before clicking.
- Element to become editable before filling.
- Expected conditions in web-first assertions.

For example:

```
from playwright.sync_api import expectdef test_product_search(page):    page.goto("http://localhost:5000")    page.get_by_placeholder(        "Search products"    ).fill("Laptop")    page.get_by_role(        "button",        name="Search"    ).click()    expect(        page.get_by_text("Laptop")    ).to_be_visible()
```

The assertion retries until the element becomes visible or the timeout expires.

### **Why should we avoid&#x20;**`time.sleep()`**?**

```
import timetime.sleep(5)
```

This pauses the test for a fixed duration, whether the page needs that time or not.

Problems:

- Slows down test execution.
- Can still fail if the application takes longer.
- Makes tests less reliable.

Prefer Playwright's auto-waiting and web-first assertions.

When you need to synchronize with a specific network event, use an appropriate response or request wait rather than an arbitrary delay.

## **9. Protect the Dashboard route**

A customer should not access a protected Dashboard without authentication.

Create another test:

```
def test_dashboard_without_login(page):    page.goto("http://localhost:5000/Dashboard")    expect(page).to_have_url(        re.compile(r".*/Account/Login")    )
```

This test assumes the application redirects unauthenticated users to the login page. If your application returns an HTTP 401 or 403 response instead, assert that behaviour accordingly.

This is an important security-oriented functional test.

## **10. TAP Practical Lab – Retail Store Login Testing**

[Express Nachbestellung: schnell & einfach l Fielmann](https://images.openai.com/static-rsc-4/gonOkRDcNDY3jZVM2RIsnPFWvYrnqNtzvg72v4cJAer29PYtYDIaXCb6oJy0RlJIPzcAdXlYxzzEccuTSqmX5f7XNIZAB07QQTK2YE-eM9jBCgHtx970L17CUzHya_AnJwHBv08ISNkq7AgF1YK7a-ylnKw8KDOtB4u4ky6flp0?purpose=inline)

[B2B Portal & Sales Reps | DivSuite - Wholesale and Field Sales](https://images.openai.com/static-rsc-4/QQJXln7_fWmslXtHfsjPkLsp5M_aGf1qAEdub4A7lG7OAQnOUl0_kC5Du45zfPwuJlSmrSLYY2RP-CUAZzE8lNPCw_CHCafKYGBQLqdC6iBZ3VQqoE-WhASGmrDmVtEO9o53aa8_xM6-SMagDJN6p5qXOu8ox7YWIs5-lnUGfpc?purpose=inline)

[How do I reset my Zip Account password? – Help Centre](https://images.openai.com/static-rsc-4/OPVp3F5yC-11R7UNkPPuedgKoNP0nODdcrWQZ5K_J2hyrNiV_YACI8j_mQXCLVa_VfD8N2stBcc3OWYJcrUF7hkbjw7YO5p6cjI08VWfB2YcPBozRB_5CtThuO19rHGEdLdMF0oIAfXZMgaAALpyHIFwLspsvD07rCJ6-Gb85wQ?purpose=inline)

7

**Business problem:** The Transflower Retail Store wants to ensure that only authenticated customers can access their account dashboard.

### **Student activities**

1. Inspect the login page using browser DevTools.
2. Identify the username and password selectors.
3. Prepare positive and negative test cases.
4. Implement automation using Python and Pytest.
5. Execute tests in Chromium.
6. Capture screenshots for failed tests.
7. Prepare a test execution report.

### **Suggested project structure**

```
TransflowerRetailQA/
│
├── tests/
│   ├── test_homepage.py
│   ├── test_login.py
│   └── test_dashboard.py
│
├── screenshots/
│
├── reports/
│
├── conftest.py
├── pytest.ini
└── requirements.txt
```

### **Execute tests**

```
# Run all tests
pytest

# Run login tests
pytest tests/test_login.py

# Run with visible browser
pytest --headed

# Run on Firefox
pytest --browser firefox

# Run on Chromium
pytest --browser chromium
```

## **11. Day 3 classroom assessment**

**Knowledge check**

0/4 answered

**Q1. Which statement verifies that a Dashboard heading is visible?**

page.click()

expect(heading).to_be_visible()

time.sleep(5)

**Q2. What does negative testing verify?**

Only successful journeys

Invalid inputs and failure scenarios

Only browser installation

**Q3. Why should we avoid fixed time.sleep() calls?**

They make tests faster

They guarantee success

They waste time and do not guarantee the page is ready

**Q4. Which Pytest feature supports multiple data combinations?**

@pytest.mark.parametrize

page.goto()

browser.close()

Submit answers

## **12. Day 3 homework**

Build a login automation suite with these requirements:

- Valid login.
- Invalid username.
- Invalid password.
- Empty username.
- Empty password.
- Direct Dashboard access without login.
- Verify expected URL and error messages.
- Run the test suite and submit a report.

**Deliverables:** Python test files, test-case document, execution report and screenshots of failures.

## **13. What did we learn?**

## **Day 1 → Day 3 learning journey**

1. **Day 1 – Browser Automation Fundamentals**

   Browser, DOM, HTML, CSS selectors and user interactions.
2. **Day 2 – Python + Playwright Setup**

   Browser, Context, Page, Locator and first automation test.
3. **Day 3 – Assertions and Synchronization**

   AAA pattern, Pytest assertions, Playwright expect, negative tests and auto-waiting.

**Mentor's closing thought:**

> A script that clicks a button is automation. A script that verifies whether the customer's problem was solved is testing.

**Next lesson: Day 4 – Advanced Locators, Dynamic Web Elements and Browser Inspection using Python Playwright.**