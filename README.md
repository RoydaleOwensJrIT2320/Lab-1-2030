# Tri-C IT 2030 – ASP.NET

## Lab 1 – First ASP.NET Application

### Description and Instructions

In this lab, you will modify the Chapter 3 sample application from the textbook and add additional functionality to it. Using the finished application from the chapter, you will:

- **Part 1:** Modify the existing model to remove the Name property and replace it with two new properties, First Name and Last Name
  - You will use the same validation on these two properties that existed on the Name property
  - You will modify the RSVP input form to replace the Name input with two new inputs, First Name and Last Name
  - You will replace the display of Name to display both First Name and Last name on the Thanks view
  - You will display First Name and Last Names as columns on the ListResponses and ListDeclines views (see below for information on ListDeclines as this was not in the original project)
  - ![Example of displaying ListResponses and ListDeclines](/../main/Screenshots/1.png?raw=true )
  - ![Example of displaying ListResponses and ListDeclines](/../main/Screenshots/2.png?raw=true )
- **Part 2:** Create a new view, ListDeclines, and corresponding method on the Home controller to support viewing the list of individuals that have declined the RSVP
  - In the original project, the ListResponses view only shows records from individuals that have said “Yes” to the RSVP
  - You will create a view that will display any user that said “No” to the RSVP
  - The format and page should look identical to the ListResponses RSVP
  - Hint: You will need to alter the filtering logic in your new ListDeclines method on the Home controller to support showing individuals that have said “No” to the RSVP
  - ![Example of displaying ListResponses and ListDeclines](/../main/Screenshots/3.png?raw=true )
- **Part 3:** Build support for navigating around the website without hitting the browser’s back button
  - In the current page, you must hit the back button in the browser to navigate back to the RSVP page, and you cannot view the RSVP responses without adding another RSVP response
  - You will allow for easier navigation by adding to the following views:
    - RsvpForm view:
      - Link to ListResponses
      - Link to ListDeclines
    - Thanks view:
      - Link to RsvpForm
      - Link to ListResponses
      - Link to ListDeclines
    - ListResponses view
      - Link to RsvpForm
      - Link to ListResponses
      - Link to ListDeclines
    - ListDeclines view
      - Link to RsvpForm
      - Link to ListResponses
      - Link to ListDeclines
  - ![Navigation examples](/../main/Screenshots/4.png?raw=true )

### Rubric

Your code will be graded using the following rubric

| Assignment Part    | Points Possible    | Excellent     | Average     | Poor    | No Score    |
| ------------------ | ------------------ | ------------- | ----------- | ------- | ----------- |
| Part 1             | 10                 | 10            | 7           | 2       | 0           |
| Part 2             | 10                 | 10            | 7           | 2       | 0           |
| Part 3             | 10                 | 10            | 7           | 2       | 0           |

The terms in the rubric are defined as:

- **Excellent:** Code works as described in the description AND all comments and instructions in the description are addressed AND code compiles without errors.
- **Average:** Code works somewhat as described in the description AND most comments and instructions in the description are addressed AND code compiles without errors or with errors that do not prevent the code from running.
- **Poor:** Code does not adequately address the instructions OR is poorly written OR has significant errors that prevent complete grading.
- **No Score:** Code did not compile OR does not address instructions OR code turned in late OR code not turned in OR code not turned in via GitHub (unless professor gives permission).
