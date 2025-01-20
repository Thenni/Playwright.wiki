 ** IDE & Node:**  
    **IDE - VS code(preferred)** - https://code.visualstudio.com/

    **Node package - npm **- https://nodejs.org/en/download/prebuilt-installer

**Playwright Installation:**

    npm init playwright@latest
    
**Running Tests:**

npx playwright test  ->	Runs the end-to-end tests.

npx playwright test --ui  ->  starts the interactive UI mode

npx playwright test --project=chromium  ->  Runs the tests only on Desktop chrome

npx playwright test example  ->  Runs the tests in a specific file