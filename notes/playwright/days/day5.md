# **Day 5 – Page Object Model (POM), Reusable Test Architecture and Fixtures**

## **Python + Pytest + Playwright | Transflower TAP QA Automation**

Architecture and design day

**Today's mission:** Transform individual Playwright scripts into a maintainable automation framework.

In the previous four days, we learned how to:

- Understand browser automation.
- Install and use Python Playwright.
- Write assertions and validate application behaviour.
- Identify HTML elements using advanced locators.

Today, we will address a real-world software engineering problem.

**What happens when our application has 100 pages and 500 test cases?**

Should we write all browser interaction code inside individual test functions?

No. We need a reusable design.

## **1. Classroom story – A software company's testing team**

Imagine Transflower Retail Store has these modules:

- Customer Registration
- Customer Login
- Product Catalogue
- Shopping Cart
- Checkout
- Payment
- Order Management
- Customer Dashboard

Suppose every test needs to interact with the Login page.

Without a reusable design, students might write this code repeatedly:

```
page.get_by_label("Username").fill("customer1")page.get_by_label("Password").fill("Password@123")page.get_by_role(    "button",    name="Login").click()
```

Imagine the Login page changes its Username field to Email Address.

How many test files must we modify?

Potentially dozens.

**Mentor:** "Can we create one Python class responsible for Login page operations?"

**Student:** "Yes, Sir. We can create a LoginPage class."

**Mentor:** "Exactly! This is the starting point of Page Object Model."

## **2. What is Page Object Model?**

Page Object Model (POM) is a design pattern used in test automation.

It represents each application page as a class.

The class contains:

- Locators representing page elements.
- Methods representing user interactions.
- Reusable page-specific behaviour.

**Page Object Model architecture**

**Test Cases**

`test_login.py`, `test_cart.py`, `test_checkout.py`

Call page methods

**Page Objects**

`LoginPage`, `ProductPage`, `CartPage`

Use locators and browser actions

**Playwright Browser API**

Browser → Context → Page → DOM

The important separation is:

- Test classes/functions describe what should be tested.
- Page objects describe how to interact with the application.

## **3. Create our project structure**

Let's create a reusable automation framework for Transflower Retail Store.

```
TransflowerRetailQA/
│
├── pages/
│   ├── __init__.py
│   ├── login_page.py
│   ├── dashboard_page.py
│   ├── product_page.py
│   └── cart_page.py
│
├── tests/
│   ├── test_login.py
│   ├── test_products.py
│   └── test_cart.py
│
├── test_data/
│   └── users.py
│
├── reports/
│
├── screenshots/
│
├── conftest.py
├── pytest.ini
└── requirements.txt
```

Each folder has a responsibility.

| Folder/file    | Responsibility                |
| -------------- | ----------------------------- |
| `pages/`       | Page interaction classes      |
| `tests/`       | Test scenarios and assertions |
| `test_data/`   | Reusable test data            |
| `conftest.py`  | Pytest fixtures               |
| `reports/`     | Test reports                  |
| `screenshots/` | Failure evidence              |

## **4. Create LoginPage class**

Create `pages/login_page.py`.

```
from playwright.sync_api import Page, expectclass LoginPage:    def __init__(self, page: Page):        self.page = page        self.username = page.get_by_label("Username")        self.password = page.get_by_label("Password")        self.login_button = page.get_by_role(            "button",            name="Login"        )        self.error_message = page.get_by_test_id(            "login-error"        )    def navigate(self):        self.page.goto(            "http://localhost:5000/Account/Login"        )    def enter_username(self, username):        self.username.fill(username)    def enter_password(self, password):        self.password.fill(password)    def click_login(self):        self.login_button.click()    def login(self, username, password):        self.enter_username(username)        self.enter_password(password)        self.click_login()    def verify_login_error(self, message):        expect(            self.error_message        ).to_have_text(message)
```

Observe the design.

The class encapsulates the interaction details of the Login page.

Instead of repeatedly locating elements in each test, we reuse methods.

## **5. Create DashboardPage class**

Create `pages/dashboard_page.py`.

```
from playwright.sync_api import Page, expectclass DashboardPage:    def __init__(self, page: Page):        self.page = page        self.heading = page.get_by_role(            "heading",            name="Dashboard"        )        self.welcome_message = page.get_by_test_id(            "welcome-message"        )    def verify_dashboard_loaded(self):        expect(            self.heading        ).to_be_visible()    def verify_welcome_message(self, message):        expect(            self.welcome_message        ).to_contain_text(message)
```

Our Dashboard page has its own responsibilities.

## **6. Write a test using Page Objects**

Create `tests/test_login.py`.

```
import refrom pages.login_page import LoginPagefrom pages.dashboard_page import DashboardPagedef test_valid_customer_login(page):    # Arrange    login_page = LoginPage(page)    dashboard_page = DashboardPage(page)    login_page.navigate()    # Act    login_page.login(        "customer1",        "Password@123"    )    # Assert    dashboard_page.verify_dashboard_loaded()
```

Compare this with our earlier test.

Previously, we wrote browser interaction code inside the test.

