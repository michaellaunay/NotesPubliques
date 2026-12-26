---
schema_version: 1
uid: 01M02EX5C8R3B539TKAKKKNA30
titre: Selenium
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- tests-logiciels
- automatisation
- python
- selenium
resume: 'Comprehensive course on Selenium 4 with Python: WebDriver, Selenium Manager, selectors, interactions, waits, windows and iframes, advanced actions, Page Object Model, pytest, Grid 4, WebDriver BiDi and best practices.'
niveau: intermediaire
prerequis:
- '[[Python]]'
- '[[HTML]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-07-24
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C8ABG29Z18H8HACTZR
empreinte_source: b66b4c6a2c8ba09e968e6af17100776d
---
# Course — Automate a Browser with Selenium

> [!abstract] Objective
> Control a real browser using Selenium 4 and Python: installation without manual driver management (Selenium Manager), robust element location, synchronization using explicit waits, maintainable tests with pytest and the Page Object Model, Grid, BiDi, and respectful data collection.

See also: [[Python]], [[HTML]], [[Javascript]], [[Sécurité avec Python]].

**Selenium** is an open-source project that allows automated control of real web browsers. Its primary use is **end-to-end functional testing** (*end-to-end*, E2E), but it can also be used to automate repetitive tasks or, when relevant, to collect data from pages requiring JavaScript execution.

Selenium does not replace unit tests, integration tests, or a specialized HTTP client. It is used when we genuinely need to replicate a user's behavior in a browser.

> [!important]
> Selenium controls a **real browser** through the W3C WebDriver standard. A Selenium test is therefore closer to the user experience than a simple HTTP call, but it is also slower, more expensive, and more sensitive to the environment.

> [!note] Course Status
> This course was revised on **August 29, 2026** for Selenium 4. At the time of this revision, the stable Python package is **Selenium 4.48.0** and requires Python 3.10 or higher. Always verify the current version before pinning a dependency in a project.

# Table of Contents

1. Introduction to Selenium and Web Automation
2. Installation and First Script
3. Selenium Architecture and Browser Configuration
4. Navigation and Session Lifecycle
5. Locating Elements
6. Interacting with Elements and the Browser
7. Synchronization and Waits
8. Windows, Tabs, Frames, and Shadow DOM
9. Advanced Actions and JavaScript
10. Structuring Maintainable Tests with pytest
11. Selenium Grid and Remote Execution
12. WebDriver BiDi, Network, and Browser Events
13. Debugging, Common Errors, and Stability
14. Selenium for Automation and Data Collection
15. Final Project and Synthesis

---

# 1. Introduction to Selenium and Web Automation

## 1.1. Why Automate a Browser?

A modern web application is often composed of multiple layers:

- HTML and CSS;
- JavaScript executed in the browser;
- HTTP calls to APIs;
- Local storage, cookies, and sessions;
- Asynchronous components;
- Authentication;
- Sometimes multiple windows, frames, or domains.

A simple HTTP test cannot always verify the actual behavior observed by the user.

Browser automation allows testing complete scenarios, such as:

```text
ouvrir le site
   ↓
saisir un identifiant
   ↓
se connecter
   ↓
naviguer vers une page
   ↓
modifier une donnée
   ↓
vérifier le résultat affiché
```

## 1.2. Components of the Selenium Project

The Selenium project includes several components.

### Selenium WebDriver

This is the main API used in this course. It allows controlling a browser from Python, Java, JavaScript, C#, Ruby, and other languages.

### Selenium Grid

Grid enables running WebDriver sessions on other machines and parallelizing tests across multiple browsers, versions, or operating systems.

### Selenium IDE

Selenium IDE is a browser extension that allows recording and replaying interactions. It can be useful for exploring Selenium or prototyping a scenario, but maintainable test suites are typically written in a programming language.

## 1.3. Selenium Is Not Just a Python Library

With Python, we use the **Python binding** of Selenium:

```text
notre programme Python
        ↓
API Selenium Python
        ↓
WebDriver / WebDriver BiDi
        ↓
navigateur
```

The browser remains a separate program. Selenium does not render pages itself.

## 1.4. Main Use Cases

### End-to-End Testing

Example: verify that a user can create an account, receive the expected status in the interface, and then log out.

### Multi-browser testing

The same scenario can be executed with Chrome/Chromium, Firefox, Edge, or Safari depending on the environment.

### Automation of repetitive tasks

For example:

- filling out an internal form;
- downloading a report;
- periodically checking a business screen;
- automatically reproducing a sequence of actions for diagnostics.

### Data collection from JavaScript applications

Selenium can be useful if data only appears after JavaScript execution or after an interaction. For a static page or an API, `requests`/`httpx` and an HTML parser are often simpler and faster.

## 1.5. When not to use Selenium?

Selenium is rarely the first choice when:

- a public or internal API directly provides the data;
- we want to test an isolated Python function;
- we only want to verify an HTTP response;
- the need can be covered by a faster unit or integration test;
- we want to analyze thousands of static pages without browser interaction.

A healthy testing strategy generally contains **few E2E tests**, but these cover the most important user journeys.

---

# 2. Installation and first script

## 2.1. Create an isolated Python environment

See also [[Python]].

On Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install selenium
```

On Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install selenium
```

To verify the installed version:

```bash
python -c "import selenium; print(selenium.__version__)"
```

