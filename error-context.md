# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: todo-demo.spec.js >> test to-do app @sanity
- Location: tests\todo-demo.spec.js:3:5

# Error details

```
Error: expect(locator).toHaveCount(expected) failed

Locator:  locator('.todo-list li')
Expected: 2
Received: 1
Timeout:  5000ms

Call log:
  - Expect "toHaveCount" with timeout 5000ms
  - waiting for locator('.todo-list li')
    14 × locator resolved to 1 element
       - unexpected value "1"

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - complementary [ref=e2]:
    - generic [ref=e3]:
      - heading "React" [level=3] [ref=e4]
      - generic [ref=e5]:
        - heading "React" [level=5] [ref=e6]
        - link "Source" [ref=e7] [cursor=pointer]:
          - /url: https://github.com/tastejs/todomvc/tree/gh-pages/examples/react
        - heading "TypeScript + React" [level=5] [ref=e8]
        - link "Demo" [ref=e9] [cursor=pointer]:
          - /url: https://todomvc.com/examples/typescript-react
        - text: ","
        - link "Source" [ref=e10] [cursor=pointer]:
          - /url: https://github.com/tastejs/todomvc/tree/gh-pages/examples/typescript-react
    - separator [ref=e11]
    - blockquote [ref=e12]:
      - paragraph [ref=e13]: “ React is a JavaScript library for building user interfaces. You compose UI from function components and describe state with hooks; React handles the rendering and keeps the UI in sync as state changes. The modern ecosystem (createRoot, Suspense, Server Components) builds on the same component model. ”
      - link "React" [ref=e15] [cursor=pointer]:
        - /url: http://facebook.github.io/react
    - separator [ref=e16]
    - heading "Official Resources" [level=4] [ref=e17]
    - list [ref=e18]:
      - listitem [ref=e19]:
        - link "Quick Start" [ref=e20] [cursor=pointer]:
          - /url: https://react.dev/learn
      - listitem [ref=e21]:
        - link "API Reference" [ref=e22] [cursor=pointer]:
          - /url: https://react.dev/reference/react
      - listitem [ref=e23]:
        - link "Philosophy" [ref=e24] [cursor=pointer]:
          - /url: https://petehuntsposts.quora.com/React-Under-the-Hood
      - listitem [ref=e25]:
        - link "React Community" [ref=e26] [cursor=pointer]:
          - /url: https://react.dev/community
    - heading "Community" [level=4] [ref=e27]
    - list [ref=e28]:
      - listitem [ref=e29]:
        - link "ReactJS on Stack Overflow" [ref=e30] [cursor=pointer]:
          - /url: https://stackoverflow.com/questions/tagged/reactjs
    - generic [ref=e31]:
      - separator [ref=e32]
      - emphasis [ref=e33]:
        - text: If you have other helpful links to share, or find any of the links above no longer work, please
        - link "let us know" [ref=e34] [cursor=pointer]:
          - /url: https://github.com/tastejs/todomvc/issues
        - text: .
  - generic [ref=e35]:
    - generic [ref=e36]:
      - heading "todos" [level=1] [ref=e37]
      - textbox "New Todo Input" [ref=e38]:
        - /placeholder: What needs to be done?
    - main [ref=e39]:
      - generic:
        - checkbox "❯ Toggle All Input" [ref=e40]
        - generic: ❯ Toggle All Input
      - list [ref=e41]:
        - listitem [ref=e42]:
          - generic [ref=e43]:
            - checkbox [ref=e44]
            - generic [ref=e45]: Go for walk
            - button "Delete todo" [ref=e46]: ×
    - generic [ref=e47]:
      - generic [ref=e48]: 1 item left!
      - list [ref=e49]:
        - listitem [ref=e50]:
          - link "All" [ref=e51] [cursor=pointer]:
            - /url: "#/"
        - listitem [ref=e52]:
          - link "Active" [ref=e53] [cursor=pointer]:
            - /url: "#/active"
        - listitem [ref=e54]:
          - link "Completed" [ref=e55] [cursor=pointer]:
            - /url: "#/completed"
      - button "Clear completed" [ref=e56] [cursor=pointer]
  - contentinfo [ref=e57]:
    - paragraph [ref=e58]: Double-click to edit a todo
    - paragraph [ref=e59]: Created by the TodoMVC Team
    - paragraph [ref=e60]:
      - text: Part of
      - link "TodoMVC" [ref=e61] [cursor=pointer]:
        - /url: http://todomvc.com
```

# Test source

```ts
  1  | import { test, expect } from '@playwright/test';
  2  | 
  3  | test('test to-do app @sanity', async ({ page }) => {
  4  |   await page.goto('https://todomvc.com/examples/react/dist/');
  5  |   await page.getByTestId('text-input').click();
  6  |   await page.getByTestId('text-input').fill('Buy Grocery');
  7  |   await page.getByTestId('text-input').press('Enter');
  8  |   await page.locator('html').click();
  9  |   await page.locator('html').click();
  10 |   await page.getByTestId('text-input').click();
  11 |   await page.getByTestId('text-input').click();
  12 |   await page.getByTestId('text-input').press('ArrowLeft');
  13 |   await page.getByTestId('text-input').press('ArrowLeft');
  14 |   await page.getByTestId('text-input').click();
  15 |   await page.getByTestId('text-input').click();
  16 |   await page.getByTestId('text-input').fill('Go for walk');
  17 |   await page.getByTestId('text-input').press('Enter');
  18 |   await page.getByTestId('text-input').click();
  19 |   await page.getByTestId('text-input').fill('Rest');
  20 |   await page.getByTestId('text-input').press('Enter');
  21 |   await page.getByTestId('text-input').click();
  22 |   await page.getByTestId('text-input').fill('Play');
  23 |   await page.getByTestId('text-input').press('Enter');
  24 |   await page.getByRole('listitem').filter({ hasText: 'Rest' }).getByTestId('todo-item-toggle').check();
  25 |   await page.getByText('Buy Grocery').click();
  26 |   await page.getByRole('listitem').filter({ hasText: 'Buy Grocery' }).getByTestId('todo-item-toggle').check();
  27 |   await page.getByRole('link', { name: 'Active' }).click();
  28 |   await page.getByRole('link', { name: 'Completed' }).click();
  29 |   await expect(page.getByRole('link', { name: 'All' })).toBeVisible();
  30 |   await page.getByRole('link', { name: 'All' }).click();
  31 |   await page.getByRole('listitem').filter({ hasText: 'Play' }).getByTestId('todo-item-toggle').check();
  32 |   await page.getByRole('link', { name: 'Active' }).click();
  33 |   await page.getByTestId('todo-item-label').click();
  34 |   await page.getByTestId('todo-item-label').click();
  35 |   await expect(page.getByTestId('todo-item-label')).toContainText('Go for walk');
> 36 |   await expect(page.locator('.todo-list li')).toHaveCount(2);
     |                                               ^ Error: expect(locator).toHaveCount(expected) failed
  37 | });
```