Now the test describes the customer journey:

```
Open Login
    |
Enter Credentials
    |
Click Login
    |
Verify Dashboard
```

The implementation details are hidden inside page objects.

**Mentor's observation:** Good design makes test cases easier to read, understand and maintain.

## **7. Understanding Pytest fixtures**

Now consider another problem.

Every test needs:

- Browser instance.
- Browser context.
- Page instance.
- Sometimes authentication or test data.

Should every test create and destroy these objects manually?

No. Pytest provides fixtures.

A fixture prepares resources before a test and can clean them up afterward.

### **Basic fixture**

Create `conftest.py`.

```
import pytest@pytest.fixturedef customer_name():    return "customer1"
```

Use it inside a test:

```
def test_customer_name(customer_name):    assert customer_name == "customer1"
```

Pytest automatically injects the fixture based on its name.

### **Playwright fixtures**

Since we installed `pytest-playwright`, we already have useful built-in fixtures:

| Fixture        | Responsibility           |
| -------------- | ------------------------ |
| `page`         | Browser tab/page         |
| `context`      | Isolated browser session |
| `browser`      | Browser instance         |
| `browser_name` | Selected browser name    |

Example:

```
def test_homepage(page):    page.goto("https://example.com")    assert page.title() == "Example Domain"
```

We don't need to manually launch the browser for this test.

## **8. Create reusable test-data fixtures**

Suppose we need multiple customer accounts.

Create `test_data/users.py`.

```
VALID_CUSTOMER = {    "username": "customer1",    "password": "Password@123"}INVALID_CUSTOMER = {    "username": "unknown",    "password": "WrongPassword"}
```

Create a fixture in `conftest.py`:

```
import pytestfrom test_data.users import VALID_CUSTOMER@pytest.fixturedef valid_customer():    return VALID_CUSTOMER.copy()
```

Use it:

```
from pages.login_page import LoginPagefrom pages.dashboard_page import DashboardPagedef test_valid_login(page, valid_customer):    login = LoginPage(page)    dashboard = DashboardPage(page)    login.navigate()    login.login(        valid_customer["username"],        valid_customer["password"]    )    dashboard.verify_dashboard_loaded()
```

Now the test data is separated from the test logic.

For real environments, do not commit actual passwords or production credentials to source control. Use environment variables or a secure secret store.

## **9. Create a fixture for application URL**

Hardcoding application URLs in multiple page objects creates maintenance problems.

Let's centralize configuration.

`conftest.py`:

```
import osimport pytest@pytest.fixture(scope="session")def base_url():    return os.getenv(        "BASE_URL",        "http://localhost:5000"    )
```

Update `login_page.py`:

```
from playwright.sync_api import Page, expectclass LoginPage:    def __init__(self, page: Page, base_url: str):        self.page = page        self.base_url = base_url        self.username = page.get_by_label("Username")        self.password = page.get_by_label("Password")        self.login_button = page.get_by_role(            "button",            name="Login"        )    def navigate(self):        self.page.goto(            f"{self.base_url}/Account/Login"        )    def login(self, username, password):        self.username.fill(username)        self.password.fill(password)        self.login_button.click()
```

Update the test:

```
from pages.login_page import LoginPagedef test_login(page, base_url, valid_customer):    login = LoginPage(page, base_url)    login.navigate()    login.login(        valid_customer["username"],        valid_customer["password"]    )
```

This makes the test suite easier to run against different environments.

For example:

```
$env:BASE_URL="https://staging.example.com"
pytest
```

## **10. Test configuration using pytest.ini**

Create `pytest.ini`.

```
[pytest]

testpaths = tests

python_files = test_*.py

python_functions = test_*

addopts = -v --tb=short

markers =
    smoke: Critical application tests
    regression: Full regression tests
    login: Login-related tests
    cart: Shopping cart tests
```

Now classify test cases.

```
import pytest@pytest.mark.smoke@pytest.mark.logindef test_valid_customer_login(page, base_url):    ...
```

Execute only smoke tests:

```
pytest -m smoke
```

Execute login tests:

```
pytest -m login
```

This is useful when the test suite becomes large.

## **11. Add screenshot evidence**

When a test fails, a screenshot can help the QA engineer understand the problem.

Create a custom fixture in `conftest.py`.

```
import pytestfrom pathlib import Path@pytest.fixture(autouse=True)def capture_failure_screenshot(request, page):    yield    if request.node.rep_call and request.node.rep_call.failed:        Path("screenshots").mkdir(            parents=True,            exist_ok=True        )        page.screenshot(            path=f"screenshots/{request.node.name}.png",            full_page=True        )@pytest.hookimpl(hookwrapper=True)def pytest_runtest_makereport(item, call):    outcome = yield    report = outcome.get_result()    setattr(item, f"rep_{report.when}", report)
```

The hook stores the test report on the test item. The fixture captures a screenshot after a failed test call.

For this example, the `page` fixture must be available, as it is when `pytest-playwright` is installed.

## **12. Understanding the architecture**

Let's bring all these concepts together.

## **Transflower Retail QA Framework**

**Test Layer**

