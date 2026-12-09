# **Day 6 – API Testing, Network Interception and End-to-End Testing**

## **Python + Pytest + Playwright | Transflower TAP QA Automation**

Full-stack testing day

**Today's mission:** Move beyond testing individual browser pages. Learn how to test the interaction between the frontend, backend APIs, authentication and database-driven application behaviour.

During the previous five days, we built a reusable browser automation framework using Python, Pytest and Playwright.

Today, we will investigate an important question:

**Can a customer see a successful order on the screen even when the backend has failed to create that order?**

This is why modern QA engineers must understand both UI testing and API testing.

## **1. Classroom story – A customer places an order**

Imagine a customer visiting Transflower Retail Store.

The customer:

1. Logs in.
2. Searches for a laptop.
3. Adds the laptop to the cart.
4. Proceeds to checkout.
5. Enters the delivery address.
6. Selects a payment method.
7. Clicks Place Order.

What happens behind the browser?

**An e-commerce order journey**

**React / Browser UI**

Customer clicks Place Order

**HTTP Request**

POST `/api/orders`

**ASP.NET Core / FastAPI Backend**

Validate customer, inventory and order data

**Database**

Save order and order items

**HTTP Response**

201 Created + order details

**Mentor:** "If the button works but the backend returns HTTP 500, is the customer journey successful?"

**Student:** "No, Sir. The API operation failed."

**Mentor:** "Correct. A good QA engineer verifies both the user interface and the backend contract."

## **2. What is API testing?**

An API (Application Programming Interface) allows two software components to communicate.

For example:

- React communicates with ASP.NET Core Web API.
- ASP.NET Core communicates with Inventory Service.
- Order Service communicates with Payment Service.
- Backend services communicate with databases.

Consider this API:

```
GET /api/products
```

Example response:

```
[
    {
        "id": 101,
        "name": "Laptop",
        "price": 55000
    },
    {
        "id": 102,
        "name": "Keyboard",
        "price": 1500
    }
]
```

An API tester verifies:

- HTTP status code.
- Response structure.
- Response values.
- Validation behaviour.
- Authentication and authorization.
- Error handling.
- Response time, where relevant.

## **3. Playwright API testing**

Playwright provides an API testing client through `APIRequestContext`.

We can use it to send HTTP requests without opening a browser.

For our Python environment:

```
pip install pytest-playwright
```

The Playwright Python package provides the API request context functionality.

Create `tests/test_products_api.py`.

```
from playwright.sync_api import Playwright, expectdef test_get_products(playwright: Playwright):    request = playwright.request.new_context(        base_url="http://localhost:5000"    )    response = request.get("/api/products")    assert response.status == 200    products = response.json()    assert isinstance(products, list)    assert len(products) > 0    request.dispose()
```

Here:

- `new_context()` creates an API request context.
- `get()` sends an HTTP GET request.
- `response.status` returns the status code.
- `response.json()` parses the response body.
- `dispose()` releases the request context.

A production-quality test should also ensure cleanup if an assertion fails. We will use fixtures for that shortly.

## **4. Understanding HTTP methods**

| HTTP method | Purpose            | Retail example      |
| ----------- | ------------------ | ------------------- |
| GET         | Read information   | Get products        |
| POST        | Create information | Create order        |
| PUT         | Replace resource   | Update product      |
| PATCH       | Partially update   | Change order status |
| DELETE      | Remove resource    | Delete cart item    |

Example API endpoints:

```
GET     /api/products
GET     /api/products/101

POST    /api/orders

PUT     /api/orders/501

PATCH   /api/orders/501/status

DELETE  /api/cart/items/101
```

The actual behaviour of each endpoint must follow the API contract.

## **5. API testing – Product catalogue**

Let's test the product API in detail.

```
from playwright.sync_api import Playwrightdef test_product_details(playwright: Playwright):    request = playwright.request.new_context(        base_url="http://localhost:5000"    )    response = request.get("/api/products/101")    assert response.status == 200    product = response.json()    assert product["id"] == 101    assert product["name"] == "Laptop"    assert product["price"] > 0    request.dispose()
```

