# **Day 7 – Test Execution, Debugging, Reporting and CI/CD Integration**

## **Python + Pytest + Playwright | Transflower TAP QA Automation**

Professional project day

**Today's mission:** Take the automation framework developed over the last six days and make it ready for professional software development workflows.

So far, we have learned to:

- Automate browser interactions.
- Write test cases using Python and Pytest.
- Use assertions and synchronization.
- Work with dynamic web elements.
- Design reusable Page Objects and fixtures.
- Test APIs, network requests and complete customer journeys.

But there is one more important question.

**How does a QA team execute hundreds of tests, identify failures, generate reports and automatically run tests whenever developers commit new code?**

Today, we will explore that engineering workflow.

## **1. Classroom story – A software release day**

Imagine the Transflower Retail Store development team has completed a new checkout feature.

The team has:

- 5 developers.
- 2 QA automation engineers.
- 1 DevOps engineer.
- 1 product owner.

The developers have committed new code.

Before releasing the application, the team must answer:

1. Does the login module still work?
2. Does product search work?
3. Does the shopping cart calculate the correct total?
4. Does checkout create an order?
5. Does the application work in different browsers?
6. Did the latest changes break existing features?

The QA team must execute the automation suite and provide evidence.

**Mentor:** "Is running `pytest` manually once enough for a professional application?"

**Student:** "No, Sir. We need repeatable execution, reports and automated testing."

Exactly!

## **2. Understanding the test execution lifecycle**

## **Professional QA execution lifecycle**

1. Developer commits code to Git
2. CI pipeline starts
3. Python environment is prepared
4. Playwright browsers are installed
5. Pytest executes test cases
6. Failures and screenshots are collected
7. HTML / JUnit reports are generated
8. Team reviews results and decides release readiness

This process is commonly integrated into Continuous Integration (CI).

## **3. Understand test execution commands**

Let's start with basic execution.

```
# Execute all tests
pytest

# Execute a particular file
pytest tests/test_login.py

# Execute a particular test
pytest tests/test_login.py::test_valid_customer_login

# Display detailed execution output
pytest -v

# Stop after first failure
pytest -x

# Execute failed tests again
pytest --lf

# Execute tests with visible browser
pytest --headed
```

### **Execute tests across browsers**

Playwright supports Chromium, Firefox and WebKit.

```
pytest --browser chromium

pytest --browser firefox

pytest --browser webkit
```

To run against all three:

```
pytest \
  --browser chromium \
  --browser firefox \
  --browser webkit
```

On Windows CMD, the same command can be written on one line.

Why do we need cross-browser testing?

Because customers may use different browsers, and application behaviour can vary across browser engines.

