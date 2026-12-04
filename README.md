```markdown
# JavaScript Interactive Quiz

A simple browser-based quiz built with JavaScript. It asks five questions using `prompt()`, compares answers with `quizQuestions`, and displays the final score using `alert()`.

## How to Run

1. Open Visual Studio Code.
2. Open `quiz.js` in the assignment folder.
3. Open the JavaScript file in a browser or use an extension such as **Live Server**.
4. Answer each prompt to complete the quiz.

## Example

```javascript
let quizQuestions = [
    { question: "Which planet is known as the Red Planet?", answer: "mars" },
    { question: "What is 8 - 7?", answer: "1" }
];
```

## Features

- Uses a loop to display multiple questions
- Converts user answers to lowercase
- Removes extra spaces from answers
- Displays an immediate result for each answer
- Calculates and shows the final score
- Uses `prompt()` and `alert()` browser dialogs

## Technologies

- HTML (optional host page)
- JavaScript
- Browser APIs

## Repository Structure

```text
assignment1/
├── quiz.js
└── README.md
```