This verifies both the HTTP response and business data.

**Mentor's question:** "Is checking HTTP 200 enough?"

**Student:** "No, Sir. The response might contain incorrect product information."

Exactly. Status code verification is only one part of API testing.

## **6. Create an order using POST**

Suppose our API accepts this JSON:

```
{
    "customerId": 10,
    "items": [
        {
            "productId": 101,
            "quantity": 1
        }
    ],
    "shippingAddress": "Pune"
}
```

Test the order creation API:

```
from playwright.sync_api import Playwrightdef test_create_order(playwright: Playwright):    request = playwright.request.new_context(        base_url="http://localhost:5000"    )    response = request.post(        "/api/orders",        data={            "customerId": 10,            "items": [                {                    "productId": 101,                    "quantity": 1                }            ],            "shippingAddress": "Pune"        }    )    assert response.status == 201    order = response.json()    assert order["id"] > 0    assert order["customerId"] == 10    request.dispose()
```

This is an example API contract. The endpoint, JSON field names and expected status must match the actual Transflower Retail Store backend.

**Important:** Creating orders changes server state. Use a dedicated test environment and unique test data. Avoid accidentally creating duplicate orders during repeated runs.

## **7. Create a reusable API testing fixture**

In Day 5, we learned that Pytest fixtures help us reuse browser setup.

We can apply the same principle to API testing.

Add this fixture to `conftest.py`:

```
import pytest@pytest.fixturedef api_request(playwright):    request = playwright.request.new_context(        base_url="http://localhost:5000",        extra_http_headers={            "Accept": "application/json"        }    )    yield request    request.dispose()
```

Now every API test can reuse `api_request`.

```
def test_get_products(api_request):    response = api_request.get("/api/products")    assert response.status == 200    products = response.json()    assert isinstance(products, list)
```

The fixture creates the request context before the test and disposes it afterward.

This is cleaner than creating a new API context inside every test function.

## **8. Negative API testing**

A good QA engineer also verifies how the backend responds to invalid requests.

Consider these scenarios:

| Test ID | Scenario                           | Expected result                                      |
| ------- | ---------------------------------- | ---------------------------------------------------- |
| API001  | Get existing product               | 200 OK                                               |
| API002  | Get nonexistent product            | 404 Not Found                                        |
| API003  | Create valid order                 | 201 Created                                          |
| API004  | Create order with invalid quantity | 400 Bad Request                                      |
| API005  | Access protected API without token | 401 Unauthorized                                     |
| API006  | Access another customer's order    | 403 Forbidden, or appropriate access-denied response |

Example:

```
def test_product_not_found(api_request):    response = api_request.get("/api/products/999999")    assert response.status == 404
```

Invalid order quantity:

```
def test_create_order_with_invalid_quantity(api_request):    response = api_request.post(        "/api/orders",        data={            "customerId": 10,            "items": [                {                    "productId": 101,                    "quantity": -5                }            ],            "shippingAddress": "Pune"        }    )    assert response.status == 400
```

The exact status code depends on your API contract. Some systems may use `422 Unprocessable Entity` for validation failures.

## **9. API authentication testing**

Most e-commerce APIs protect customer information using authentication.

For example, a customer logs in and receives an access token.

The token is then passed in the HTTP Authorization header.

**Token-based authentication**

Customer Login

Username + Password

Authentication API

Validate credentials

Access Token

JWT

Protected API

`GET /api/orders`

Example test using an existing test token:

```
def test_get_customer_orders(api_request):    token = "TEST_ACCESS_TOKEN"    response = api_request.get(        "/api/orders",        headers={            "Authorization": f"Bearer {token}"        }    )    assert response.status == 200
```

In an actual test suite, do not hardcode a real token. Obtain it through a login test flow or a dedicated authentication fixture, and store credentials securely.

Example authentication fixture:

