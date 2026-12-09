# **TAP – Day 1: Browser Automation Fundamentals**

*Transflower Mentor Classroom | From Browser Basics to Automation Thinking*



Day 1 – Foundation Lab

QA Engineering



## **1. Today's learning objective**

Before learning Playwright commands, students must understand what happens inside a browser.

A QA engineer should not blindly write automation scripts. The engineer must understand:

- What is a browser?
- How does a browser communicate with a web server?
- What is HTML?
- What is DOM?
- What are HTML elements and attributes?
- How does CSS identify elements?
- How can a user interact with browser elements?
- How can these interactions be translated into automation instructions?

**Mentor's principle:**

Don't start with Playwright. Start by understanding the browser that Playwright controls.

## **2. What is a Browser?**

A browser is a software application used to access and interact with websites.

Examples:

[Google Chrome: veja a nova interface de download do navegador | Internet](https://images.openai.com/static-rsc-4/-RSj7rUq0y0bG8ZwjOzBLSNi7BqVLWN8xFW80qo4qgXxlFQ5lct5kVVHI8szIbM9oFIybcrx24jzlpZwia-P7vMN1e56ELuSPI8gZQJYAv29v8lIgUVsctMTDl9-RmiGHMID0aR-2s1zRz8hDyOK2ocFxgJWdLmsHD06RTkalg8?purpose=inline)

**Google Chrome**

[A look at Microsoft’s new Edge browser logo - Technology - Business Recorder](https://images.openai.com/static-rsc-4/iksytAdWmT2I5rqexluuOCwMFKkPNDeVe3g5ovtAnWkL2nJYF5PWY3UKY_a_TQKsgJu5GZbXtVxZ6SHo8KGhepXg4SrB3lglrYWdk0MdAWisziKuSrtgjbPAsR323whZlXhS5TU8cyeOUwZaGy3w12gQr3l-wLt0tkacBb6hqO8?purpose=inline)

**Microsoft Edge**

[File:Firefox logo, 2017.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/Q6m4oq8PORqNjQULp8P5YbEsscRfKzE8yJB4oM7PuZCpKbof2TSbZuXTExUPAz7IIebXYs_U7CRzvifhrBYnIR3js9l3TMSQV3lJM9COMvZEcDW8Xs02JhBJTFjVLY1M6vK2eRg6QJOiIcIKBS5q3dwBwNZKyjEvNHifBDRzJmk?purpose=inline)

**Mozilla Firefox**

When a user enters a URL:

```
https://www.transflower.in
```

The browser performs several activities:

1. Understands the URL.
2. Resolves the domain name using DNS.
3. Establishes a network connection.
4. Sends an HTTP request.
5. Receives the server response.
6. Processes HTML, CSS and JavaScript.
7. Constructs the page representation.
8. Displays the webpage.

### **Browser architecture**

[How Browser Rendering Works: A Step-by-Step Breakdown | by Weiwei | Medium](https://images.openai.com/static-rsc-4/pItxudKR0Fzszz3Ct8yBaNI9pMICNiphyokrkP-CrDQzcDBepSlX-b3-V1SFpX8lxu5Ee2GscRQf10sUXfrGtc2-lZir_t4KmOVMBnhyJkJ2XfcK7LmaVp8HdtXgkdjx2T-LqFd0QwhihRjALXvj2wkgV1ecwTuO8rJ0ujP3S64?purpose=inline)

[medium.com](https://medium.com/%40wutamy77/how-browser-rendering-works-a-step-by-step-breakdown-b74d5b9e0ee4?utm_source=chatgpt.com)

Think about a browser as a software execution environment.

| Component         | Responsibility                       |
| ----------------- | ------------------------------------ |
| Browser UI        | Address bar, tabs, navigation        |
| Browser engine    | Coordinates browser operations       |
| Rendering engine  | Displays webpage content             |
| JavaScript engine | Executes JavaScript                  |
| Network layer     | Communicates with web servers        |
| Developer Tools   | Helps inspect and debug applications |

**Classroom discussion**

Suppose a customer opens an e-commerce website.

Who displays the product list?

The browser renders the HTML and CSS, while JavaScript may fetch product data from APIs and dynamically update the page.

## **3. What happens when a browser opens a website?**

Let's take an example.

A customer wants to purchase a laptop from Transflower Retail Store.

The customer opens:

```
http://localhost:5000/products
```

The interaction looks like this:

[Programming Blog & Tutorials - Unwired Learning](https://images.openai.com/static-rsc-4/1OMNbwx0Ir6KP08hn5ti-4Oovn5lipeiueB7JbAofldX68SVzgEj4Vtb1UOTHgPdfJXZlhvXik6yqF20qaxw7o0C5HBHVwScAlaBm3gPI3JCQiftiAJRZ6IWJPoqqGrKBBx7UcREqal1u8qHubO_SUXrzAYGKfv8EEWCl_09kK0?purpose=inline)

[unwiredlearning.com](https://unwiredlearning.com/blog/html-basics-browsers-servers?utm_source=chatgpt.com)

```
       Customer
          |
          | Enters URL
          v
        Browser
          |
          | HTTP Request
          v
      Web Server
          |
          | Application Logic
          v
       Database
          |
          | Product Data
          v
      Web Server
          |
          | HTTP Response
          v
        Browser
          |
          v
     Product Catalogue
```

### **Mentor explains**

The browser is the customer's window into the application.

The server is responsible for processing business requests.

The database stores business information.

The browser automation framework controls the browser and observes what the customer sees.

This distinction is important when debugging test failures.

## **4. Understanding HTML – Building Blocks of a Webpage**

HTML stands for **HyperText Markup Language**.

It describes the structure and content of a webpage.

Imagine a house.

- HTML represents the structure: walls, doors, windows.
- CSS represents the appearance: colors, dimensions, decoration.
- JavaScript represents behavior: opening doors, switching lights, moving objects.

Similarly, a webpage uses HTML, CSS and JavaScript.

### **Example: Customer Login Page**

[Bootstrap Login Modal - Bootstrap 5 Example](https://images.openai.com/static-rsc-4/0J7OKpglQ3gKHfFNvEZ97ucs6Ot4zYhUSXTwy2ePojNwaLe0RP9sAlRqG0eldC_pXdBLbqU4JyVoMD76B_mEzWwYDUsweCN6nXYDyyQ33ky1Sm4RiOarV6e8Q3FTrt7cK2XCMNpjdNSaYaaN4GuZ20GtPeNNkZdAeWWVqGriNRw?purpose=inline)

[bootstrapexamples.com](https://bootstrapexamples.com/%40mateo/bootstrap-login-modal?utm_source=chatgpt.com)

Let's create the HTML structure.

```
<!DOCTYPE html>
<html>
<head>
    <title>Transflower Login</title>
</head>
<body>

    <h1>Customer Login</h1>

    <form>

        <label>Username</label>
        <input
            type="text"
            id="username"
            name="username"
        />

        <label>Password</label>
        <input
            type="password"
            id="password"
            name="password"
        />

        <button id="loginBtn">
            Login
        </button>

    </form>

</body>
</html>
```

### **Understand HTML elements**

An HTML element generally consists of:

```
<tagname attribute="value">
    Content
</tagname>
```

For example:

```
<button id="loginBtn">
    Login
</button>
```

Here:

| Part       | Meaning         |
| ---------- | --------------- |
| `button`   | HTML tag        |
| `id`       | Attribute       |
| `loginBtn` | Attribute value |
| `Login`    | Visible text    |
| `button`   | HTML element    |

### **Common HTML elements used in testing**

| HTML element | Purpose                  | Example         |
| ------------ | ------------------------ | --------------- |
| `input`      | Accept user input        | Username        |
| `button`     | Perform an action        | Login           |
| `a`          | Navigate to another page | Forgot Password |
| `form`       | Collect user information | Registration    |
| `select`     | Dropdown selection       | Country         |
| `textarea`   | Multiline input          | Address         |
| `table`      | Display tabular data     | Orders          |
| `div`        | Group content            | Product card    |
| `img`        | Display image            | Product photo   |
| `h1`         | Main heading             | Dashboard       |

**Mentor's question:**

If you want to automate a Login button, what information should you first discover?

Answer: Its HTML element, attributes, accessible name, and position or relationship within the webpage.

## **5. Understanding DOM – Document Object Model**

This is one of the most important concepts for browser automation.

DOM stands for **Document Object Model**.

When the browser reads an HTML document, it parses the document and creates a structured representation of its elements called the DOM tree.

JavaScript can access and modify this representation.

Playwright can also locate and interact with elements in the DOM.

### **Example HTML**

```
<html>
<body>

    <div id="login">

        <h1>Customer Login</h1>

        <input id="username" />

        <input id="password" />

        <button id="loginBtn">
            Login
        </button>

    </div>

</body>
</html>
```

### **Corresponding DOM tree**

Document

**html**

**body**

**div#login**

h1 – Customer Login

input#username

input#password

button#loginBtn

Simplified DOM tree of the login page

The DOM represents relationships between elements.

For example:

- `html` is the root element.
- `body` is a child of `html`.
- `div` is a child of `body`.
- `input` and `button` are children of `div`.

### **Why is DOM important for QA engineers?**

Suppose a developer changes the login button:

Before:

```
<button id="loginBtn">Login</button>
```

After:

```
<button id="submitLogin">Sign In</button>
```

An automation script using the old ID may fail.

A QA engineer must understand the DOM to identify the reason.

**Practical exercise: Inspect DOM using Chrome Developer Tools**

1. Open Chrome.
2. Navigate to any website.
3. Right-click on a heading.
4. Select Inspect.
5. Observe the highlighted HTML element.
6. Explore its attributes.
7. Change a CSS property temporarily.

[İnceleme modu: Öğe özelliklerini hızlıca analiz edin  |  Chrome DevTools  |  Chrome for Developers](https://images.openai.com/static-rsc-4/lnvGkezTHsO_CiCCRHj2jr-Z-pzB_s1dxCHZhi9TskWImW0xSRX5QtDjFitqDGOMcW6SJnfBu-pbb8DPCi8NTw52UN8dbiMKpRT7K4c-SlAyY3rcAbIjyN-IKNJPIWV5cnwBShjfdtYGaZ22JukO3IGLZgJAHPyscj0_1_3iTcw?purpose=inline)

[developer.chrome.com](https://developer.chrome.com/docs/devtools/inspect-mode?hl=tr\&utm_source=chatgpt.com)

Shortcut:

- Windows: `F12` or `Ctrl + Shift + I`
- Mac: `Cmd + Option + I`

## **6. CSS Selectors – Finding HTML Elements**

Now comes an important question.

Suppose a webpage contains 50 buttons.

How can an automation program identify the correct Login button?

We need a mechanism to identify specific HTML elements.

This is where **CSS Selectors** become useful.

CSS selectors are patterns used to select HTML elements based on tags, attributes, IDs, classes and relationships.

### **A. Tag selector**

HTML:

```
<button>Login</button>
```

CSS selector:

```
button
```

This selects all button elements.

### **B. ID selector**

HTML:

```
<button id="loginBtn">
    Login
</button>
```

CSS selector:

```
#loginBtn
```

The `#` symbol identifies an ID.

### **C. Class selector**

HTML:

```
<button class="primary-button">
    Login
</button>
```

CSS selector:

```
.primary-button
```

The `.` symbol identifies a class.

### **D. Attribute selector**

HTML:

```
<input type="email" name="email" />
```

CSS selector:

```
input[type="email"]
```

Or:

```
input[name="email"]
```

### **E. Descendant selector**

HTML:

```
<div id="loginForm">
    <button id="loginBtn">
        Login
    </button>
</div>
```

CSS selector:

```
#loginForm button
```

This finds buttons inside the login form.

### **CSS selector reference**

| Selector              | Meaning               |
| --------------------- | --------------------- |
| `button`              | All buttons           |
| `#loginBtn`           | Element with ID       |
| `.primary-button`     | Element with class    |
| `input[type="text"]`  | Text inputs           |
| `div button`          | Buttons inside div    |
| `form > button`       | Direct child button   |
| `input[name="email"]` | Input with name=email |

### **Classroom challenge**

Given this HTML:

```
<div class="registration">

    <input id="firstName" />

    <input id="lastName" />

    <input type="email" />

    <button class="submit-btn">
        Register
    </button>

</div>
```

Identify the CSS selector for:

1. First name input.
2. Last name input.
3. Email input.
4. Register button.
5. All input elements inside registration.

Suggested answers: `#firstName`, `#lastName`, `input[type="email"]`, `.submit-btn`, `.registration input`.

## **7. Browser Interaction – Understanding User Actions**

A website is not just a collection of HTML elements.

It is an interactive software application.

A customer interacts with the application using a mouse, keyboard, touchscreen or other input devices.

Let's categorize common interactions.

[Web Icon](https://images.openai.com/static-rsc-4/i45Kb84KcTb3Mxm5E2JeWecXVyXCRQq2fooGjctvmIbylFEALN7yX5mh8w0CxrhZm7rsoAyTlrubW_vjKMoa62X8fLLDua2_MOY81xYIQFNUEN4X7CKDQbEnnyapKBYPlRqm5u7btE5ePNhtEIPZjvr9TymmvWqqCo0xw_hcwh4oRZjqd_lpi0F9qL5WkzjU?purpose=inline)

**Mouse interactions**

- Click
- Double click
- Hover
- Right click

[Does Consistent Typing Cause Carpal Tunnel?](https://images.openai.com/static-rsc-4/IsW42PsBASGQHellYhwcveb0gQEtOECLDMCeNDftJYVvKpeXzd3e4zdGKBDNcP6MX1jEJvWIy-TSC3grcI-aNo9ZvmpuSh8enCNhG9VltEYtV7Wx307NEGZqE8W6coqQBnpwygUQCpuvHc0Ln8oeG8QP_dTq6uZjUdz5vCn-9Sk?purpose=inline)

**Keyboard interactions**

- Type text
- Press Enter
- Press Tab
- Press Escape

[Having an issues with the sign up and sign in process - Ask the community - Softr Community](https://images.openai.com/static-rsc-4/OVtLBCdaaSbszGCwKu_ldRjhsy0NRDV5n80o1bmntbUY8pmzZytVXJHATkwNN2Yis1L9YqQHoqBxOQtk_MmCBXTUIzEkHg_KIJWUYMt9jSA7SG5YXIFY3vQ-xP2DrL8qSbTDsWGAu2L86oQDPwfSyxdd7Or8NJHsPICsrVaeErc?purpose=inline)

**Form interactions**

- Fill input
- Select dropdown
- Check checkbox
- Select radio button

[Secure File Transfer Portal - UIT | Montana State University](https://images.openai.com/static-rsc-4/f7BUgWnEPe1OoQeNmuwWiW2OS8lXIOU9GOGcLQ9ZKuEwvSS8fXCGCZoj94KklCpO0MM7aajfqCEje_1rboeNHmuL3UJsnzOgaCmFlKKRLMWnHvZhqwv0ORxMuaYU6ltnfiicVPvqiOfaqR6_yFrB1uupzYEn9KSvBRIMHWT0ayQ?purpose=inline)

**File interactions**

- Upload file
- Download file
- Choose attachment

### **Example: Customer registration**

Imagine a customer registering on Transflower Retail Store.

```
Customer Registration
        |
        v
Enter First Name
        |
        v
Enter Last Name
        |
        v
Enter Email
        |
        v
Enter Password
        |
        v
Accept Terms
        |
        v
Click Register
        |
        v
Verify Success Message
```

Every step represents a browser interaction.

These interactions will later become Playwright commands.

## **8. Mapping browser interactions to Playwright**

Let's connect today's fundamentals to tomorrow's automation programming.

| Human activity   | Playwright operation     |
| ---------------- | ------------------------ |
| Open website     | `page.goto()`            |
| Find an element  | `page.locator()`         |
| Enter text       | `locator.fill()`         |
| Click button     | `locator.click()`        |
| Read text        | `locator.textContent()`  |
| Check visibility | `expect().toBeVisible()` |
| Select dropdown  | `locator.selectOption()` |
| Take screenshot  | `page.screenshot()`      |

Example:

```
import { test, expect } from '@playwright/test';

test('Login page interaction', async ({ page }) => {

    await page.goto('http://localhost:5000/Account/Login');

    // Find username input and enter text
    await page.locator('#username').fill('ravi');

    // Find password input and enter text
    await page.locator('#password').fill('Test@123');

    // Click login button
    await page.locator('#loginBtn').click();

});
```

Notice something interesting.

The CSS selector we learned earlier:

```
#username
```

is used directly inside:

```
page.locator('#username')
```

This is the connection between HTML, DOM, CSS selectors and Playwright.

**First understand the webpage. Then write the automation code.**

## **9. Day 1 Practical Lab – Browser Investigation**

Student Assignment

**Project: Transflower Retail Store – Browser Exploration**

Your responsibility is to investigate an existing e-commerce website as a QA engineer.

### **Activity 1: Browser inspection**

Open an e-commerce website and perform these activities:

- Identify its URL.
- Identify the page title.
- Inspect the navigation menu.
- Inspect the product search box.
- Inspect the Login button.
- Inspect the shopping cart icon.

### **Activity 2: DOM investigation**

Using Chrome Developer Tools:

- Inspect the Login button.
- Identify its HTML tag.
- Find its ID, class and other attributes.
- Identify its parent element.
- Find the CSS selector.

### **Activity 3: CSS selector identification**

Create a document containing these details:

| UI Element   | HTML Tag | CSS Selector   |
| ------------ | -------- | -------------- |
| Login button | button   | `#loginBtn`    |
| Username     | input    | `#username`    |
| Password     | input    | `#password`    |
| Search box   | input    | `#searchBox`   |
| Add to Cart  | button   | `.add-to-cart` |

These are sample selectors. Students must inspect the actual website and discover its selectors.

### **Activity 4: Manual browser interaction**

Perform these activities manually:

1. Open the website.
2. Navigate to Login.
3. Enter username.
4. Enter password.
5. Click Login.
6. Search for a laptop.
7. Open a product.
8. Add it to the cart.
9. Verify the cart.

Document the actual behavior and any defects observed.

## **10. Student Assessment**

Let's check whether students have understood today's concepts.

**Day 1 Knowledge Check**

0/5 answered

**1. What does DOM stand for?**

Data Object Management

Document Object Model

Document Operating Method

Data Operation Model

**2. Which CSS selector identifies an element using its ID?**

.

\#

\*

@

**3. Which HTML element is commonly used to accept user input?**

\<heading>

\<input>

\<section>

\<footer>

**4. What is the purpose of Chrome Developer Tools?**

Compile C# code

Inspect and debug webpages

Create databases

Install Node.js

**5. Which Playwright method navigates to a website?**

page.click()

page.fill()

page.goto()

page.locator()

Submit answers

## **11. Day 1 Expected Deliverables**

Students should submit:

| Deliverable                 | Evidence             |
| --------------------------- | -------------------- |
| Browser investigation       | Screenshots          |
| HTML understanding          | HTML code            |
| DOM investigation           | DOM tree             |
| CSS selector identification | Selector document    |
| Browser interaction         | Test execution notes |
| Learning reflection         | Short explanation    |

## **12. Mentor's Homework**

Ask every student to create a simple HTML page named:

`login.html`

Requirements:

- Customer Login heading.
- Username input.
- Password input.
- Remember Me checkbox.
- Login button.
- Forgot Password link.
- Registration link.

Students must use meaningful IDs and classes.

Example project structure:

```
Day1-BrowserFundamentals/
│
├── login.html
│
├── css/
│   └── style.css
│
├── screenshots/
│   ├── login-page.png
│   └── dom-inspection.png
│
└── documentation/
    └── selectors.md
```

## **13. What students should remember**

## **The Browser Automation Learning Foundation**

**HTML**

Structure of the webpage

**DOM**

Structured representation of webpage elements

**CSS Selectors / Locators**

Identify the elements to interact with

**Browser Interaction**

Click, type, select and navigate

**Playwright Automation**

Convert human actions into executable tests

**Ravi Sir's classroom message:**

A good automation engineer is not someone who knows hundreds of Playwright commands.

A good automation engineer understands how a web application works, how the browser renders it, how HTML elements are organized, and how users interact with those elements.

Once these fundamentals are clear, Playwright becomes much easier to learn.

**Tomorrow's class: Day 2 – Playwright Fundamentals.**

We will take the login page created by students today and automate it using TypeScript, Playwright, browser launch, browser contexts, pages and locators.