In a real project, the version should be tracked in the project's dependency manager.

## 2.2. Selenium Manager: no longer manually installing drivers

Historically, it was necessary to:

1. know the version of Chrome or Firefox;
2. download ChromeDriver or GeckoDriver;
3. make the executable accessible;
4. add it to the `PATH` or specify its path in the code;
5. repeat this process when the browser version changes.

This procedure still appears in many older tutorials.

With modern versions of Selenium 4, **Selenium Manager** typically automatically handles the discovery and provision of the required driver when we create the WebDriver.

The simple case becomes:

```python
from selenium import webdriver

with webdriver.Chrome() as driver:
    driver.get("https://www.selenium.dev/")
    print(driver.title)
```

For Firefox:

```python
from selenium import webdriver

with webdriver.Firefox() as driver:
    driver.get("https://www.selenium.dev/")
    print(driver.title)
```

> [!important]
> Manually installing ChromeDriver/GeckoDriver and modifying the `PATH` remains possible and sometimes necessary in controlled, offline, or specific environments. However, this is no longer the standard procedure to teach for a recent local installation.

## 2.3. The browser is still required

Selenium Manager simplifies driver management and can also help manage browsers in certain scenarios, but it's important not to confuse:

- **the browser**: Chrome, Chromium, Firefox, Edge, Safari…;
- **the WebDriver driver**: the layer allowing Selenium to control this browser;
- **the Selenium library**: the API used by our Python code.

## 2.4. First complete test

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

with webdriver.Chrome() as driver:
    driver.get("https://www.selenium.dev/selenium/web/web-form.html")

    title = driver.title
    assert "Web form" in title

    text_box = driver.find_element(By.NAME, "my-text")
    submit_button = driver.find_element(By.CSS_SELECTOR, "button")

    text_box.send_keys("Selenium")
    submit_button.click()

    message = driver.find_element(By.ID, "message")
    assert message.text == "Received!"
```

We already see the four fundamental steps of a WebDriver test:

1. create a session;
2. navigate;
3. locate and manipulate elements;
4. verify a result and then close the session.

## 2.5. Always close the browser

The method:

```python
driver.quit()
```

closes the entire WebDriver session and associated windows.

A `with` statement is particularly convenient:

```python
with webdriver.Chrome() as driver:
    driver.get("https://example.org")
```

The session is closed upon exiting the block.

In pytest, we will generally prefer a **fixture** with `yield`, as seen later.

---

# 3. Selenium architecture and browser configuration

## 3.1. WebDriver

`WebDriver` represents a session controlling a browser.

Examples of concrete classes:

```python
webdriver.Chrome()
webdriver.Firefox()
webdriver.Edge()
webdriver.Safari()
```

For a remote session:

```python
webdriver.Remote(...)
```

## 3.2. WebElement

A `WebElement` represents a DOM element returned by Selenium.

```python
from selenium.webdriver.common.by import By

element = driver.find_element(By.ID, "login")
```

We can then:

```python
element.click()
element.send_keys("texte")
print(element.text)
print(element.get_attribute("href"))
```

A `WebElement` is not a permanent copy of the HTML element. It is a **remote reference** to an element in the current page's DOM. If the DOM is reconstructed, this reference may become stale and cause a `StaleElementReferenceException`.

## 3.3. The `Options` classes replace the old use of `DesiredCapabilities`

With Selenium 3, tutorials often used `DesiredCapabilities`.

With Selenium 4, it's preferable to use browser-specific option classes:

```python
from selenium import webdriver

options = webdriver.ChromeOptions()
options.add_argument("--headless")
options.add_argument("--window-size=1920,1080")

driver = webdriver.Chrome(options=options)
```

For Firefox:

```python
options = webdriver.FirefoxOptions()
options.add_argument("-headless")

driver = webdriver.Firefox(options=options)
```

## 3.4. Common options

### Page load strategy

```python
options = webdriver.ChromeOptions()
options.page_load_strategy = "eager"
```

Main values:

- `normal`: waits for the `load` event;
- `eager`: continues after `DOMContentLoaded`;
- `none`: waits as little as possible and lets the code handle synchronization.

Choosing `eager` or `none` can speed up certain scenarios, but requires a good waiting strategy.

### Untrusted certificates

For testing environments only:

```python
options.accept_insecure_certs = True
```

It's not acceptable to hide a certificate issue in production just to pass a test.

### Headless mode

**Headless** mode runs the browser without a visible graphical window:

```python
options.add_argument("--headless")
```

It's useful in CI. However, it's still prudent to run critical scenarios in a visible browser, as a graphical environment and a headless environment may reveal different behaviors.

## 3.5. Capabilities

A WebDriver session is negotiated using **capabilities** compliant with the WebDriver protocol.

We typically use the `Options` classes instead of manually building a capabilities dictionary:

```python
options = webdriver.ChromeOptions()
options.browser_version = "stable"
options.platform_name = "any"
```

For a remote infrastructure, this information helps the Grid or remote provider select a compatible browser.

## 3.6. Service and manual driver path

If Selenium Manager shouldn't be used, we can explicitly specify the driver:

```python
from selenium import webdriver
from selenium.webdriver.chrome.service import Service

