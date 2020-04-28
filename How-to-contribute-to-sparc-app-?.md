### What kind of git workflow(s) do we expect developers to follow?
[Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)

### Who will review Pull Requests (PR)?
PRs are reviewed by peers. At least one reviewer approval is necessary for a PR to be merged.

### What are the criteria for a PR to be accepted?
- Pass CI, which is setup to run the tests via `yarn test`
- Approved by one or more contributors

### What are the requirements for tests?

### What is the minimum level of documentation required?

### Is there any code style guide?
- [ESLint - Recommended](https://eslint.org/docs/rules/)
- [Vue - Recommended](https://eslint.vuejs.org/rules/)
  - [Editor integration](https://eslint.vuejs.org/user-guide/#editor-integrations)
- [Prettier - Recommended](https://prettier.io/docs/en/integrating-with-linters.html#recommended-configuration)

Not currently enforced, but Blackfynn is currently running lint on save. These could be automatically enforced by Git Hooks.

### How do we check coverage of tests?
- [Heroku](https://dashboard.heroku.com/pipelines/a96bf9c8-d231-4eaa-9524-b3a04bd3d6bc/tests/35)

### How is staging managed?
Code is automatically deployed to staging when merged to `master` on Heroku. Staging also shows draft content in Contentful.

### How should a developer test their code prior to submitting a PR?
Tests can be written with [Vue Test Utils](https://vue-test-utils.vuejs.org/)

A developer can use the following steps and commands to ensure quality and working code.
1. Run locally and ensure the feature works as intended
2. Lint via `yarn lint`
3. Run unit tests via `yarn test`

### Should a PR be created at the start of a tranche of work or the end?
- A feature branch is typically created at the beginning of the work, and a PR is created at the end when ready to be reviewed and merged.

### How should github issues be used vs Wrike tickets (especially given the closed Wrike tickets vs the openness of the code itself)