```
import osimport pytest@pytest.fixturedef auth_token(playwright):    request = playwright.request.new_context(        base_url=os.getenv(            "BASE_URL",            "http://localhost:5000"        )    )    response = request.post(        "/api/auth/login",        data={            "username": os.environ["TEST_USERNAME"],            "password": os.environ["TEST_PASSWORD"]        }    )    assert response.status == 200    token = response.json()["accessToken"]    yield token    request.dispose()
```

Now use the token:

```
def test_authenticated_orders(playwright, auth_token):    request = playwright.request.new_context(        base_url="http://localhost:5000",        extra_http_headers={            "Authorization": f"Bearer {auth_token}"        }    )    response = request.get("/api/orders")    assert response.status == 200    request.dispose()
```

For a larger framework, wrap this authenticated request context in its own fixture too, so cleanup is guaranteed even when an assertion fails.

## **10. Network interception using Playwright**

Now let's understand a powerful feature.

What if we want to test how our frontend behaves when an API returns an error?

For example:

- Product API returns 500.
- Payment API returns 503.
- Search API returns an empty list.
- Inventory API returns insufficient stock.

We don't always need to make the real backend fail. Playwright can intercept network requests and provide controlled responses.

This is called **network interception** or **request mocking**.

**Normal API communication**

Browser

Real Backend API

**Intercepted API communication**

Browser

Playwright Route Handler

Mock Response

### **Example: Mock product API**

```
import jsonfrom playwright.sync_api import expectdef test_product_list_with_mock_data(page):    mock_products = [        {            "id": 101,            "name": "Laptop",            "price": 55000        },        {            "id": 102,            "name": "Keyboard",            "price": 1500        }    ]    page.route(        "**/api/products",        lambda route: route.fulfill(            status=200,            content_type="application/json",            body=json.dumps(mock_products)        )    )    page.goto("http://localhost:5000/Products")    expect(        page.get_by_text("Laptop", exact=True)    ).to_be_visible()    expect(
```

Here, the browser does not depend on the actual product API response. Playwright intercepts the matching request and returns our test data.

### **Example: Mock a server failure**

```
def test_product_api_failure(page):    page.route(        "**/api/products",        lambda route: route.fulfill(            status=500,            content_type="application/json",            body='{"message": "Internal Server Error"}'        )    )    page.goto("http://localhost:5000/Products")    expect(        page.get_by_text("Unable to load products")    ).to_be_visible()
```

This assumes the frontend displays that error message when the product API fails.

**Mentor's observation:** Mocking helps us test frontend behaviour under controlled conditions. It does not replace testing the real backend.

## **11. Wait for a specific API response**

Sometimes we want to verify that clicking a button actually triggered the correct API call.

Use `expect_response()`.

```
def test_search_api_call(page):    page.goto("http://localhost:5000/Products")    with page.expect_response(        lambda response:            "/api/products" in response.url            and response.request.method == "GET"    ) as response_info:        page.get_by_placeholder(            "Search products"        ).fill("Laptop")        page.get_by_role(            "button",            name="Search"        ).click()    response = response_info.value    assert response.status == 200
```

The `with` block is important: it begins waiting before the action that triggers the request.

This helps avoid missing a fast network response.

## **12. Combine UI and API testing – End-to-End testing**

Now we reach the most important part of today's lesson.

A customer doesn't think in terms of frontend APIs, backend services or databases.

The customer thinks in terms of a business journey:

"I want to purchase a laptop."

Our job is to verify that the complete journey works.

**End-to-End (E2E) testing** verifies a complete workflow across the application components involved.

## **Customer purchase journey**

1. Login – Customer authentication
2. Search – Product catalogue
3. Add to cart – Shopping Cart API
4. Checkout – Address and inventory validation
5. Place order – Order API
6. Verify order – Confirmation page and order details

### **Example: Verify order creation through UI and API**

Suppose the checkout page displays an order confirmation containing an order ID.

We can verify the backend record through the order API.