service = Service("/opt/webdrivers/chromedriver")
driver = webdriver.Chrome(service=service)
```

This should be reserved for environments where the driver's lifecycle is intentionally managed by the team.

---

# 4. Navigation and session lifecycle

## 4.1. Navigating to a URL

```python
driver.get("https://example.org")
```

Useful information:

```python
print(driver.title)
print(driver.current_url)
print(driver.page_source)
```

`page_source` provides the source as WebDriver exposes it at that moment. For precisely analyzing a complex dynamic DOM, it's often better to work directly with Selenium elements.

## 4.2. Browser history

```python
driver.back()
driver.forward()
driver.refresh()
```

## 4.3. Window size and position

```python
driver.set_window_size(1280, 900)
driver.maximize_window()
```

Setting a deterministic size is useful for tests sensitive to responsive design.

## 4.4. Cookies

Create a cookie:

```python
driver.add_cookie({"name": "theme", "value": "dark"})
```

Read cookies:

```python
print(driver.get_cookies())
print(driver.get_cookie("theme"))
```

Delete:

```python
driver.delete_cookie("theme")
driver.delete_all_cookies()
```

The cookie's domain must be compatible with the currently open page.

## 4.5. Session timeouts

Examples:

```python
driver.set_page_load_timeout(30)
driver.set_script_timeout(10)
```

Element location waiting is covered in Chapter 7.

## 4.6. `close()` and `quit()`

```python
driver.close()
```

closes the currently controlled window or tab.

```python
driver.quit()
```

terminates the entire session.

In a test teardown, `quit()` is almost always expected.

---

# 5. Locating elements

Correctly locating elements is one of the most important points for achieving stable tests.

## 5.1. Modern API: `By`

Older Python methods such as:

```python
# Ancien code — à ne plus utiliser
# driver.find_element_by_id("login")
# driver.find_element_by_xpath("//button")
```

have disappeared from the modern API.

We use:

```python
from selenium.webdriver.common.by import By

driver.find_element(By.ID, "login")
driver.find_element(By.XPATH, "//button")
```

## 5.2. The eight classic strategies

### ID

```python
driver.find_element(By.ID, "username")
```

### Name

```python
driver.find_element(By.NAME, "email")
```

### Class name

```python
driver.find_element(By.CLASS_NAME, "notification")
```

`CLASS_NAME` expects **a single class name**, not an expression like `"btn primary"`.

For multiple classes, use a CSS selector:

```python
driver.find_element(By.CSS_SELECTOR, ".btn.primary")
```

### Tag name

```python
driver.find_element(By.TAG_NAME, "h1")
```

### Link text

```python
driver.find_element(By.LINK_TEXT, "Documentation")
```

### Partial link text

```python
driver.find_element(By.PARTIAL_LINK_TEXT, "Doc")
```

### CSS selector

```python
driver.find_element(By.CSS_SELECTOR, "form#login button[type='submit']")
```

### XPath

```python
driver.find_element(By.XPATH, "//button[@type='submit']")
```

## 5.3. `find_element` and `find_elements`

```python
element = driver.find_element(By.CSS_SELECTOR, ".item")
```

returns the first matching element or raises `NoSuchElementException`.

```python
elements = driver.find_elements(By.CSS_SELECTOR, ".item")
```

returns a list, which may be empty.

Example:

```python
for item in driver.find_elements(By.CSS_SELECTOR, "ul.results > li"):
    print(item.text)
```

## 5.4. Searching from an element

We can limit the search to a subsection of the DOM:

```python
form = driver.find_element(By.ID, "login-form")
username = form.find_element(By.NAME, "username")
password = form.find_element(By.NAME, "password")
```

This approach often makes the code more readable.

## 5.5. How to choose a robust selector?

A good selector should express the functional identity of the element without unnecessarily depending on the layout.

Indicative preference order:

1. Stable identifier designed for testing;
2. Stable business attribute (`data-testid`, `data-test`, etc.);
3. Stable `name`, role, or semantic attribute;
4. Simple CSS;
5. Readable XPath when CSS is insufficient.

Example of an attribute intentionally designed for testing:

```html
<button data-testid="save-profile">Enregistrer</button>
```

```python
save_button = driver.find_element(
    By.CSS_SELECTOR,
    "[data-testid='save-profile']",
)
```

> [!tip]
> When developing an application ourselves, adding stable test identifiers is often more reliable than trying to guess selectors based on CSS classes generated by the framework.

## 5.6. Avoid fragile selectors

To avoid:

```python
driver.find_element(
    By.CSS_SELECTOR,
    "body > div:nth-child(3) > div > div:nth-child(2) > button",
)
```

or:

```python
driver.find_element(By.XPATH, "/html/body/div[2]/div[1]/button[3]")
```

These selectors describe the **current position** of the element and break with even minor structural changes.

## 5.7. CSS or XPath?

There is no absolute rule requiring CSS in all cases.

CSS is excellent for:

- classes;
- attributes;
- simple parent/child relationships;
- short and readable selectors.

XPath is particularly useful for:

- expressing complex relationships;
- searching by text;
- traversing certain DOM axes upward or through.

Example:

```python
driver.find_element(
    By.XPATH,
    "//label[normalize-space()='Adresse']/following::input[1]",
)
```

The best selector is ultimately the one that remains **stable, explicit, and maintainable**.

## 5.8. Centralize locators

Instead of scattering:

```python
driver.find_element(By.ID, "username")
```

throughout the tests, we can declare:

```python
USERNAME = (By.ID, "username")
LOGIN_BUTTON = (By.CSS_SELECTOR, "button[type='submit']")
```

and then:

```python
driver.find_element(*USERNAME)
```

This practice is especially useful with the Page Object Model.

---

# 6. Interacting with Elements and the Browser

## 6.1. Clicking

```python
button.click()
```

It's preferable to let Selenium perform a real WebDriver click rather than systematically replacing interactions with JavaScript.

## 6.2. Entering text

```python
input_element.send_keys("Bonjour")
```

Clear then enter:

```python
input_element.clear()
input_element.send_keys("nouvelle valeur")
```

Special keys:

```python
from selenium.webdriver.common.keys import Keys

