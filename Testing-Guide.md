## Cypress & Jest Tests

### Quick Commands
- `jest_test` - run Jest tests
- `jest_coverage` - display Jest coverage
- `cypress_test` - run Cypress tests
- `cypress_start` - open Cypress UI

### Part 1: Setup
- Check that you have npm installed `npm -v`, if not install it: https://www.npmjs.com/get-npm
- Pull from `main` and check that you see a folder called **testing** with 2 sub-folders: **jest** and **cypress**
- You should see a number of tests already in the **cypress** folder: `test-pomo-finish.js`, `test-pomo-info.js`, `test-pomo-settings.js`, `test-pomo-timer.js`
- If you are working on **finish**, **info**, **settings**, or **timer**, add your tests to those above files

### Part 2: Writing Cypress Tests
- Open the page (*already included in above files*)
```javascript
describe("Open Page", () => {
    it("Opens index.html", () => {
        cy.visit('./source/index.html')
    });
});
``` 
