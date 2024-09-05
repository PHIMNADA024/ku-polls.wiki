# KU Polls Iteration 3 Plan

## Goal
Enhance the KU Polls system by introducing user authentication for voting, improving the user experience with consistent login/logout links and visual confirmation after voting, and implementing event logging for better tracking of key actions.

## Milestone
1. User authentication required for voting.
2. Visual confirmation of votes.
3. Consistent login/logout links across all pages.
4. Event logging for login, logout, vote submission, and failed login attempts.

## Features
* Require users to log in to vote or change their votes.
* Allow users to change their votes during the voting period, with the previous vote displayed upon revisiting.
* Display a message confirming the vote submission.
* Add "Login" and "Logout" links in the same location across all pages.
* Log important events such as login, logout, failed login, and vote submissions.

## Acceptance Criteria
* Only authenticated users can vote or change their votes.
* A user can see their previous vote and change it within the voting period.
* Visual confirmation of vote submission is displayed.
* Login/logout links appear consistently across all pages.
* Logging captures relevant user actions (login, logout, vote submission, etc.), including user IP addresses for login/logout and user details for vote submissions.