input_element.send_keys("recherche", Keys.ENTER)
```

## 6.3. Reading an element's state

```python
print(element.text)
print(element.is_displayed())
print(element.is_enabled())
print(element.is_selected())
```

HTML attribute:

```python
href = element.get_attribute("href")
```

Selenium also exposes APIs to distinguish between DOM attributes and properties when necessary.

## 6.4. Native `<select>` menus

```python
from selenium.webdriver.support.ui import Select

select_element = driver.find_element(By.ID, "country")
select = Select(select_element)

select.select_by_visible_text("France")
# ou
select.select_by_value("fr")
# ou
select.select_by_index(2)
```

`Select` only works on a genuine HTML `<select>` tag. Graphical components that mimic a dropdown menu must be handled as regular elements.

## 6.5. Checkboxes and radio buttons

```python
checkbox = driver.find_element(By.ID, "terms")
if not checkbox.is_selected():
    checkbox.click()
```

## 6.6. JavaScript alerts

A native JavaScript alert is handled via `switch_to.alert`:

```python
alert = driver.switch_to.alert
print(alert.text)
alert.accept()
```

Dismiss:

```python
alert.dismiss()
```

For a `prompt()`:

```python
alert.send_keys("une valeur")
alert.accept()
```

An HTML modal created by Bootstrap, React, Vue, etc. **is not a native JavaScript alert**: it must be located in the DOM like any other element.

## 6.7. Uploading a file

For a file field:

```html
<input type="file">
```

we can directly provide a path:

```python
file_input = driver.find_element(By.CSS_SELECTOR, "input[type='file']")
file_input.send_keys("/home/user/image.png")
```

Selenium should not attempt to control the native system dialog if we can directly send the path to the field.

## 6.8. Screenshots

Page:

```python
driver.save_screenshot("page.png")
```

Element:

```python
element.screenshot("element.png")
```

Screenshots are particularly useful in a test report when a test fails.

---

# 7. Synchronization and Waits

Synchronization is probably the main source of unstable Selenium tests.

A modern page may display an element before it's clickable, rebuild a component after an API call, or modify the DOM multiple times after `DOMContentLoaded`.

## 7.1. Do not use `sleep()` as the primary strategy

```python
import time

time.sleep(5)
```

is simple but problematic:

- 5 seconds may be insufficient on a slow machine;
- they are unnecessary if the element is ready in 100 ms;
- tests become longer and remain fragile.

A single `sleep()` can be useful for debugging, but it should not replace a wait condition.

## 7.2. Implicit Wait

```python
driver.implicitly_wait(5)
```

Implicit wait applies globally to element searches during the session.

The default value is 0.

## 7.3. Explicit Wait

Explicit waits are generally more precise:

```python
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

wait = WebDriverWait(driver, 10)

button = wait.until(
    EC.element_to_be_clickable((By.ID, "save"))
)
button.click()
```

## 7.4. Common Conditions

Presence in the DOM:

```python
EC.presence_of_element_located((By.ID, "result"))
```

Visible:

```python
EC.visibility_of_element_located((By.ID, "result"))
```

Clickable:

```python
EC.element_to_be_clickable((By.ID, "save"))
```

Text present:

```python
EC.text_to_be_present_in_element((By.ID, "status"), "Terminé")
```

Disappearance:

```python
EC.invisibility_of_element_located((By.CSS_SELECTOR, ".spinner"))
```

Number of windows:

```python
EC.number_of_windows_to_be(2)
```

## 7.5. Custom Conditions

`WebDriverWait.until()` accepts a function:

```python
wait = WebDriverWait(driver, 10)

wait.until(
    lambda d: d.find_element(By.ID, "counter").text == "10"
)
```

We can therefore wait for a **business state**, not just the presence of an element.

## 7.6. Do Not Mix Implicit and Explicit Wait

Selenium's documentation warns that mixing implicit and explicit timeouts can cause unpredictable wait times.

A robust convention is to:

- leave implicit wait at 0;
- use explicit waits where asynchronous state is required.

## 7.7. Present, Visible, and Clickable Do Not Mean the Same Thing

An element can:

1. exist in the DOM;
2. be hidden by CSS;
3. be visible but covered by another layer;
4. be visible and interactive.

Choosing `presence_of_element_located` when we want to click can therefore be insufficient.

## 7.8. `StaleElementReferenceException`

Classic example:

```python
button = driver.find_element(By.ID, "save")
# le framework JavaScript reconstruit le DOM ici
button.click()  # peut lever StaleElementReferenceException
```

The `button` reference points to an element that no longer exists.

The common strategy is often to **relocate the element after modification**:

```python
button = wait.until(
    EC.element_to_be_clickable((By.ID, "save"))
)
button.click()
```

Avoid keeping `WebElement` references for long on highly dynamic pages.

---

# 8. Windows, Tabs, Frames, and Shadow DOM

## 8.1. Window Handles

Each window context has an identifier:

```python
current = driver.current_window_handle
all_windows = driver.window_handles
```

## 8.2. Opening a New Tab or Window

Selenium 4 provides this directly:

```python
driver.switch_to.new_window("tab")
```

or:

```python
driver.switch_to.new_window("window")
```

There is no longer a need to use the old trick:

```python
# À éviter lorsque new_window convient
# driver.execute_script("window.open();")
```

## 8.3. Handling a Window Opened by the Application

```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

