# **TAP – Day 2: Playwright Fundamentals using Python + Pytest**

*Transflower Mentor Classroom | Browser Automation with Python*

Day 2 – Practical Coding

Python + Pytest + Playwright


Yesterday, we explored browser automation fundamentals:

- Browser architecture.
- HTML elements.
- DOM.
- CSS selectors.
- Browser interactions.

In the previous lesson, we used TypeScript and Playwright.

Today, we will implement the same concepts using **Python, Pytest and Playwright**.

Our objective is to help students understand that browser automation is not dependent on a particular programming language. The automation concepts remain similar; only the programming syntax changes.

## **1. Technology stack**

[GitHub - thevkrant/morse_code: Morse code is a method of transmitting text information as a series of on-off tones lights or clicks that can be directly understood by a skilled listener or observer without special equipment. It is named for Samuel F. B. Morse. Every character in the English language is substituted by a series of dots and dashes or something just singular dot or dash. · GitHub](https://images.openai.com/static-rsc-4/urfnHK6zfHhc4B3R1e0oqA7y8Vz4MVLbH4OkbEzp4ebiLf4GTPEzcrMq0g_u9dOKD9WtiCsX1xicbi1zCOCmsU7j0U2CpN8O76md71nd7cu1RcWbDdn6SDRiXMKinT5IfvrkoqB5kmNDq66qlVhyACf4H_8owV3q1znxDE3C7JE?purpose=inline)

**Python**

Programming language used to write automation scripts.

[Python official website](https://www.python.org/?utm_source=chatgpt.com)

[File:Pytest logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/HAbymyVnhv5o_ebIXc4fnTb7BKnDLOAg3IrHBMGLugeZsZ_DD95aCJk4cpoukhHgjWexEl-IOVbGA5l3qKyXdAj0qMQXNlCzY74ZBmVs5WPSVuHPR36dWmFW_-eW8gEefy3f3SVBx_uRc8c7yqGtSO9oWud3HFuw-W6-Eoy29bk?purpose=inline)

**Pytest**

Testing framework used to organize and execute test cases.

[Pytest documentation](https://docs.pytest.org/?utm_source=chatgpt.com)

[Playwright Python 1 | Mengenal Playwright dan installasinya](https://images.openai.com/static-rsc-4/2BWitYT3CcKErguwz4qwvdno9jVFEQmaC48-73ZTnqDdsjSGu4BijfAQ0mwKU3k87JRX3RbP-j9lDgu5ZL_lLSSva8yOW89abBcbu-eAvt57QvkflVFEQOMpcdxgFpjLz2GJqlQyJ2GbMnNoq3mY9leXH0AYvdYKb47NWYqGbyA?purpose=inline)

**Playwright**

Browser automation library used to control web browsers.

[Playwright Python documentation](https://playwright.dev/python/?utm_source=chatgpt.com)

### **How do these technologies work together?**

```
        Python
           |
           v
         Pytest
           |
           v
       Playwright
           |
           v
        Browser
           |
           v
      Web Application
           |
           v
       Test Results
```

Understand the responsibilities:

| Technology | Responsibility                  |
| ---------- | ------------------------------- |
| Python     | Write automation code           |
| Pytest     | Discover and execute test cases |
| Playwright | Control browser                 |
| Chromium   | Render web application          |
| Assertions | Verify expected behavior        |

**Mentor's analogy**

Think of a software company:

- Python is the language spoken by the engineer.
- Pytest is the test manager.
- Playwright is the operator controlling the browser.
- Browser is the actual working environment.

## **2. Python environment setup**

Let's prepare our development environment.

### **Step 1: Verify Python installation**

Open Windows Command Prompt or VS Code terminal.

```
python --version
```

Check pip:

```
pip --version
```

If Python is not installed, download it from:

[Download Python](https://www.python.org/downloads/?utm_source=chatgpt.com)

### **Step 2: Create project directory**

```
mkdir TransflowerPlaywrightPython

cd TransflowerPlaywrightPython
```

### **Step 3: Create virtual environment**

A virtual environment isolates project dependencies.

```
python -m venv venv
```

Activate it on Windows:

```
venv\Scripts\activate
```

### **Step 4: Install dependencies**

```
pip install pytest
```

Install Playwright:

```
pip install playwright
```

Install browser binaries:

```
playwright install
```

Alternatively, install only Chromium:

```
playwright install chromium
```

### **Step 5: Install Pytest Playwright plugin**

```
pip install pytest-playwright
```

This plugin provides convenient browser fixtures to Pytest.

### **Step 6: Verify installation**

```
pip show pytest
pip show playwright
pip show pytest-playwright
```

## **3. Understanding project structure**

Let's organize our automation project.

```
TransflowerPlaywrightPython/
│
├── venv/
│
├── tests/
│   ├── test_homepage.py
│   └── test_login.py
│
├── screenshots/
│
├── reports/
│
├── conftest.py
│
├── pytest.ini
│
└── requirements.txt
```

| File / Folder      | Responsibility         |
| ------------------ | ---------------------- |
| `tests/`           | Automation test cases  |
| `test_homepage.py` | Homepage tests         |
| `test_login.py`    | Login tests            |
| `conftest.py`      | Shared Pytest fixtures |
| `pytest.ini`       | Pytest configuration   |
| `requirements.txt` | Python dependencies    |
| `screenshots/`     | Test screenshots       |
| `reports/`         | Test reports           |

Create `requirements.txt`:

```
pytest
playwright
pytest-playwright
pytest-html
```

Install dependencies from this file:

```
pip install -r requirements.txt
```

## **4. Understanding Playwright architecture in Python**

The architecture remains the same as TypeScript.

```
          Pytest Test Runner
                  |
                  v
             Playwright
                  |
                  v
               Browser
                  |
                  v
           Browser Context
                  |
                  v
                Page
                  |
                  v
               Locator
                  |
                  v
             HTML Element
```

Let's understand these components.

### **A. Browser**

Represents a browser process.

```
from playwright.sync_api import sync_playwrightwith sync_playwright() as p:    browser = p.chromium.launch(        headless=False    )    browser.close()
```

Here:

- `sync_playwright()` initializes Playwright.
- `p.chromium` selects Chromium.
- `launch()` starts the browser.
- `headless=False` displays the browser window.
- `close()` closes the browser.

### **B. Browser Context**

A browser context represents an isolated browser session.

```
context = browser.new_context()
```

Think about two customers using an e-commerce application.

```
           Browser
              |
       +------+------+
       |             |
       v             v
  Context A      Context B
       |             |
       v             v
  Customer A    Customer B
```

Cookies and local storage are isolated between these contexts.

### **C. Page**

A page represents a browser tab.

```
page = context.new_page()
```

### **D. Locator**

A locator identifies an element in the DOM.

```
username = page.locator("#username")
```

The locator can be used to interact with the identified element.

### **Mentor's observation**

In real-world Pytest automation, we generally use the `page` fixture provided by `pytest-playwright`.

We don't need to manually create a browser, context and page for every test.

## **5. Your first Pytest + Playwright test**

Let's create our first test.

File: `tests/test_homepage.py`

```
def test_homepage(page):    # Step 1: Navigate to website    page.goto("https://example.com")    # Step 2: Verify page title    assert page.title() == "Example Domain"    # Step 3: Verify heading    heading = page.get_by_role(        "heading",        name="Example Domain"    )    assert heading.is_visible()
```

What is this `page`?

It is a fixture provided by the Pytest Playwright plugin.

The plugin manages the browser lifecycle and provides a fresh page for each test by default.

### **Execute the test**

```
pytest
```

Execute a specific file:

```
pytest tests/test_homepage.py
```

[Getting Started with Playwright Testing in Python | Better Stack Community](https://images.openai.com/static-rsc-4/St9pAziJnpMahnNOAN9ZrZ74yBRB8-ztuOC5ItNZCvbVdlT8FdEtktA7l7oYwQmlGRyz6qyr7nI0DSTuafF54yfXZG2gAuRgb9GjliOoEjdctk_G9Ll4-YQBP9uN87ck7zp55nQPZzTyuLqYAcryQjy22Ht5LmMJt-4wDbktvdU?purpose=inline)

[betterstack.com](https://betterstack.com/community/guides/testing/playwright-python-intro/?utm_source=chatgpt.com)

### **Understand the test anatomy**

```
def test_customer_login(page):    # Arrange    # Prepare application    # Act    # Perform browser actions    # Assert    # Verify expected result
```

This is called the **AAA pattern**.

| Phase   | Meaning | Example           |
| ------- | ------- | ----------------- |
| Arrange | Prepare | Open login page   |
| Act     | Perform | Click Login       |
| Assert  | Verify  | Dashboard visible |

### **Python vs TypeScript comparison**

Let's compare the same operations.

| Operation    | TypeScript       | Python                            |
| ------------ | ---------------- | --------------------------------- |
| Define test  | `test()`         | `def test_...()`                  |
| Navigate     | `page.goto()`    | `page.goto()`                     |
| Find element | `page.locator()` | `page.locator()`                  |
| Enter text   | `fill()`         | `fill()`                          |
| Click        | `click()`        | `click()`                         |
| Verify       | `expect()`       | `assert` or Playwright `expect()` |

The browser automation concepts are almost identical.

## **6. Understanding Pytest Fixtures**

This is an important Python testing concept.

Consider:

```
def test_login(page):    page.goto("https://example.com")
```

We did not define `page` anywhere.

How does Python know about it?

Because Pytest uses a mechanism called **Fixtures**.

A fixture provides resources required by a test.

Examples:

- Browser instance.
- Browser context.
- Page.
- Database connection.
- Test data.

The `pytest-playwright` plugin provides browser-related fixtures.

### **Common Playwright fixtures**

| Fixture        | Purpose               |
| -------------- | --------------------- |
| `browser`      | Browser instance      |
| `context`      | Browser context       |
| `page`         | Browser tab           |
| `browser_name` | Selected browser name |

### **Example: Using page fixture**

```
def test_google_homepage(page):    page.goto("https://www.google.com")    print(page.title())
```

### **Example: Using context fixture**

```
def test_browser_session(context):    page = context.new_page()    page.goto("https://example.com")    assert page.title() == "Example Domain"
```

### **Example: Using browser fixture**

```
def test_multiple_pages(browser):    context = browser.new_context()    page1 = context.new_page()    page2 = context.new_page()    page1.goto("https://example.com")    page2.goto("https://playwright.dev")    assert page1.title() == "Example Domain"    assert "Playwright" in page2.title()    context.close()
```

Notice that one browser can have multiple isolated contexts, and each context can contain multiple pages.

## **7. Understanding Locators in Python**

Yesterday, we learned CSS selectors.

Today, we will use them in Python Playwright.

Consider the following login page.

```
<div id="loginForm">

    <label for="username">
        Username
    </label>

    <input
        id="username"
        type="text"
        placeholder="Enter username"
    />

    <label for="password">
        Password
    </label>

    <input
        id="password"
        type="password"
        placeholder="Enter password"
    />

    <button id="loginBtn">
        Login
    </button>

</div>
```

### **A. CSS ID selector**

```
username = page.locator("#username")password = page.locator("#password")login_button = page.locator("#loginBtn")
```

### **B. CSS class selector**

```
page.locator(".primary-button")
```

### **C. Element role**

```
login_button = page.get_by_role(    "button",    name="Login")
```

### **D. Label locator**

```
username = page.get_by_label("Username")password = page.get_by_label("Password")
```

### **E. Placeholder locator**

```
username = page.get_by_placeholder(    "Enter username")
```

### **F. Text locator**

```
page.get_by_text("Welcome")
```

### **Locator reference**

| Locator     | Example                                     |
| ----------- | ------------------------------------------- |
| CSS ID      | `page.locator("#username")`                 |
| CSS class   | `page.locator(".primary-button")`           |
| Role        | `page.get_by_role("button", name="Login")`  |
| Label       | `page.get_by_label("Username")`             |
| Placeholder | `page.get_by_placeholder("Enter username")` |
| Text        | `page.get_by_text("Welcome")`               |

**Mentor's advice:** Prefer role and label locators when they accurately describe the user-facing interface. CSS selectors are useful when suitable accessible locators are unavailable.

## **8. Browser Actions using Python Playwright**

Let's understand commonly used browser operations.

### **A. Navigate to website**

```
page.goto("https://example.com")
```

### **B. Enter text**

```
page.locator("#username").fill("ravi")
```

### **C. Click button**

```
page.locator("#loginBtn").click()
```

### **D. Clear input**

```
page.locator("#username").clear()
```

### **E. Select dropdown**

HTML:

```
<select id="country">
    <option value="india">India</option>
    <option value="usa">USA</option>
</select>
```

Python:

```
page.locator("#country").select_option("india")
```

### **F. Select checkbox**

HTML:

```
<input type="checkbox" id="terms" />
```

Python:

```
page.locator("#terms").check()
```

### **G. Take screenshot**

```
page.screenshot(    path="screenshots/homepage.png",    full_page=True)
```

### **H. Keyboard interaction**

```
page.locator("#username").press("Enter")
```

### **I. Read element text**

```
heading = page.locator("h1")print(heading.text_content())
```

### **J. Verify visibility**

```
assert page.locator("#loginBtn").is_visible()
```

These are the fundamental browser operations required for UI automation.

## **9. Hands-on Lab – Automate Customer Login**

Lab 02 – Individual Assignment

**Business requirement**

A registered customer should be able to log in to Transflower Retail Store.

**Test scenario:** Valid customer login.

**Precondition:** Customer account already exists.

**Test data:**

```
Username: customer1
Password: Password@123
```

### **Step 1: Create login test**

Create:

`tests/test_login.py`

```
from playwright.sync_api import expectdef test_customer_login(page):    # Arrange    page.goto(        "http://localhost:5000/Account/Login"    )    # Act    # Enter username    page.get_by_label("Username").fill(        "customer1"    )    # Enter password    page.get_by_label("Password").fill(        "Password@123"    )    # Click Login    page.get_by_role(        "button",        name="Login"    ).click()    # Assert    # Verify dashboard URL    expect(page).to_have_url(        lambda url: "Dashboard" in url    )    # Verify dashboard heading
```

The URL assertion above uses a predicate. Another commonly used approach is:

```
expect(page).to_have_url(    re.compile(r".*Dashboard.*"))
```

For this version, add:

```
import re
```

### **Step 2: Execute test**

```
pytest tests/test_login.py
```

### **Step 3: Run with visible browser**

```
pytest tests/test_login.py --headed
```

### **Step 4: Run in debug mode**

```
PWDEBUG=1 pytest tests/test_login.py
```

On Windows Command Prompt:

```
set PWDEBUG=1
pytest tests/test_login.py
```

### **Step 5: Generate HTML report**

Install:

```
pip install pytest-html
```

Execute:

```
pytest --html=reports/report.html --self-contained-html
```

[Automation Framework-PyTest. What is an automation framework? An… | by Hilal Koçak | Machine Learning Turkiye | Medium](https://images.openai.com/static-rsc-4/8dJBFGtGCoVpBzy60LgyWVMgJl6Wy9ZutFWjGjn0Ih3yiL2mIvoWsmjBTu2nlZZlRUl-e2u6J6nufvN4B-FnyF59S5L-daINiZWTUpA1BeqjYoFvMAa9KNp_dxa7J2ZoxTXokBA9R3DBLrpvgxzDqcvp950DKB17qTcvsE0NiIo?purpose=inline)

[medium.com](https://medium.com/machine-learning-t%C3%BCrkiye/automation-framework-pytest-872f3833ab84?utm_source=chatgpt.com)

Note: Create the reports directory before generating the report. The application must be running, and its HTML labels and selectors must match the test.

## **10. Understanding Auto-waiting and Assertions**

One of Playwright's important features is automatic waiting.

Consider this example:

```
page.locator("#loginBtn").click()
```

Playwright automatically checks relevant actionability conditions before clicking.

For example, the element must be visible, stable, enabled and able to receive events.

Compare this with an unnecessary fixed delay:

```
page.wait_for_timeout(5000)page.locator("#loginBtn").click()
```

Why wait five seconds when the button may be ready in half a second?

Prefer Playwright's built-in waiting behavior.

### **Assertions using Playwright**

```
from playwright.sync_api import expectexpect(page).to_have_title(    "Transflower Retail Store")expect(    page.locator("#loginBtn")).to_be_visible()expect(    page.locator("#username")).to_be_enabled()
```

Assertions are not merely comparisons. Playwright's web-first assertions automatically retry until the condition becomes true or the assertion timeout expires.

This is particularly useful for dynamic web applications.

## **11. Browser Configuration**

We can configure Pytest using `pytest.ini`.

Create:

`pytest.ini`

```
[pytest]

testpaths = tests

python_files = test_*.py

python_functions = test_*

addopts = -v
```

Now execute:

```
pytest
```

### **Run tests on different browsers**

Chromium:

```
pytest --browser chromium
```

Firefox:

```
pytest --browser firefox
```

WebKit:

```
pytest --browser webkit
```

All three:

```
pytest --browser chromium --browser firefox --browser webkit
```

Playwright uses its own browser binaries. Install the required browsers first:

```
playwright install
```

### **Headless vs Headed**

[Headless Browser Testing in Playwright | ArtifactGeeks](https://images.openai.com/static-rsc-4/abpiGN7dtSj4TEY0oKiPnjtyb0iA5fodlPwE4wFksyojjZplqfrCjqr2ExVzZ1ugyiiByrRlKz4BDpfQdgQ-MTZYM-t5NutQbXJcsuOHEwDEvYNbAOoXE_7TcuUvwwY-RLktYW7tiybmKgCZN_7PecIuDwV16FilsPTXvAW71TY?purpose=inline)

**Headless mode**

Browser executes without displaying a visible window.

[Challenges I Faced When Displaying Playwright\&#39;s Browser on WSL | Mamezou Developer Portal](https://images.openai.com/static-rsc-4/KmbHXyA1BVu6czLWj5B0aIORaIOanraQw8qHLJAu8WYOp6xKUf-HBrOR49Lti-xZT_v6vA1pwXE_ahX6VuLBkwh0ypdsz3xV5fPG9CN2UrzBN_7TLwjFhRKUCnSapIOmd_u1g-2JKivRLdWIHDCJJHGMbIg1IPeVNRSi6jdgL04?purpose=inline)

**Headed mode**

Browser window is visible during execution.

| Command           | Execution             |
| ----------------- | --------------------- |
| `pytest`          | Headless by default   |
| `pytest --headed` | Visible browser       |
| `pytest --debug`  | Interactive debugging |

## **12. Transflower QA Lab – Student Challenge**

Day 2 Practical Challenge

**Project: Transflower Retail Store – Python Automation**

[Source Code Golang E-Commerce Microservice & Nuxtjs 2025 - Backend Development | BuildWithAngga](https://images.openai.com/static-rsc-4/_F_5_QNodKmaMjlROj-YFzCuAFEhFX6-pcznF30hPkIL9sJZ8DlJ1BmMFtFRYflNsbFXhvZFI4Ds8E5wXBU5qfuXUSoSJHQGB6zRvaefYi71ISxyG9C-1sJ9je5TtecrZQzxc9777WCaR6MypzPP0SF9xg0yFI4-KNjqivu2MNY?purpose=inline)

[buildwithangga.com](https://buildwithangga.com/source-code/source-code-golang-e-commerce-microservice-nuxtjs-2025?utm_source=chatgpt.com)

**Objective:** Automate basic customer interactions using Python, Pytest and Playwright.

**Student tasks:**

- Install Python and Pytest.
- Install Playwright and Chromium.
- Create the project structure.
- Understand browser, context and page.
- Create a homepage test.
- Create a login test.
- Identify elements using locators.
- Enter username and password.
- Click the Login button.
- Verify Dashboard.
- Capture screenshots.
- Generate HTML test report.

**Expected deliverables:**

1. GitHub repository.
2. Python source code.
3. Test execution screenshots.
4. HTML test report.
5. Video demonstration.

## **13. Knowledge Assessment**

**Python Playwright Quiz**

0/6 answered

**1. Which library is used to control the browser?**

Pytest

Playwright

Pandas

Flask

**2. What is the purpose of Pytest fixtures?**

Style HTML

Provide reusable test resources

Create CSS selectors

Build databases

**3. Which method enters text into an input field?**

click()

fill()

goto()

close()

**4. Which command runs tests with a visible browser?**

pytest --headed

pytest --html

pip install

python --version

**5. Which assertion verifies element visibility?**

assert page.title()

expect(locator).to_be_visible()

page.goto()

page.close()

**6. Which file stores common Pytest fixtures?**

package.json

index.html

conftest.py

style.css

Submit assessment

## **14. Day 2 – Important takeaways**

Students should be able to explain this architecture without looking at their notes:

## **Python Browser Automation Architecture**

**Python**

Programming language

**Pytest**

Test runner and fixture management

**Playwright**

Browser automation library

**Browser / DOM**

Web application interaction

**Assertions and Reports**

Verify and communicate test results

### **Mentor's closing message**

A student who knows Python can write programs.

A student who understands Pytest can organize and execute tests.

A student who understands Playwright can automate browser interactions.

But an engineer who understands business requirements, test scenarios, application behavior and automation can build a complete quality engineering solution.

**Don't just automate clicks. Automate business scenarios.**

## **Next class – Day 3**

Upcoming lesson

# **Day 3 – Assertions, Test Design and Synchronization using Python Playwright**

Topics:

1. What is an assertion?
2. Pytest `assert` vs Playwright `expect`.
3. Positive and negative testing.
4. Auto-waiting and synchronization.
5. Dynamic web elements.
6. Login validation test cases.
7. Boundary-value testing.
8. Parameterized tests using `@pytest.mark.parametrize`.

**Practical assignment:** Automate valid login, invalid login, empty username, empty password and unauthorized dashboard access.

Reference: [Playwright Python introduction](https://playwright.dev/python/docs/intro?utm_source=chatgpt.com) · [Pytest integration](https://playwright.dev/python/docs/test-runners?utm_source=chatgpt.com)