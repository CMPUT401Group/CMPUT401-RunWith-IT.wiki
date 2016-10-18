# Introduction
These section should serve as a guideline. This is not to be followed strictly. Feel free to modify this.

# Workflow
At least for the **analytic-engine** there are the following branches in this repo:

1. **dev:** push here first. The purpose is to not "muck up" the **main** branch. When pushed, jenkins will run **analytic-engine-unit-tests-dev** test. If your test pass, merge it to main.
2. **main:** If it passed in **dev**, that means your commit works in our environment and passed all tests. Go ahead and integrate it in main.