original = driver.current_window_handle

driver.find_element(By.LINK_TEXT, "Ouvrir").click()

WebDriverWait(driver, 10).until(EC.number_of_windows_to_be(2))

new_window = (set(driver.window_handles) - {original}).pop()
driver.switch_to.window(new_window)

# actions dans la nouvelle fenêtre

driver.close()
driver.switch_to.window(original)
```

## 8.4. Iframes

An `<iframe>` contains a different document context. Before searching for its elements, you must enter it.

By ID or name:

```python
driver.switch_to.frame("payment-frame")
```

By element:

```python
frame = driver.find_element(By.CSS_SELECTOR, "iframe.payment")
driver.switch_to.frame(frame)
```

Return to the main document:

```python
driver.switch_to.default_content()
```

Return one level up:

```python
driver.switch_to.parent_frame()
```

Wait and enter a frame:

```python
wait.until(
    EC.frame_to_be_available_and_switch_to_it((By.ID, "payment-frame"))
)
```

## 8.5. Shadow DOM

Web Components can encapsulate their DOM within a **shadow root**.

Example:

```python
host = driver.find_element(By.CSS_SELECTOR, "my-component")
shadow = host.shadow_root
button = shadow.find_element(By.CSS_SELECTOR, "button")
button.click()
```

A regular CSS selector executed on the main document does not automatically traverse Shadow DOM boundaries.

---

# 9. Advanced Actions and JavaScript

## 9.1. ActionChains

`ActionChains` allows composing interactions close to user device behavior.

```python
from selenium.webdriver import ActionChains

actions = ActionChains(driver)
actions.move_to_element(element).click().perform()
```

## 9.2. Double Click

```python
ActionChains(driver).double_click(element).perform()
```

## 9.3. Right Click

```python
ActionChains(driver).context_click(element).perform()
```

## 9.4. Drag and Drop

```python
ActionChains(driver).drag_and_drop(source, target).perform()
```

Depending on the application, JavaScript drag-and-drop libraries may require a finer sequence of movements and presses.

## 9.5. Hover

```python
ActionChains(driver).move_to_element(menu).perform()
```

Useful for revealing a submenu on hover.

## 9.6. Keyboard

```python
from selenium.webdriver.common.keys import Keys

ActionChains(driver) \
    .key_down(Keys.CONTROL) \
    .send_keys("a") \
    .key_up(Keys.CONTROL) \
    .perform()
```

The shortcut depends on the system and scenario; tests should avoid unnecessary assumptions about the platform.

## 9.7. Scrolling

Selenium provides scroll actions, but we can also scroll to an element using JavaScript when there is a specific reason:

```python
driver.execute_script(
    "arguments[0].scrollIntoView({block: 'center'});",
    element,
)
```

## 9.8. Execute JavaScript

```python
result = driver.execute_script("return document.title")
```

or:

```python
visible = driver.execute_script(
    "return arguments[0].getBoundingClientRect().height > 0;",
    element,
)
```

> [!warning]
> `execute_script()` is powerful, but should not be used to systematically bypass WebDriver. For example, a JavaScript `arguments[0].click()` might succeed where a real user could not click the element. This could mask a real interface defect.

## 9.9. Capture Information for Debugging

When a failure occurs, it is often useful to retain:

- the URL;
- the title;
- a screenshot;
- optionally the HTML;
- the browser logs;
- the exception message and stack trace;
- the browser and Selenium version information.

---

# 10. Structuring Maintainable Tests with pytest

Selenium provides browser automation. A framework like **pytest** provides test organization, fixtures, assertions, reporting, and parameterization.

## 10.1. Installing pytest

```bash
python -m pip install pytest selenium
```

## 10.2. A WebDriver Fixture

```python
import pytest
from selenium import webdriver


@pytest.fixture
def driver():
    options = webdriver.ChromeOptions()
    options.add_argument("--window-size=1280,900")

    driver = webdriver.Chrome(options=options)
    yield driver
    driver.quit()
```

Test:

```python
def test_homepage_title(driver):
    driver.get("https://www.selenium.dev/")
    assert "Selenium" in driver.title
