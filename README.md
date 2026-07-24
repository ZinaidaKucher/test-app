# Quiz CLI

An interactive command-line quiz game for learning JavaScript.

## Project overview

Quiz CLI is a Node.js terminal application that loads multiple-choice quiz questions from `data/questions.json`, lets the user choose a category and question count, and walks through the quiz one question at a time.

The application is built with ES modules and uses only built-in Node.js APIs.

### Core behavior

From the codebase, the application supports:

- category selection at startup
- selecting how many questions to answer
- answer selection by entering a number in the terminal
- immediate correct/incorrect feedback
- explanations shown after each question
- a progress bar and percentage indicator
- final score results and review of missed questions
- replaying the quiz after completion

## Setup instructions

### Requirements

- Node.js `>=18.0.0`

### Run the app

From the repository root:

```bash
npm start
```

This runs:

```bash
node index.js
```

### Run tests

```bash
npm test
```

This runs Node's built-in test runner:

```bash
node --test
```

## Usage examples

### Start the quiz

```bash
npm start
```

### Example terminal flow

The prompts in `index.js` and `src/input.js` show the expected interaction pattern:

```text
Choose a category:

1. JavaScript Basics
2. Node.js Fundamentals
3. General Programming

How many questions?

1. All questions
2. 3 questions
3. 5 questions

Your choice (enter number):
```

During a quiz, the app shows progress and asks each multiple-choice question, such as:

```text
Question 1 of 5
What keyword is used to declare a constant in JavaScript?
1. var
2. let
3. const
4. define
```

At the end of the quiz, the app prints the score and, when applicable, shows a review of incorrect answers.

## File structure

```text
.
├── data/
│   └── questions.json
├── index.js
├── package.json
└── src/
    ├── colors.js
    ├── input.js
    └── quiz.js
```

## Repository files and responsibilities

### `index.js`

- loads quiz data from `data/questions.json`
- prints the terminal banner
- prompts for category and question count
- creates and runs the quiz loop
- handles replay and shutdown logic

### `src/quiz.js`

- defines the `Quiz` class
- shuffles questions with Fisher-Yates
- tracks current question, score, answers, and progress
- asks questions and validates answers
- displays the final results and review section

### `src/input.js`

- wraps Node.js `readline`
- provides `createInterface()`, `prompt()`, `select()`, `confirm()`, and `pressEnter()`

### `src/colors.js`

- defines ANSI color helpers and formatted output utilities
- provides `success`, `error`, `warning`, `info`, and `highlight` helpers

### `data/questions.json`

Contains quiz categories and question data. Each question object includes:

- `question`
- `options`
- `answer` as a zero-based index
- `explanation`

## Quiz content

The JSON data includes these categories:

- JavaScript Basics
- Node.js Fundamentals
- General Programming

Each category currently contains 5 questions.

## Configuration specifics

From `package.json`:

- name: `quiz-cli`
- version: `1.0.0`
- description: `An interactive command-line quiz game for learning JavaScript`
- entry point: `index.js`
- module type: `module`
- scripts:
  - `start`: `node index.js`
  - `test`: `node --test`
- keywords: `cli`, `quiz`, `game`, `educational`
- license: `MIT`
- engines: `node >=18.0.0`

## Notes

- The project does not declare any external dependencies.
- Questions are shuffled each time a quiz starts.
- Correct answers are checked by comparing the selected option index to the `answer` field in the question data.
- The code uses built-in modules including `node:fs/promises`, `node:url`, `node:path`, and `node:readline`.

## License

MIT

## Contribution guidelines

No contribution guidelines are present in the repository files provided.
