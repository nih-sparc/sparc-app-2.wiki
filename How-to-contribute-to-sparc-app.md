### Where do I see the issues being worked on?
SPARC app uses Wrike for the project management. In order to contribute, a developer should reach out to the SPARC team by sending an email to support@sparc.science. Alternatively, you may suggest changes, submit a feature request or report a bug using this [feedback form](https://sparc.science/contact-us?type=feedback) on SPARC portal to contact us.
### What kind of git workflow(s) do we expect developers to follow?
[Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)

### Who will review Pull Requests (PR)?
PRs are reviewed by peers. At least one reviewer approval is necessary for a PR to be merged.
If you're unsure who to ask for a review, pick at least two people from the contributors list that have contributed recently: https://github.com/nih-sparc/sparc-app/graphs/contributors 
If you cannot select a reviewer, you probably need to be added to the nih-sparc organization in github. To do so, you can contact support@sparc.science

### What are the criteria for a PR to be accepted?
- Pass CI, which is setup to run the tests via `yarn test`
- Approved by one or more contributors

### Questions that each PR should be able to answer include but are not limited to:
- Does this code meet the existing project's coding style and/or standards?
- Does the project have the necessary unit and/or integration tests written?
- Is there documentation capturing how to regression test this feature?
- Does this code impact any existing modules and/or tests?
- Are performance benchmarks required?
- How will data flows be validated?
- Does this require any updates to existing architecture designs?

### What are the requirements for tests?
The tests should at a minimum ensure that the acceptance criteria are met and demonstrate it clearly.

### Is there any code style guide?
- [ESLint - Recommended](https://eslint.org/docs/rules/)
- [Vue - Recommended](https://eslint.vuejs.org/rules/)
  - [Editor integration](https://eslint.vuejs.org/user-guide/#editor-integrations)
- [Prettier - Recommended](https://prettier.io/docs/en/integrating-with-linters.html#recommended-configuration)

Not currently enforced, but Pennsieve is currently running lint on save. These could be automatically enforced by Git Hooks.

### How do we check coverage of tests?
- [Heroku](https://dashboard.heroku.com/pipelines/a96bf9c8-d231-4eaa-9524-b3a04bd3d6bc/tests/35) (Inactive)

### How is staging managed?
Code is automatically deployed to staging when merged to `master` on Heroku. Staging also shows draft content in Contentful.
The staging site can be found in this [link](https://staging.sparc.science/).

### How should a developer test their code prior to submitting a PR?
Tests can be written with [Vue Test Utils](https://vue-test-utils.vuejs.org/)

A developer can use the following steps and commands to ensure quality and working code.
1. Run locally and ensure the feature works as intended
2. Lint via `yarn lint`
3. Run unit tests via `yarn test`
4. (Optional) Deploy on an externally accessible instance and provide an URL for other developers to test out the new features or bug fixes.

### Should a PR be created at the start of a tranche of work or the end?
- A feature branch is typically created at the beginning of the work, and a PR is created at the end when ready to be reviewed and merged. For features/bug fixes that requires more attentions, a pull request can be opened as draft in the middle of the development which would allow more developers to involve in the development.

### How should github issues be used vs Wrike tickets (especially given the closed Wrike tickets vs the openness of the code itself)
We currently do not use github ticket system. If feedback is provided through github, we will create a ticket in wrike and maintain open communication on the github ticket. 

### How do I get the environment variables needed to run the project?
To receive the set of environment variables, send an email with your public GPG key to ericgauzens@hotmail.com and you'll receive an encrypted file containing them.

### Useful links
- [Portal documentation](https://docs.sparc.science/)
- [Pennsieve documentation](https://docs.pennsieve.io/)