```

The advantage of the fixture is that the browser will be closed even if the assertion fails, thanks to the cleanup after `yield`.

## 10.3. AAA: Arrange, Act, Assert

A test becomes more readable when it distinguishes:

```python
# Arrange : préparer l'état
# Act     : effectuer l'action testée
# Assert  : vérifier le résultat
```

Example:

```python
def test_login(driver):
    # Arrange
    driver.get("https://example.test/login")

    # Act
    driver.find_element(By.NAME, "username").send_keys("alice")
    driver.find_element(By.NAME, "password").send_keys("secret")
    driver.find_element(By.CSS_SELECTOR, "button[type='submit']").click()

    # Assert
    WebDriverWait(driver, 10).until(
        EC.url_contains("/dashboard")
    )
    assert driver.find_element(By.TAG_NAME, "h1").text == "Tableau de bord"
```

## 10.4. A Test Must Be Independent

Avoid:

```text
test_1 crée le compte
      ↓
test_2 suppose que test_1 est passé
      ↓
test_3 suppose que test_2 est passé
```

Otherwise:

- the test order becomes mandatory;
- a single failure causes a cascade;
- parallelization becomes difficult.

A test should prepare its own state or use controlled fixtures.

## 10.5. Do Not Use the Interface to Prepare All State

If the goal is to test profile modification, we don't necessarily want to create the user through 15 Selenium screens before each test.

If the application provides an API or test access to reliably create the initial state, we can use it for the **Arrange** phase, then reserve Selenium for the actual interaction being tested.

This makes tests:

- faster;
- more focused;
- less fragile.

## 10.6. Page Object Model

The **Page Object Model** (POM) involves representing a page or component as a class.

Example:

```python
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC


class LoginPage:
    USERNAME = (By.NAME, "username")
    PASSWORD = (By.NAME, "password")
    SUBMIT = (By.CSS_SELECTOR, "button[type='submit']")

    def __init__(self, driver):
        self.driver = driver
        self.wait = WebDriverWait(driver, 10)

    def open(self):
        self.driver.get("https://example.test/login")
        return self

    def login(self, username, password):
        self.driver.find_element(*self.USERNAME).send_keys(username)
        self.driver.find_element(*self.PASSWORD).send_keys(password)
        self.driver.find_element(*self.SUBMIT).click()
        self.wait.until(EC.url_contains("/dashboard"))
```

Test:

```python
def test_login(driver):
    page = LoginPage(driver).open()
    page.login("alice", "secret")

    assert "/dashboard" in driver.current_url
```

The benefits are:

- centralized locators;
- more readable business intent;
- interface changes less scattered across tests.

## 10.7. What a Page Object Should Not Become

A bad Page Object can become a massive class containing every DOM detail.

We can also create **Component Objects** for reusable components:

- navigation bar;
- table;
- calendar;
- modal;
- custom selector.

## 10.8. Assertions

Selenium performs actions and retrieves values; it's the test framework that handles assertions:

```python
assert status.text == "Enregistré"
```

We should verify **the important business result**, not just that the click didn't raise an exception.

## 10.9. Parameterizing Browsers

A project can select the browser via a pytest option, an environment variable, or a CI configuration.

Simplified example:

```python
import os
import pytest
from selenium import webdriver


@pytest.fixture
def driver():
    browser = os.getenv("BROWSER", "chrome")

    if browser == "firefox":
        driver = webdriver.Firefox()
    elif browser == "chrome":
        driver = webdriver.Chrome()
    else:
        raise ValueError(f"Navigateur non pris en charge: {browser}")

    yield driver
    driver.quit()
```

Then:

```bash
BROWSER=firefox pytest
```

---

# 11. Selenium Grid and Remote Execution

## 11.1. Why Grid?

Selenium Grid allows running WebDriver on a remote infrastructure to:

- parallelize tests;
- use multiple browsers;
- use multiple versions;
- test on multiple operating systems;
- centralize browsers for a CI.

## 11.2. Grid 4 Is Not the Same as Selenium 3 Grid from Old Tutorials

An old tutorial might show:

```bash
# Ancien Selenium 3 — ne pas utiliser comme exemple moderne
# java -jar selenium-server-standalone-3.x.y.jar -role hub
# java -jar selenium-server-standalone-3.x.y.jar -role node ...
```

Selenium Grid 4 has a different architecture and multiple deployment modes.

## 11.3. Standalone Mode

For learning or a small CI:

```bash
java -jar selenium-server-<version>.jar standalone
```

The server listens by default on:

```text
http://localhost:4444
```

Common prerequisites:

- Java 11 or higher;
- a browser;
- the Selenium server;
- a detectable driver, or using Selenium Manager depending on configuration.

## 11.4. Connecting with `Remote`

```python
from selenium import webdriver

options = webdriver.ChromeOptions()

driver = webdriver.Remote(
    command_executor="http://localhost:4444",
    options=options,
)

try:
    driver.get("https://www.selenium.dev/")
    print(driver.title)
finally:
    driver.quit()
