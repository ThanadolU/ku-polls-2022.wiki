# Goal
When the poll has an end date. When the poll ended. it cannot be voted.

# Features
In the Question class, add an end_date attribute that is the ending date for voting.
* In the Question class, add an end_date attribute.
* In the Question class, add two methods:
  * `is_published` returns True if the current date is on or after the question’s publication date. Use local date/time, not UTC!
  * `can_vote` returns True if voting is allowed for this question
  * modify your views code to use these methods instead of directly testing `question.pub_date >= something`.
* Improve navigation between pages.
  * On the polls detail page, add a “Back to List of Polls” link so a person can go back without voting.
  * On the voting results page, also add a “Back to List of Polls” link (use the same text message as above). Remove the “Vote again” link – a visitor should get only one vote per question!
  * You can use any intuitive text or icon instead of “Back to List of Polls”. Just be consistent.
* Improve the appearance of the voting results page.
  * Make the votes align in a column and omit the word “votes” after the count (redundant).
  * Remove the bullets.

# Milestone
* Each poll has an end date and polls are closed after that date.
* Admin can modify end date.

# Acceptance Criteria
* All hyperlinks must not get an error.
* visitor can answer the polls and the answer will be saved in the database
* Polls must be sorted by creation date.
* When the poll end user can't vote it.
* Have a vote and result button on each poll.
* When the poll is not available user can't vote.

# Retrospective
## What went right?
The program has features that I want and merged successfully into the main branch.

## What went wrong?
While doing this work, I think I do not understand Django syntax clearly. This made the coding process take longer than expected.

## What I learned?
I learned how to redirect to other pages.