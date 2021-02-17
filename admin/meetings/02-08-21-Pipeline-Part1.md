# CI/CD Pipeline Phase 1 & Sprint 1 Starts

##### Team: Powell's Owls | Group 33

### Overview
| Date       | Time         | Type of Meeting   | Where   |
| ---------- | ------------ | ----------------- | ------- |
| 02/08/2021 | 12:30pm PST  | Recap & Planning  | Zoom    |


### Agenda
- Go over Sprint #1
  - explain features that need clarification
  - explain how features are split into issues
    - Chad said issues are too big so either make smaller or figure out internal sub-topic documentation (like in a thread)
  - go over tags per issue (e.g. "Normal Feature")
    - Keep issues as is but use a task lits/progress bar
    - Splitting it up smaller would make it too difficult to keep track of what is related
- Go over doc and main branches
  - Accept issues -> Pull Request (Not on the main branch) -> set Label & Steven or Nicole will look over the code and approve or send back for review
  - Main branch will be updated daily/weekly depends on what is needed
  - Nicole and Steven will be going over previous commits and combining them
- CI/CD Pipeline Task:
  - explore the following concepts:
    - linting and code style enforcement (may happen in pipeline and/or in editor)
      - Done, Will run when you try to push to a branch. Will not run when pushing to the main branch
    - code quality via tool  (ex. Codeclimate, Codacy, etc.)
      - Done
    - code quality via human review (ex. Pull Requests)
      - Already set up with Github setting
    - unit tests via automation (ex. Jest, Tape, Ava, Cypress, Mocha/Chai, etc.)*
      - In progress
    - documentation generation via automation (ex. JSDocs)
      - Almost done need slight modfication
  - turn in the following items (**in Project WIKI**):
    - a diagram of your phase 1 build pipeline
      - Push Code to a Branch
        -  Codacy - Scans through code and looks for which line are commented
        - Linter - Syntax and Style Checking
        - JSDocs - Generates HTML file to see functions & methods
        - Jest - Unit test for javascript file. Need to specify what test needs to be ran (possibily in a package.json file)
      - Pull Request (Wait for all the test to finish)
        - Add label - PR: Needs Review
          - Someone else checks the Pull Request
            - If needed, add comments and set label - PR: Reviewed with Comments
              - Sent back to writing code stage
            - If code is fine
              - Label - PR: Ready to Merge
                - Original Coder merges the changes with main
     - Written Documentation
        - Push to a seperate branch
          - Linter to check style and syntax
            - Once a day, merge Doc with main branch
    - a short 2 page status on the pipeline in terms of what works and what doesn't
    - a no more than 2 min video demonstration of the pipeline
- Exploratory Programming - Break down issues in subtask
  - Grid/Flex Box - Steven & Felix (Everyone)
  - About Page - Lulu & Richard
  - Finish button - Vy & Michael
  - Background color for each mode - Nicole & Lulu
  - Sidebar for settings - Brandon & Bryant
  - Timer & Button - Everyone
  - Label for Modes - Lulu & Richard
  - CI/CD Pipeline Phase 1 - Bryant
  
  

### Attendance
- [X] Michael Donaldson
- [X] Richard Duong
- [X] Brandon Liu
- [X] Bryant Shao
- [X] Steven Steiner
- [X] Nicole Trappe
- [X] Vy Truong
- [ ] Felix Zhang
- [X] Lulu Zhu

