## Cypress & Jest Tests

### Quick Commands
- `npm run jest_test` - run Jest tests
- `npm run jest_coverage` - display Jest coverage
- `npm run cypress_test` - run Cypress tests
- `npm run cypress_start` - open Cypress UI
- `npm i` - install dependencies

---

### Part 1: Setup
- Check that you have npm installed `npm -v`
  - If not, install it: https://www.npmjs.com/get-npm
- Pull from `main` and check that you see a folder called **`testing`** with 2 sub-folders: **`jest`** and **`cypress`**
- You should see a number of tests already in the **cypress** folder: `test-pomo-finish.js`, `test-pomo-info.js`, `test-pomo-settings.js`, `test-pomo-timer.js`
- If you are working on **finish**, **info**, **settings**, or **timer**, add your tests to those above files

---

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

### Part 2B: Calling Functions in Cypress
- In your main JS file, like `storage.js`, add the `export` label to the functions you want to test
```js
// storage.js
let my_num = 0;

export function setNum(num) {
    my_num = num;
}
export function getNum() {
    return my_num;
}
export function helloWorld(hi) {
    return hi + " " + "World";
}
```
- In the tester file, like `test-storage.js`, first import the functions you'll call
- Then, to call a function, pass in params, or test return values use `cy.wrap(subject, options)` and `.invoke(functionName)` / `.invoke(functionName, args...)`
```js
import { setNum, getNum, helloWorld } from '../../source/storage'

// pass in string to helloWorld and return values
cy
    .wrap({ hw: helloWorld })
    .invoke('hw', 'Hello')
        .should('be.eq', 'Hello World')  // match
// use a setter function then check the getter function
cy
    .wrap({ sn: setNum })
    .invoke('sn', 10)
    .wrap({ gn: getNum })
    .invoke('gn')
        .should('be.eq', 10)
```

---

### Part 3: Running Cypress Tests
#### Locally
- Open VSCode in **source** folder
- Launch LiveServer with `index.html` file
- `npm i`
- `npm run cypress_start`
- **Potential Errors**:
  - If your terminal cannot find `npm`, check that you have it installed with `npm -v`
  - If your terminal cannot find `cypress_start`, check that you have all the `.json` files
  - If Cypress isn't showing the HTML timer but folders, re-open VSCode in the **source** folder (you have the wrong root)

#### Github
- `git push origin [branch-name]`
- Open **[Actions](https://github.com/ntrappe/cse110-w21-group33/actions)**
- Two things should be running: **`Lint Code Base`** and **`Test Code Base`**
- Once workflow is done, open up its **`Test Code Base`** run
- Click **`Test Code Base Run`** (has a green check mark or red 'x')
- Click **`Run Jest and Cypress`**
- Scroll down and for your test you should see something like:
```js
Running:  test-pomo-info.js                                                               (2 of 4)

  Open Page
    ✓ Opens index.html (158ms)

  Find Info Elements
    ✓ Get element ('Info')

  Check Initial State of Elements
    ✓ Check that element says Info

  3 passing (221ms)

  (Results)
```