```

Old constructions using `desired_capabilities=` should be replaced with appropriate `Options` objects.

## 11.5. Hub and Node

Start the Hub:

```bash
java -jar selenium-server-<version>.jar hub
```

Start a Node on the same infrastructure:

```bash
java -jar selenium-server-<version>.jar node --hub http://<hub-ip>:4444
```

Grid 4 contains several internal components: Router, Distributor, Session Map, New Session Queue, Event Bus, Node, etc. In Hub/Node mode, several of these components are grouped to simplify deployment.

## 11.6. Distributed Mode

In a large infrastructure, Grid components can be launched separately. This mode is reserved for cases where operating a large grid justifies this complexity.

## 11.7. Grid with Docker

Docker is frequently used to isolate browsers and facilitate the provisioning of a Selenium infrastructure.

However, it's important to distinguish between:

- the official Selenium Grid documentation;
- the Docker images from the Selenium project;
- the network configuration, resources, and security specific to our infrastructure.

See [[Docker]].

## 11.8. Sizing

A browser consumes memory and CPU. Running 50 sessions in parallel does not automatically speed up a test suite if the machine can only properly execute 10 sessions.

The number of sessions must be determined by measurement:

- CPU;
- memory;
- average session duration;
- stability;
- network throughput;
- application under test capacity.

## 11.9. Grid Security

> [!danger]
> A Selenium Grid must not be exposed directly to the Internet.

A person capable of freely creating sessions on the Grid may potentially:

- access internal applications from the browser;
- exploit the Grid's network access;
- interact with data the browser has access to;
- abuse the infrastructure's execution capabilities.

The Grid should be protected by network configuration, firewalls, and appropriate access mechanisms.

---

# 12. WebDriver BiDi, Browser Network, and Events

## 12.1. Limitations of the Classic WebDriver

The classic model is primarily:

```text
client → commande → navigateur
client ← réponse  ← navigateur
```

However, some information is naturally **event-based**:

- `console.log` message;
- JavaScript error;
- network request;
- navigation event;
- navigation context creation.

## 12.2. WebDriver BiDi

**WebDriver BiDi** is the W3C bidirectional protocol designed to provide a standard, event-based, multi-browser API.

It notably uses a WebSocket connection allowing the browser to send events to the client without waiting for a standard command.

```text
              commandes
client ─────────────────────► navigateur
       ◄─────────────────────
              événements
```

## 12.3. Enabling BiDi in Python

Depending on the APIs used:

```python
from selenium import webdriver

options = webdriver.ChromeOptions()
options.enable_bidi = True

driver = webdriver.Chrome(options=options)
```

The BiDi API surface is still evolving. Therefore, it's necessary to consult the documentation corresponding to the installed version of Selenium.

## 12.4. Use Cases

BiDi APIs progressively cover areas such as:

- **browsing context**;
- **log**;
- **network**;
- **script**;
- input and navigation events.

For example, they allow reacting to console messages or network events.

## 12.5. BiDi and Chrome DevTools Protocol

Selenium has historically provided access to the **Chrome DevTools Protocol (CDP)** for certain advanced Chromium features.

However:

- CDP is tied to Chromium/Chrome;
- its versions follow the browser;
- Selenium considers its CDP support as a temporary solution for features gradually covered by WebDriver BiDi.

For new multi-browser code, **prefer high-level WebDriver/BiDi APIs when they cover the need**.

## 12.6. Avoid Depending on Internal BiDi APIs

Low-level classes of the Python binding may be marked as internal. They directly reflect the protocol structure and are more likely to change.

When Selenium provides a high-level API for network or scripts, that API should be preferred.

---

# 13. Debugging, Common Errors, and Stability

## 13.1. `NoSuchElementException`

The locator finds no element.

Possible causes:

- incorrect locator;
- element not yet loaded;
- wrong iframe;
- wrong window;
- element in a Shadow DOM;
- unexpected DOM structure.

Diagnosis:

1. verify the URL;
2. inspect the DOM;
3. check the frame/window context;
4. try the locator in DevTools;
5. add an explicit wait if the element is asynchronous.

## 13.2. `TimeoutException`

A condition of `WebDriverWait` was not met within the allotted time.

Do not immediately resolve by increasing the timeout from 10 to 60 seconds. First, determine **which condition** never becomes true and why.

## 13.3. `ElementClickInterceptedException`

Another element receives the click:

- overlay;
- cookie banner;
- animation;
- menu;
- loader;
- element outside the visible area.

The solution is to fix the page state or the wait, not to automatically convert all clicks to JavaScript.

## 13.4. `ElementNotInteractableException`

The element exists but cannot be used in its current state.

Check:

- visibility;
- `disabled`;
- correct element among multiple matches;
- animation;
- context.

## 13.5. `StaleElementReferenceException`

The DOM has been replaced since the reference was obtained. See Chapter 7.

## 13.6. Session or browser cannot be started

Check:

```bash
python -c "import selenium; print(selenium.__version__)"
```

then:

- browser availability;
- system architecture;
- execution permissions;
- proxy;
- network access required by Selenium Manager;
- driver logs;
- version compatibility in a manually managed environment.

## 13.7. "Flaky" tests

A **flaky** test passes or fails without a corresponding functional change.

Common causes:

- arbitrary `sleep()` calls;
- locators depending on position;
- shared state between tests;
- animations;
- implicit test order;
- non-deterministic test data;
- overloaded environment;
- uncontrolled external calls;
- elements located before DOM reconstruction.

## 13.8. Principles to reduce flakiness

1. Use stable locators.
2. Wait for the actual state needed.
3. Make tests independent.
4. Control test data.
5. Avoid unnecessary external dependencies.
6. Do not mix implicit and explicit waits.
7. Capture sufficient information when a failure occurs.
8. Keep end-to-end scenarios focused.
9. Do not use JavaScript to mask impossible user behavior.
10. Measure the cause of failure instead of blindly adding retries.

## 13.9. Retries are not a fix

Automatically retrying a failing test can be useful to distinguish certain infrastructure issues, but a test that only passes "on the second attempt" remains a signal to investigate.

Retries should not become a way to accept an unstable suite.

---

# 14. Selenium for Automation and Data Collection

## 14.1. Selenium is not a page parser

For a static page:

```text
HTTP → HTML → parseur
```

is generally more efficient than:

```text
HTTP → navigateur complet → JavaScript → DOM → Selenium
```

Selenium is relevant when the browser actually provides something:

- JavaScript rendering;
- interaction;
- session;
- complex navigation;
- interactive authentication;
- browser-dependent behavior.

## 14.2. Prefer an API when available

If the application calls a documented and authorized JSON API, using that API can be:

- faster;
- more stable;
- less resource-intensive;
- simpler to test.

However, do not bypass access restrictions or use a private API without respecting its terms.

## 14.3. Respect the automated site

Before automating a third-party service, check:

- its terms of use;
- access limitations;
- applicable legal constraints;
- the load caused by automation;
- handling of personal data;
- authentication and authorization mechanisms.

Automating a technical action does not automatically mean you are authorized to perform it at scale.

## 14.4. Do not use Selenium to bypass a protection

Anti-bot mechanisms, CAPTCHAs, access restrictions, or security controls are explicit service limitations. The purpose of a Selenium course is to learn legitimate automation and testing, not to bypass these protections.

---

# 15. Final Project and Synthesis

## 15.1. Proposed Project

Build a small test suite for a demonstration web application including:

1. Opening the page;
2. Logging in;
3. Verifying the main screen;
4. Creating or modifying data;
5. Interacting with a modal or second window;
6. Verifying an asynchronous result;
7. Taking a screenshot on failure;
8. Running on Chrome then Firefox;
9. Running locally then on Selenium Grid.

## 15.2. Pedagogical Constraints

The project must:

- use `By` instead of the older `find_element_by_*` methods;
- use Selenium Manager in the normal local case;
- use at least one explicit wait;
- not use `time.sleep()` as the primary synchronization method;
- centralize important locators;
- use a pytest fixture;
- consist of independent tests;
- include at least one Page Object or Component Object;
- properly close each session;
- document the commands to run the tests.

## 15.3. Example Directory Structure

```text
project/
├── pages/
│   ├── __init__.py
│   ├── login_page.py
│   └── dashboard_page.py
├── tests/
│   ├── conftest.py
│   ├── test_login.py
│   └── test_profile.py
├── pyproject.toml
└── README.md
```

## 15.4. Key Takeaways

### Selenium is used to control a real browser

It is particularly useful for E2E and multi-browser testing.

### Selenium 4 has modernized several historical practices

In particular:

- **Selenium Manager** typically handles driver management;
- Python locators use `find_element(By.…)`;
- Browser parameters are passed through `Options` classes;
- `switch_to.new_window()` directly manages tabs and windows;
- Grid 4 has a new architecture;
- WebDriver BiDi progressively introduces standardized bidirectional events.

### Waits are fundamental

The quality of a Selenium test suite depends more on good synchronization than on multiplying `sleep()` calls.

### A good test verifies a business behavior

It is not enough to successfully click. We must verify the expected observable effect.

### E2E tests should remain targeted

They are essential for certain user flows, but cost more than lower-level tests.

---

# Selenium Python Cheat Sheet

## Create a Browser

```python
from selenium import webdriver