[Google Chrome: veja a nova interface de download do navegador | Internet](https://images.openai.com/static-rsc-4/-RSj7rUq0y0bG8ZwjOzBLSNi7BqVLWN8xFW80qo4qgXxlFQ5lct5kVVHI8szIbM9oFIybcrx24jzlpZwia-P7vMN1e56ELuSPI8gZQJYAv29v8lIgUVsctMTDl9-RmiGHMID0aR-2s1zRz8hDyOK2ocFxgJWdLmsHD06RTkalg8?purpose=inline)

**Chromium**

[File:Firefox logo, 2017.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/Q6m4oq8PORqNjQULp8P5YbEsscRfKzE8yJB4oM7PuZCpKbof2TSbZuXTExUPAz7IIebXYs_U7CRzvifhrBYnIR3js9l3TMSQV3lJM9COMvZEcDW8Xs02JhBJTFjVLY1M6vK2eRg6QJOiIcIKBS5q3dwBwNZKyjEvNHifBDRzJmk?purpose=inline)

**Firefox**

[Safari: alles over de webbrowser van Apple](https://images.openai.com/static-rsc-4/acXCIDWnjxoQU3EQD-Xn2Jbp3eJb2zxsFMoNc8YEvGomJCnw1LMejyvfCFMrTt0aoOaDoZrH2ngY6cyJlYvgtADYq8BY0EajKP1ZZuOKOJFZQrNcmLtX2hd8yXKyVPf0ywPQbqPiOysKX027TtWIK2zR69QaeOtfhKpkNvCxvtA?purpose=inline)

**WebKit**

Note: Playwright's WebKit engine is not identical to testing every installed version of Safari on every Apple device.

## **4. Debugging failed tests**

Suppose a test fails.

```
FAILED tests/test_login.py::test_valid_customer_login

AssertionError:
Expected URL to contain Dashboard

Actual URL:
http://localhost:5000/Account/Login
```

What should a QA engineer do?

Don't immediately change the test.

Investigate the failure.

Possible reasons:

- Incorrect test credentials.
- Login API returned an error.
- Locator points to the wrong field.
- Backend service is unavailable.
- Application validation has changed.
- The test environment is not configured correctly.

### **A. Use Playwright Inspector**

Run:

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

Playwright Inspector helps inspect locators, pause execution and step through actions.

### **B. Use the Playwright trace viewer**

A trace can record:

- Browser actions.
- DOM snapshots.
- Screenshots.
- Network activity.
- Errors and console messages.

Execute:

```
pytest --tracing retain-on-failure
```

Open a saved trace:

```
playwright show-trace trace.zip
```

Trace options supported by the pytest plugin include `off`, `on`, `retain-on-failure` and `on-first-retry`.

### **C. Debug using Python**

```
def test_customer_login(page):    page.goto("http://localhost:5000/Account/Login")    page.pause()    page.get_by_label("Username").fill("customer1")    page.get_by_label("Password").fill("Password@123")    page.get_by_role(        "button",        name="Login"    ).click()
```

`page.pause()` pauses execution for interactive debugging when running with the Inspector.

## **5. Generate HTML test reports**

A QA engineer should not simply say:

"All tests passed."

The engineer should provide a test execution report.

Install the reporting package:

```
pip install pytest-html
```

Execute:

```
pytest --html=reports/test-report.html --self-contained-html
```

This generates an HTML report.

[pytest-htmlx · PyPI](https://images.openai.com/static-rsc-4/3vxFqFdP95M9cRvJNfTnPwaf5SaFOuc8QhdTsylahf376L6EJ5OU_LTvDIyJhDtQi0u7FVhPFQflWOStzZCNj2pkY1yT0XzKMui4913LfgjQZzDOi1Zm4bqTk9bLsiJugGpKLyE8XMkq0C9UrIzSeQWsuh8REh98JT4i0igfz3Y?purpose=inline)

[pypi.org](https://pypi.org/project/pytest-htmlx/?utm_source=chatgpt.com)

A typical report contains:

- Total tests.
- Passed tests.
- Failed tests.
- Skipped tests.
- Execution duration.
- Failure details.

### **Generate JUnit XML**

CI platforms commonly consume JUnit XML reports.

```
pytest --junitxml=reports/junit-results.xml
```

This creates machine-readable test results.

## **6. Organize test suites using Pytest markers**

Suppose our automation framework has 200 tests.

We don't always want to execute every test.

Some tests are critical. Others belong to a full regression suite.

In `pytest.ini`:

```
[pytest]

testpaths = tests

addopts = -v --tb=short

markers =
    smoke: Critical business workflows
    regression: Full regression tests
    api: API tests
    ui: Browser UI tests
    e2e: End-to-end tests
    slow: Long-running tests
```

Apply markers:

```
import pytest@pytest.mark.smoke@pytest.mark.uidef test_customer_login(page):    ...@pytest.mark.regression@pytest.mark.apidef test_product_api(api_request):    ...@pytest.mark.e2edef test_customer_purchase(page):    ...
```

Run specific groups:

```
pytest -m smoke

pytest -m api

pytest -m ui

pytest -m e2e

pytest -m "not slow"
```

This makes test execution manageable.

## **7. Parallel test execution**

Imagine we have 300 independent test cases.

Running them sequentially may take a long time.

Pytest supports parallel execution through the `pytest-xdist` plugin.

Install:

```
pip install pytest-xdist
```

Run tests using four workers:

```
pytest -n 4
```

Run using automatic worker allocation:

```
pytest -n auto
```

Conceptually:

**Parallel test execution**

**Pytest Test Suite – 100 Tests**

**Worker 1 – Tests 1–25**

**Worker 2 – Tests 26–50**

**Worker 3 – Tests 51–75**

**Worker 4 – Tests 76–100**

**Combined Test Results**

Important considerations:

- Tests should be independent.
- Each test should use isolated browser state.
- Avoid sharing mutable test data.
- Avoid multiple workers modifying the same customer cart or order.
- Configure database cleanup and unique test records.

Parallel execution can reduce duration, but it can also expose test-data conflicts.

## **8. Retry failed tests carefully**

Sometimes a test fails because of temporary infrastructure issues.

Pytest supports rerunning failed tests using the `pytest-rerunfailures` plugin.

Install:

```
pip install pytest-rerunfailures
```

Execute:

```
pytest --reruns 2 --reruns-delay 1
```

This retries failed tests twice, with a one-second delay.

**Mentor's warning:** A retry is not a solution to a defective test or an unstable application. Track flaky tests and investigate their root causes. Do not hide genuine failures by repeatedly retrying them.

## **9. CI/CD – Continuous Integration and Continuous Delivery**

Now let's connect our QA automation framework with a development pipeline.

What happens when a developer pushes code to GitHub?

A CI pipeline can automatically:

1. Download the latest source code.
2. Install Python dependencies.
3. Install Playwright browser binaries.
4. Start or connect to the test application.
5. Execute Pytest.
6. Generate reports.
7. Publish the reports as build artifacts.

## **CI pipeline architecture**

**Developer**

Git commit / Push

**GitHub Actions**

Workflow starts

**Test Environment**

Python + Pytest + Playwright

**Test Execution**

UI + API + E2E

**Pass**

Build can proceed

**Fail**

Investigate and fix

### **10. Create a GitHub Actions workflow**

Create this file in your repository:

```
.github/
    workflows/
        playwright-tests.yml
```

Example workflow:

```

name: Transflower Retail QA

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Install Playwright browsers
        run: |
          playwright install --with-deps chromium

      - name: Execute tests
        env:
          BASE_URL: ${{ secrets.BASE_URL }}
          TEST_USERNAME: ${{ secrets.TEST_USERNAME }}
          TEST_PASSWORD: ${{ secrets.TEST_PASSWORD }}
        run: |
          mkdir -p reports
          pytest \
            --browser chromium \
            --tracing retain-on-failure \
            --html=reports/test-report.html \
            --self-contained-html \
            --junitxml=reports/junit-results.xml

      - name: Upload test reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-test-reports
          path: reports/
          if-no-files-found: ignore

```

This is a starting workflow. It assumes the application is already deployed and reachable through `BASE_URL`. For a self-hosted application, add steps to build and start the backend and frontend before running the tests.

Configure `BASE_URL`, `TEST_USERNAME` and `TEST_PASSWORD` in the repository's GitHub Actions secrets. Do not commit real credentials to Git.

### **11. Create requirements.txt**

Our framework should declare its dependencies.

```
pytest
pytest-playwright
pytest-html
pytest-xdist
pytest-rerunfailures
```

Install them:

```
pip install -r requirements.txt
```

For a professional project, pin tested dependency versions in the committed requirements file so that local and CI environments use a reproducible setup.

## **12. Test evidence and defect reporting**

Suppose the checkout test fails.

A QA engineer should not simply send a message saying:

"Checkout is not working."

The engineer should provide reproducible evidence.

**Sample defect report**

**BUG-1042 – Checkout failure**

High priority

**Module:** Shopping Cart / Checkout

**Environment:** QA – Chromium

**Steps to reproduce:**

1. Login as a test customer.
2. Add a laptop to the cart.
3. Open checkout.
4. Submit a valid delivery address.
5. Click Place Order.

**Expected result:** Order should be created and confirmation displayed.

**Actual result:** Application displays an error message.

**Evidence:** Screenshot, Playwright trace, API response and execution log.

**Status:** Open

### **Defect lifecycle**

```
New
 |
 v
Assigned
 |
 v
In Progress
 |
 v
Fixed
 |
 v
Retesting
 |
 +---- Failed ----> Reopened
 |
 v
Verified
 |
 v
Closed
```

This is where automation evidence becomes valuable to the development team.

## **13. Final project – Transflower Retail QA Automation Framework**

Now let's combine everything learned during the seven days.

[BridgeIQ Technologies — US IT Staffing & Workforce Solutions](https://images.openai.com/static-rsc-4/uQYGdufPOQjqRd2ypvdiG7i-bMvoMCILVWvd_FHmmeUa4nlnkLvhDOLKDLAOqU9t_jn0TcxJ_uSb29E6WrrtUacLrC1HEoUT40w5YIp_5JsyDZAB6k9jxrJxaQ91VpT1KRwBBFDnmU2Oa6JhtD6iYDW0Mf6mV3t9WwDhzGkYuzI?purpose=inline)

[Execution Reports in KITAP | Zyrix Documentation](https://images.openai.com/static-rsc-4/bcXEwdf6TJZGu7tNs15itInVMlkIsMSryRoDfLk64ZoEsCw8yUmKMMQb4ch9gk-ebCbmvkQbJklj_9PnJpqgjjD_iHOEaSrk4nG1KUOafut8EwSq7w80nr1FVAh6T5B83UmTunFycCoW4b4JjXPle1J8HPGw8hNheIchWUwGDXg?purpose=inline)

[Best practices for CI/CD monitoring | Datadog](https://images.openai.com/static-rsc-4/CBKMJtPWFWVDInCWvTvICPRpsIjvtJ6P8Lu5usEUdWaLtXxtu4iIG1Bdbrh1wMq3aH4WqCfrNB1kbI4jTs721A9AhfslirFMZ-OVgQ1200n1hzAzFoD5mtiY1p-LnUMFQB1V08HL8P0TFQNwrrafw1AE2WkKSwgf8-YlHQNIvc4?purpose=inline)

10

**Business problem**

Transflower Retail Store is preparing for a production release.

The development team wants a reusable automated testing framework that validates the complete customer shopping experience.

### **Final project architecture**

```
TransflowerRetailQA/
│
├── pages/
│   ├── login_page.py
│   ├── dashboard_page.py
│   ├── product_page.py
│   ├── cart_page.py
│   └── checkout_page.py
│
├── tests/
│   ├── api/
│   │   ├── test_products_api.py
│   │   ├── test_orders_api.py
│   │   └── test_auth_api.py
│   │
│   ├── ui/
│   │   ├── test_login.py
│   │   ├── test_products.py
│   │   └── test_cart.py
│   │
│   └── e2e/
│       └── test_purchase_journey.py
│
├── test_data/
│   ├── users.py
│   └── products.py
│
├── reports/
├── screenshots/
│
├── .github/
│   └── workflows/
│       └── playwright-tests.yml
│
├── conftest.py
├── pytest.ini
├── requirements.txt
└── README.md
```

### **Final project requirements**

| Module            | Required automation                      |
| ----------------- | ---------------------------------------- |
| Authentication    | Registration, login, invalid credentials |
| Product catalogue | Search, filter, product details          |
| Shopping cart     | Add, remove, quantity, total             |
| Checkout          | Address, validation, order placement     |
| Order management  | Order creation and status                |
| API               | Positive and negative API testing        |
| Network           | Request interception and mocking         |
| Reporting         | HTML and JUnit reports                   |
| CI/CD             | Automated GitHub Actions workflow        |

### **Final assessment**

| Evaluation criterion                | Weight   |
| ----------------------------------- | -------- |
| Requirement analysis and test cases | 15%      |
| Python and Pytest skills            | 15%      |
| Playwright browser automation       | 20%      |
| Page Object Model                   | 15%      |
| API and E2E testing                 | 15%      |
| Debugging and reporting             | 10%      |
| CI/CD integration                   | 10%      |
| **Total**                           | **100%** |

## **14. Day 7 practical assignment**

Each student must independently:

1. Clone the Transflower Retail Store repository.
2. Understand the application modules.
3. Identify at least 15 test scenarios.
4. Implement reusable Page Objects.
5. Create API test cases.
6. Implement a customer purchase journey.
7. Generate an HTML report.
8. Configure GitHub Actions.
9. Demonstrate a successful pipeline execution.
10. Explain one failed test and its root cause.

**Final demonstration:** The student should be able to explain the business requirement, test design, automation implementation, test evidence and CI execution.

## **15. Classroom knowledge check**

**Day 7 assessment**

Four questions

0/4 answered

**1. Which command generates an HTML report using pytest-html?**

pytest --html=reports/report.html

pytest --browser=html

python report.py



**2. Which tool executes tests in parallel using multiple workers?**

pytest-xdist

pytest-html

pytest-playwright only



**3. What is the purpose of CI?**

Manually edit HTML

Automatically build and test code changes

Replace all QA engineers



**4. Why should a QA engineer attach a trace to a failure report?**

To change application passwords

To provide debugging evidence of browser actions and activity

To increase test count



Submit assessment

## **16. Seven-day learning journey – Summary**

## **Python + Pytest + Playwright**

1. **Day 1 – Browser Automation Fundamentals**

   Browser, DOM, HTML, CSS and browser interactions.
2. **Day 2 – Python Playwright Setup**

   Python, Pytest, Browser, Context, Page and Locator.
3. **Day 3 – Assertions and Synchronization**

   AAA, positive and negative testing, auto-waiting.
4. **Day 4 – Advanced Locators**

   Dynamic elements, DOM inspection, tables and forms.
5. **Day 5 – Automation Framework Design**

   POM, fixtures, test data and reusable architecture.
6. **Day 6 – API and E2E Testing**

   APIRequestContext, authentication, mocking and network interception.
7. **Day 7 – Professional QA Engineering**

   Debugging, reporting, parallel execution and CI/CD.

   Seven-day foundation completed

## **17. What should a TAP student be able to demonstrate now?**

By the end of this seven-day foundation, a student should be able to:

- Understand a business requirement.
- Identify application components and user journeys.
- Design positive and negative test cases.
- Automate browser interactions with Python Playwright.
- Write reusable test code using POM.
- Validate backend APIs.
- Mock network responses.
- Execute complete customer journeys.
- Debug failures using traces and screenshots.
- Generate test reports.
- Integrate tests into a CI pipeline.

## **Mentor's closing message**

> Manual testing teaches us to observe application behaviour. Automation teaches us to systematically verify that behaviour. Engineering teaches us to build a reliable system that performs this verification repeatedly.

Remember this progression:

**Understand the business → Design test cases → Automate interactions → Verify results → Investigate failures → Improve quality.**

The objective of TAP is not to produce students who simply know Playwright commands.

It is to develop engineers who can take responsibility for software quality.

**Suggested next module:** Advanced Playwright Engineering – Authentication state management, fixtures at different scopes, database validation, visual regression testing, accessibility testing, performance basics and enterprise-scale test architecture.