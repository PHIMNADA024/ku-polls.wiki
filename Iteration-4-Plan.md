# KU Polls Iteration 4 Plan

## Goal
The objective of this iteration is to produce a high-quality app that others can install and run effortlessly.

## Milestone
1. Display all published polls, sorted by date (newest to oldest).
2. Automate testing using GitHub Actions.
3. Review and clean up poll questions and choices.
4. Create data fixtures for Questions, Choices, Votes, and Users.
5. Generate a release candidate and request peer reviews.
6. Resolve peer-reviewed issues and prepare a final release.

## Features
* The app will display all published polls, sorted by date from newest to oldest.
* GitHub Actions will automate unit testing with Python 3.11, using environment variables for testing.
* Poll questions and choices will be reviewed for clarity and sufficiency.
* The README.md will be updated with installation details, and an Installation.md file will guide setup.
* Code quality will be ensured using flake8, with exceptions for certain files and line lengths.
* Data fixtures will be created for polls, votes, and users, and can be loaded individually or together.
* A release candidate will be tagged and peer-reviewed before final deployment.
* All issues will be resolved, and the final release (v1.0.0) will be tagged and published.

## Acceptance Criteria
* All published polls are listed and correctly sorted by date.
* GitHub Action automates unit tests successfully.
* Poll questions and choices are clear and well-formulated.
* README.md and Installation.md are updated and installation instructions are tested.
* Code passes flake8 checks with allowed exceptions.
* Data fixtures are created and can be loaded successfully.
* All peer review issues are resolved.
* A final release (v1.0.0) is tagged and published on GitHub.