driver = webdriver.Chrome()
```

## Navigate

```python
driver.get("https://example.org")
driver.back()
driver.forward()
driver.refresh()
```

## Locate Elements

```python
from selenium.webdriver.common.by import By

element = driver.find_element(By.ID, "id")
elements = driver.find_elements(By.CSS_SELECTOR, ".item")
```

## Interact

```python
element.click()
element.clear()
element.send_keys("texte")
```

## Wait

```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

wait = WebDriverWait(driver, 10)
element = wait.until(
    EC.element_to_be_clickable((By.ID, "save"))
)
```

## New Window

```python
driver.switch_to.new_window("tab")
```

## Iframe

```python
driver.switch_to.frame("frame-id")
driver.switch_to.default_content()
```

## Capture

```python
driver.save_screenshot("screenshot.png")
```

## Close

```python
driver.quit()
```

---

# Documentation and Resources

## Official Documentation

- Selenium Documentation: https://www.selenium.dev/documentation/
- WebDriver Documentation: https://www.selenium.dev/documentation/webdriver/
- Locating Strategies: https://www.selenium.dev/documentation/webdriver/elements/locators/
- Waits: https://www.selenium.dev/documentation/webdriver/waits/
- Windows and Tabs: https://www.selenium.dev/documentation/webdriver/interactions/windows/
- Selenium Grid: https://www.selenium.dev/documentation/grid/
- Getting Started with Grid: https://www.selenium.dev/documentation/grid/getting_started/
- WebDriver BiDi: https://www.selenium.dev/documentation/webdriver/bidi/
- Python API: https://www.selenium.dev/selenium/docs/api/py/

## Project and Versions

- Selenium Repository: https://github.com/SeleniumHQ/selenium
- Python Selenium Package: https://pypi.org/project/selenium/

## Further Reading

- [[Python]]
- [[HTML]]
- [[CSS]]
- [[Javascript]]
- [[Docker]]
- [[git]]
