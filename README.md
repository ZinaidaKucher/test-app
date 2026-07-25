# Quiz CLI

## Project overview

Quiz CLI is an interactive command-line quiz game for learning JavaScript.

The application:
- loads multiple-choice questions from `data/questions.json`
- lets the user choose a category
- lets the user choose how many questions to answer
- presents questions one at a time in the terminal
- shows immediate correct/incorrect feedback
- displays explanations when available
- shows a progress bar and score summary
- lets the user play again after finishing

The codebase uses ES modules and built-in Node.js APIs only.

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

This runs:

```bash
node --test
```

## Usage examples

### Start the quiz

```bash
npm start
```

### Expected terminal flow

The application prompts the user to:
1. Choose a category
2. Choose how many questions to answer
3. Enter the number of the answer choice
4. Continue through the remaining questions
5. Review the score and incorrect answers
6. Decide whether to play again

Example prompts derived from the code:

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

A question is displayed in the form:

```text
Question 1 of 5
What keyword is used to declare a constant in JavaScript?
1. var
2. let
3. const
4. define
```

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
- builds the main application loop
- displays the banner
- prompts for category and question count
- creates the quiz instance
- handles replay and top-level error handling

### `src/quiz.js`
- defines the `Quiz` class
- shuffles questions using Fisher-Yates
- tracks score, answers, and progress
- asks questions and checks answers
- displays the final score and review of incorrect answers

### `src/input.js`
- wraps Node.js `readline`
- provides `createInterface()`, `prompt()`, `select()`, `confirm()`, and `pressEnter()`

### `src/colors.js`
- provides ANSI color and style helpers
- exports `success`, `error`, `warning`, `info`, `highlight`, and basic color utilities

### `data/questions.json`
- contains the quiz categories and question sets
- each question includes `question`, `options`, `answer`, and optional `explanation`

## Quiz content

The current categories in `data/questions.json` are:
- JavaScript Basics
- Node.js Fundamentals
- General Programming

Each category currently contains 5 questions.

## Configuration specifics

From `package.json`:
- name: `quiz-cli`
- version: `1.0.0`
- description: `An interactive command-line quiz game for learning JavaScript`
- main entry point: `index.js`
- module type: `module`
- scripts:
  - `start`: `node index.js`
  - `test`: `node --test`
- keywords: `cli`, `quiz`, `game`, `educational`
- license: `MIT`
- engines: `node >=18.0.0`

## Implementation details

The application uses the following built-in modules:
- `node:fs/promises`
- `node:url`
- `node:path`
- `node:readline`

The quiz logic includes:
- a Fisher-Yates shuffle for randomizing question order
- a progress indicator based on current question index
- scoring based on exact match between selected option index and the question's `answer`
- a post-quiz review of incorrect answers

## Notes

- No external npm dependencies are declared in `package.json`.
- The repository contains no separate contribution guide file.
- The repository declares the MIT license in `package.json`.

## License

MIT

## Contribution guidelines

No contribution guidelines are present in the repository files reviewed.
