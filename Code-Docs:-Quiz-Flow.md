# Structure
The quiz flow consists of the following pages and their order:

<img width="355" height="461" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/f0ada962-bd05-4d9c-baca-45d8e474e77f" />

## `landing.php`
This is the entry point of the quiz flow. It is where all non-users log in and register a session. It accepts a token, an identifier used to derive which quiz is being taken.

The page may error out whenever the quiz cannot be accessed (ex. quiz hasn't opened yet, quiz's end time has passed).

Once a session has been established, the user is then redirected to `start.php`.

## `start.php`
This page directly follows `landing.php` and is where the attempt is initialized. This page does not contain output HTML, but rather serves as separation of code between logging in and setting up the attempt.

The page may error out when the non-user can no longer access the quiz (ex. max attempts reached)

## `attempt.php`
This page is where the attempt is performed.

Users may answer the quiz in this page. Information such as the quiz timer and log in status is displayed.

Whenever the user has active attempts (`state = inprogress`), the user is always redirected to this page.

This page works in conjunction with `summary.php` to be able to save attempt answers and review the status of the attempt.

## `summary.php`
This page is where the attempt is summarized into a table and serves as a confirmation for submitting the attempt.

It lets the user go back to `attempt.php` whenever the user forgets to answer a question.

Once the user feels satisfied with their attempt, they may submit the response and will be redirected to `review.php`.

## `review.php`
The final page of the quiz flow. This allows users to review their answers and their appropriate grade.

After this, the user can then exit and log out of their session.