`test_login.py` · `test_cart.py` · `test_products.py`

**Page Object Layer**

`LoginPage` · `ProductPage` · `CartPage`

**Fixture Layer**

Browser, Page, URL, Test Data

**Configuration**

pytest.ini, Environment

**Playwright + Browser**

Chromium / Firefox / WebKit

This is a simple layered test architecture.

It separates responsibilities and makes the framework easier to extend.

## **13. Practical Lab – Build a reusable Retail QA framework**

[Ultimate Ecommerce Website Design Guide 2026](https://images.openai.com/static-rsc-4/S60Y6Q2aW-1sqz8w6JdAXT4mlZZLbA9L1Iqr90z9QXSJ5lTdmXQeeJSHp60BCWeTXK4Cn8YlRi7XJylsoZvBsanhx_-LAoLRiUKjTjvye4Rw0PBRDBaTsfgQ7LJQFsSuGgaPVQ1f4dHMwphXBEzT0zCbzGhdg3ocYOJV5vbJNSQ?purpose=inline)

[Checkout Payment Page :: Behance](https://images.openai.com/static-rsc-4/2rYV5c7ohVbPIOejdl1sGGQUg5JdaI7ykmKMnf6-ay4rqoPsjYMVQeLf1Mv-GbcCFW5n5IljmrJ_gndOasVGVA6liCE4IErxMVd_vJDc8DiC-11k_AEc1tbyHpY9JxrWTiIhyiZOOgWLTlMgV0Sd2fZiwq_CU4zqkJvw31n0Sws?purpose=inline)

[Liberty London · James Finch](https://images.openai.com/static-rsc-4/6wHz7Wdv-n3c2xJxL7x0dOHn7Jn9fzB54GyOpSE58ZA9wRvIY5A2tQqcu2YDf_w3GUBxS3UJDSztucJ-DXmaw2QE7-9m0dpMaL8WXBDJUKgGlre2dqXN3VQN-LHXeVTsgX01-05-YNxEw1ibVcDFoHhaBuw0qX5L2pkaKZ7KV1U?purpose=inline)

9

**Business problem**

Transflower Retail Store wants an automated regression suite for customer journeys.

Students must develop the following page objects:

| Page object     | Methods                                                  |
| --------------- | -------------------------------------------------------- |
| `LoginPage`     | `navigate()`, `login()`, `verify_error()`                |
| `DashboardPage` | `verify_loaded()`, `verify_welcome()`                    |
| `ProductPage`   | `search_product()`, `select_category()`, `add_to_cart()` |
| `CartPage`      | `verify_cart_count()`, `remove_product()`                |
| `CheckoutPage`  | `enter_address()`, `select_payment()`, `place_order()`   |

### **Student implementation challenge**

Build these tests:

1. Customer can log in.
2. Customer can search for a laptop.
3. Customer can add a laptop to cart.
4. Customer can remove a product from cart.
5. Customer can access checkout.
6. Customer cannot access the Dashboard without login.

The goal is not to create six isolated scripts. The goal is to create a reusable automation framework.

## **14. Day 5 assessment**

**Knowledge check**

Complete all four questions

0/4

**1. What is the main purpose of Page Object Model?**

To store database records

To separate page interactions from test scenarios

To replace Playwright



**2. What is the responsibility of conftest.py?**

Define reusable Pytest fixtures and hooks

Store HTML pages

Compile Python code



**3. Which fixture represents a browser tab?**

browser

context

page



**4. How do you run only tests marked smoke?**

pytest -m smoke

pytest --smoke

python smoke.py



Submit answers

## **15. Day 5 homework**

Build a mini automation framework for the Transflower Retail Store.

**Mandatory deliverables:**

- Project folder structure.
- At least three Page Object classes.
- At least five automated test cases.
- Reusable Pytest fixtures.
- Centralized environment configuration.
- Test markers.
- Failure screenshot mechanism.
- README explaining how to execute the tests.

### **Mentor review criteria**

| Assessment area                | Weight |
| ------------------------------ | ------ |
| Test scenario quality          | 20%    |
| Page Object design             | 25%    |
| Locator reliability            | 15%    |
| Fixture and data reuse         | 15%    |
| Assertions and synchronization | 15%    |
| Documentation                  | 10%    |

## **16. Mentor's closing thought**

> A beginner writes automation scripts. An engineer designs an automation framework.

Think about the difference:

- Repeated code becomes reusable methods.
- Repeated setup becomes fixtures.
- Page-specific behaviour becomes Page Objects.
- Test data becomes configurable.
- Test execution becomes organized through markers.

This is software engineering applied to software testing.

## **Learning journey – Day 1 to Day 5**

1. Browser Automation Fundamentals
2. Python + Pytest + Playwright Setup
3. Assertions and Synchronization
4. Advanced Locators and Dynamic Elements
5. **Page Object Model and Framework Design**

   Completed today

**Next lesson: Day 6 – API Testing with Playwright, Network Interception, Authentication and End-to-End Testing.**

We will connect browser automation with backend APIs and understand how a QA engineer tests the complete application rather than just its user interface.