```
import refrom playwright.sync_api import expectdef test_customer_places_order(page, auth_token):    # Arrange    page.set_extra_http_headers({        "Authorization": f"Bearer {auth_token}"    })    page.goto("http://localhost:5000/Products")    # Act    laptop = page.locator(        ".product-card"    ).filter(has_text="Laptop")    laptop.get_by_role(        "button",        name="Add to Cart"    ).click()    page.get_by_role(        "link",        name="Cart"    ).click()    page.get_by_role(        "button",        name="Checkout"    ).click()    page.get_by_label("Shipping Address").fill("Pune")    page.get_by_role(        "button",        name="Place Order"    ).click()    # Assert UI    expect(        page.get_by_text("Order placed successfully")    ).to_be_visible()    order_id = page.get_by_test_id(        "order-id"    ).inner_text()    assert order_id.strip() != ""
```

This first test verifies the customer-facing workflow.

Now verify the order using an API request.

```
def test_verify_created_order(api_request, auth_token, order_id):    response = api_request.get(        f"/api/orders/{order_id}",        headers={            "Authorization": f"Bearer {auth_token}"        }    )    assert response.status == 200    order = response.json()    assert order["id"] == int(order_id)    assert order["status"] in [        "Pending",        "Confirmed"    ]
```

These are two illustrative tests. To make them a true connected E2E scenario, pass the actual order ID created by the UI test into the API verification step, or combine both operations in one test. Avoid depending on execution order between independent tests.

## **13. Testing pyramid – Where does Playwright fit?**

A modern QA engineer should understand that different types of tests serve different purposes.

## **Software testing pyramid**

**E2E Tests**

Few · Complete workflows

**API / Integration Tests**

More · Service interactions

**Unit Tests**

Many · Individual components

| Test type           | Example                                           |
| ------------------- | ------------------------------------------------- |
| Unit testing        | Calculate order total                             |
| API testing         | Create order through REST API                     |
| Integration testing | Order service communicates with Inventory service |
| E2E testing         | Customer logs in and places an order              |

A good automation strategy uses all these levels.

Playwright can support browser E2E testing and API testing. It does not replace unit testing tools or dedicated performance and security testing tools.

## **14. Practical TAP Lab – Retail Store API and UI Testing**

