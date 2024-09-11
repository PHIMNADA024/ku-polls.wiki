# KU Polls Requirements

## Functional Requirements
1. User can view a list of active polls and their details through a simple web interface.
2. User can submit a vote on any poll during its polling period after authenticating.
3. User can view and modify their vote during the polling period.
4. User can view poll results at any time after the poll starts.
5. Admin can create polls with multiple choice questions and optional start/end dates.
6. Admin can manage polls and view aggregated poll results.
7. Admin can manage users and poll data by importing data from files.
8. Admin can update user authentication settings, including enabling optional KU login restrictions.
9. Users redirected to polls index with an error message if voting is not allowed.
10. Users receive an error message if they attempt to vote on a closed poll.
11. Users must authenticate to submit or change a vote.
12. Users can change their vote during the polling period, with the previously selected choice displayed.
13. Login and logout links are consistently displayed on all pages.
14. Users receive a confirmation message after successfully submitting a vote.
15. All published polls are listed and sorted by date, from newest to oldest.

## Non-Functional Requirements
1. Admin can separate sensitive configuration data from the source code.
2. Admin can ensure platform compatibility by running tests on different operating systems.
3. Configuration data externalized using python-decouple.
4. Admin can automate testing using GitHub Actions, ensuring tests are run in a Python 3.11 environment.