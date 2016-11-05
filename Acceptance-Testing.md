# Introduction
This project utilize [chimp.js](https://chimp.readme.io/) since it allows us to use javascript/jasmine syntax instead of the traditional behat. This makes the already steep learning curve less steep and the quality of the acceptance test is actually improved, due to less redundancy of information (we are allowed to use variables as opposed to behat). Chimp.js wraps many package, among of which is selenium, which makes the setting up of the acceptance testing easier.

# Acceptance Test
## UC 1.1: Marking Failures. See the [file](https://github.com/CMPUT401Group/analytic-engine-app/blob/master/features/threshold-marking-spec.js) for implementation:

Base Case:

1. Login as admin.
2. Go to threshold page.
3. Ensure that "Threshold Patterns" is visible.

Marking Failure:

1. Login as admin.
2. Go to threshold page.
3. Go to /dashboard/db/analytic-engine-home-copy
4. Click and drag horizontally in the "Analytic Graph Panel".
5. Unclick.
6. A context menu shoudl pop-up.
7. Click "Mark Threshold".
8. Another popup should appear.
9. Click "Ok".
10. Go to threshold page.
11. A new rule should be added.