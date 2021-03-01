## Cypress & Jest Tests

### Quick Commands
- `jest_test` - run Jest tests
- `jest_coverage` - display Jest coverage
- `cypress_test` - run Cypress tests
- `cypress_start` - open Cypress UI

### Part 1: Setup
- Check that you have npm installed `npm -v`
  - If not, install it: https://www.npmjs.com/get-npm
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
- Find elements of that component (*already included in above files*)
  - **Note**: make sure to include `{ includeShadowDom: true }` whenever working with DOM 
  - **Note**: do not use `find`, use `get`
```javascript
describe('Find Elements', { includeShadowDom: true }, () => {
    // Find element by TYPE (e.g. 'p')
    it('Get element X', () => {
        cy.get('p');
    });
    // Find element by ID
    it('Get element X', () => {
        cy.get('#id-name');
    });
    // Find element by CLASS
    it('Get element X', () => {
        cy.get('.class-name');
    });
});
```
- Test text/labels
  - Check text/labels by content
    ```javascript
    it('Mode should be \'Work\'', () => {
      cy.get('#mode').then(($el) => {
        expect($el).to.contain('WORK');
      });
    });
    ```
  - Check text/labels by class changes
    ```javascript
    it('Mode should be \'Work\'', () => {
      cy.get('#mode').then(($el) => {
        expect($el).to.have.attr('class', 'work');
      });
    });
    ```
- Test buttons
  - Test with the `click()` function
    ```javascript
    it('Button toggles when Start clicked', () => {
      cy.get('#button').click();
      cy.get('#button').then(($el) => {
        expect($el).to.have.attr('class', 'reset');
      });
    });
    ```
- Test UI changes for color: TBD

### Part 3: Running Cypress Tests
#### Locally
- `npm i`
  - If error that cannot find command, check:
    - `npm -v` => make sure `npm` is installed 
    - make sure you have all the `.json` files that `main` does
- Open VSCode in `source` folder
- Open LiveServer with the `index.html` file
  - If you don't have LiveServer, install the extension: https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer
- `npm run cypress_start`
  - Cypress application should launch 
- Navigate to your test (e.g. `test-pomo-timer.js` and click it to run)

#### Github
  
