This page describes the process how new features are added to production state services.

![https://github.com/koulutuksenpilvivayla/pilvivayla-development/blob/master/images/adding-new-feature2.png?raw=true](https://github.com/koulutuksenpilvivayla/pilvivayla-development/blob/master/images/adding-new-feature2.png?raw=true)

Lisää kuvaan "cleanup code and document it" ennen githubiin vientiä.

### Feature story card

Is based on information provided at kysy.pilvivayla.fi service by any of the users. They start a new request at the kysy.pilvivayla.fi service by selecting category "Ominaisuus". This process is descibed in details in another page.

### Tests are written

We use tests driven development methodology. Tests first, then code. All tests are written with XXXXX tools. That part of the process is described in here[LINK].

### Implementation

After tests have been created, it's time to implement feature in code.

### Tests executed

All the tests are executed during the night and test results are published at [ADDRESS HERE]

If success, code is added to public Github repository. If failure, refactoring and tests again until we have success (given that tests are valid).

### Code added to production

In the final phase, code is added to given production state service. This is done manually by pulling the changes from github and resrtarting service. In the future this should be automated with release management service some sort of.

## Github Feature workflow

We use feature workflow for development: [https://www.atlassian.com/git/workflows#!workflow-feature-branch]

Steps:

1. Start a feature branch: 'git checkout -b my-new-cool-feature master'
2. Develop, add files, make commits
3. Push the feature to central repo: 'git push -u origin my-new-cool-feature'
..* CI(Jenkins) runs tests against dev-branch
..* Jenkins informs the developer about success/failure, email? TBD
..* 'git push' works now for extra commits for the feature if needs fixing
4. Make **pull request** in Github to propose new feature
5. Team discussion about the new feature
6. Changes and code cleanup if needed
..* 'git push' the code cleanup
..* If success, Jenkins merges the new feature to master, else inform the lead developer about the failure