[Shopping Cart UI Design - Day 58 of DailyUI by Pratham Singh on Dribbble](https://images.openai.com/static-rsc-4/xg94fg5_isNTu0fb-1j7i8eDCkndGBMB1XdO4joIVD0kM-jjbIUDlMDY9ghLO5QAla5--KIUWgz4OtEixMA8sR87qYGUn3UHQ4cuqaHvv1y6LYYORyxxvsCBSMrI_1B8MO4Re0DVKnShEAs8rDYnDfy8rJXA5vO1v38R_HPrjPY?purpose=inline)

[Order Summary | Order Success Page by Raghib Hussain on Dribbble](https://images.openai.com/static-rsc-4/eBX5BDpKo4AKhinFhSvTXcyasdss0B7nuYHvMWu0NTKIWF_rnfgK6PXQtChe4jbn5PS6B5yeG5B8zZUix10cb3ECY8qwgffNKVvrRXlrbO8nTm8pLfH_YTQLvRqMppbgNWDALuUCYIEWUBjOzTLAL6LU5-BPvvDhHt-2tXAbrY4?purpose=inline)

[Order Management Dashboard by Sahariar Sajib on Dribbble](https://images.openai.com/static-rsc-4/cdjXNXXWbEF_8dKiuKcqwHg29_zjx0qoOSfg9F8y3LwDHJJPaXFJ9CU4_VyopSKD_iW5NhowCVFwAw1Q52eVRfHtci3wpnIjAefBox5gNVynth2osHeoM7vLhEcNvjR7Sz8uzDgIQbftClc-vT_7V0ICX90WjlFzuwWGbE6If5E?purpose=inline)

11

**Business problem**

The Transflower Retail Store development team has released a new checkout feature.

The QA team must verify that:

1. Product information is available through the API.
2. Customer authentication works.
3. Invalid orders are rejected.
4. Valid orders are created.
5. The order confirmation is displayed.
6. The created order can be retrieved through the API.
7. Backend failures are handled gracefully by the frontend.

### **Student test-case specification**

| Test ID | Scenario                           | Testing type |
| ------- | ---------------------------------- | ------------ |
| ECOM001 | Retrieve product catalogue         | API          |
| ECOM002 | Retrieve nonexistent product       | API          |
| ECOM003 | Create order with valid data       | API          |
| ECOM004 | Create order with invalid quantity | API          |
| ECOM005 | Access orders without token        | API          |
| ECOM006 | Mock product API failure           | UI + Network |
| ECOM007 | Search product and verify results  | UI + API     |
| ECOM008 | Complete customer purchase         | E2E          |
| ECOM009 | Verify created order details       | API          |

### **Suggested framework structure**

```
TransflowerRetailQA/
│
├── pages/
│   ├── login_page.py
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
│   │   └── test_products.py
│   │
│   └── e2e/
│       └── test_purchase_journey.py
│
├── test_data/
│   ├── users.py
│   └── orders.py
│
├── conftest.py
├── pytest.ini
└── requirements.txt
```

## **15. Important QA engineering considerations**

Before running these tests in a shared environment, discuss the following with students.

**1. Test data isolation**

Do not allow multiple test executions to accidentally modify the same customer order or cart.

**2. Authentication**

Use dedicated test accounts and secure credentials. Verify both authenticated and unauthenticated API access.

**3. Idempotency**

Repeatedly executing an order-creation test may create multiple orders. Use unique test data and clean up where appropriate.

**4. Mocking versus real services**

Mocked responses test frontend behaviour. Real API tests verify backend behaviour. Both are valuable, but they answer different questions.

**5. Avoid test dependencies**

One test should not silently depend on another test having run first. Create its own prerequisites or use explicit fixtures and controlled test data.

## **16. Day 6 classroom assessment**

**Test your understanding**

Answer all four questions

0/4 answered

**1. Which Playwright API supports sending HTTP requests without opening a browser page?**

APIRequestContext

Locator

BrowserContext only



**2. What is the purpose of network interception?**

To change Python code

To intercept and control browser network requests

To install browsers



**3. Which HTTP status commonly represents successful resource creation?**

200

201

500



**4. What does an E2E test verify?**

Only a Python function

Only a database table

A complete application workflow



Submit answers

## **17. Day 6 homework**

Build a complete API and UI testing suite for Transflower Retail Store.

**Mandatory deliverables:**

- Three product API tests.
- Three order API tests.
- Two authentication API tests.
- One network interception test.
- One complete customer purchase journey.
- API response validation.
- Screenshots of UI failures.
- Test execution report.

**Mentor review criteria**

| Assessment area           | Weight |
| ------------------------- | ------ |
| API test quality          | 20%    |
| Authentication validation | 15%    |
| Network interception      | 15%    |
| E2E business journey      | 25%    |
| Assertions and test data  | 15%    |
| Documentation             | 10%    |

## **18. Day 1 to Day 6 learning journey**

## **TAP Browser Automation Roadmap**

1. Browser Automation Fundamentals
2. Python + Pytest + Playwright Setup
3. Assertions and Synchronization
4. Advanced Locators and Dynamic Elements
5. Page Object Model and Framework Design
6. **API Testing, Network Interception and E2E Testing**

   Completed today

## **Mentor's closing thought**

> A customer sees one application. An automation engineer sees multiple interacting components.

When a customer places an order, the browser, APIs, authentication system, business services and database must work together.

Our responsibility is to verify that the complete business promise is fulfilled.

**Next lesson: Day 7 – Test Execution, Debugging, CI/CD Integration, HTML Reports and Building a Professional QA Automation Project.**

We will take the framework developed over the last six days and turn it into a project that a student can demonstrate during an industry interview.