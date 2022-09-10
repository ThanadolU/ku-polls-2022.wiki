## Goal
A working web app that displays poll questions, allows a visitor to view and vote on the polls. The application will display the accurate number of the current votes on the poll.

## Feature
Display a page showing a list of current poll questions.
Each poll question has a publication date (starting date) and the question is not shown before the starting date.
Each poll question has a link to a page displaying the question and a list of choices. A visitor can select a choice and press a button to submit a vote. His vote is recorded.
After voting, a visitor can see the total votes for each choice on a poll question.
Poll questions and choices are saved to a database.
Poll questions are created using the admin interface (no custom interface yet).

## Milestone
* Application shows a list of active polls and allows voting on each poll.

## Tasks
All tasks should be recorded on [Project Board for Iteration 1](https://github.com/ku-polls-example/ku-polls/projects/1).

1. Create a task board on Github for this iteration, and enter tasks.
2. Create a polls application with Question and Choice model classes (Tutorial part 2).
3. Design the UI and navigation.
   * home page (index) displays a list of poll questions with links to each question
   * question detail page displays poll question and list of choices with a way of selecting a choice
   * results page displays vote totals for a particular question, with navigation links
4. Implement the view for home page and start of question detail page (Tutorial part 3)
5. Implement a web form for question detail page, and back-end to handle the form submission and record a vote (Tutorial part 4)
6. Write Unit Tests (Tutorial part 5)
7. Add CSS styling (Tutorial part 6)

## Acceptance Criteria
1. Application runs and displays a list of current poll questions.
2. User can select a poll question, see a list of choices, select a choice, and submit his choice. His selection is added to the "vote" count for the selected choice.
3. After user submits his choice, application shows vote totals for each answer to a question.
4. Application passes all unit tests.
5. All navigation links work correctly.
6. Application has some CSS styling and text is easy to read.
7. Application has at least 2 interesting questions. No dumb questions like "What's up?", "How do you feel?".
8. All code committed to Github on iteration1 branch and merged into master.

## Retrospective
### What went right?
following the tutorial step by step.

### What went wrong?
I forgot to create an iteration1 branch. 

### What has been learned?
I understand what each command does, but the tutorial doesn't explain it in depth.
So, I think in terms of learning, I didn't learn much.