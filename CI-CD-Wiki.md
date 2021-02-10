# CI/CD Pipeline Phase 1 Status
1. Linting and code style enforcement (Using super-linter)
    - Triggers on all pushes, and pull requests to main
    - Does syntax and style checking for HTML, CSS, JS
    - User must manually make any fixes that super-linter catches
    - STATUS: Done

2. Code quality (Using Code Inspector)
    - ISSUE: CAN’T BE USED ON PRIVATE REPO WITHOUT UPGRADING
    - Already tested on Bryant’s personal public repo
    - Triggers on all pushes except on the docs branch, and pull requests to main.
    - Scans through code to determine code quality with metrics such as defect ratios, # of long/complex functions, etc.
    - STATUS: Not yet implemented due to paywall, but functionality already verified on a separate, public repo. Looking into other free code quality tools, changing repo to public, or asking for a free education upgrade.

3. Code quality via human review
    - Triggers when trying to merge with main
    - Coder requests a PR and tags their request as  PR: Needs Review.
    - Another individual in the group--the reviewer--will review the request
    - If the reviewer sees no issues, they can approve the request by changing the label to  PR: Ready to Merge. 
    - If they see bugs/issues they can add comments overall or line-by-line and change the label to  PR: Reviewed with Comments.
    - The coder will receive an email notifying them of the change in status of their PR
    - If it was approved, they can change the label to PR: Ready to Merge and initiate the merge themselves
    - If comments were added, they need to modify the code and start the PR over
    - STATUS: Done

4. Unit tests (Using Jest)
    - Triggers on all pushes except on the docs branch, and pull requests to main
    - User must first write unit tests with the format nameGoesHere.test.js.
    - Finds and runs all Javascript unit tests and reports back pass/fail and code coverage
    - STATUS: Done

5. Documentation (Using JSDocs)
    - Triggers on pull requests to main to minimize # of commits, because a commit is needed in the pipeline to save the generated documentation.
    - User needs to manually comment Javascript code according to JSDocs requirements
    - Scans through Javascript files, automatically generating clean documentation for commented functions and classes that is easily accessible and understandable by the team
    - STATUS: Done

Workflow Diagram:\
![CI/CD Diagram](https://github.com/ntrappe/cse110-w21-group33/blob/main/specs/ci_cd_docs/CI-CD%20Phase%201%20Diagram.png)

Demo Video:\
[Demo Video](https://github.com/ntrappe/cse110-w21-group33/blob/main/specs/ci_cd_docs/PipelineDemo.mp4)
