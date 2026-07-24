# Quiz CLI

An interactive command-line quiz game built with Node.js and ES modules.

## Project Overview

Quiz CLI is a terminal-based learning game that tests JavaScript and programming knowledge through multiple-choice questions. It demonstrates modern Node.js features such as:

- ES Modules (`import` / `export`)
- Async/await and Promises
- Built-in `readline` input handling
- File system access with `node:fs/promises`
- Object-oriented design with a `Quiz` class
- ANSI color formatting for improved terminal UX

The app loads quiz questions from a JSON file, lets the user choose a category and question count, then walks through the quiz one question at a time before showing a score summary and review of missed answers.

## Features

- Category selection at startup
- Choice of all questions, 3 questions, or 5 questions when available
- Randomized question order per quiz session
- Immediate feedback after each answer
- Progress bar and percentage tracking
- Final results summary with performance message
- Review of incorrect answers with explanations
- No external dependencies required

## Requirements

- Node.js 18 or newer
- A terminal that supports ANSI escape codes for colored output

## Setup Instructions

1. Clone the repository.
2. Install dependencies (there are no runtime dependencies, but this keeps the project workflow consistent):
   ```bash
   npm install
   ```
3. Start the quiz:
   ```bash
   npm start
   ```

## Usage

Run the application from the project root:

```bash
npm start
```

### Interaction Flow

1. Pick a category.
2. Pick how many questions to answer.
3. Press Enter to begin.
4. Select answers by typing the option number.
5. Review your score and explanations.
6. Choose whether to play again.

### Example Session

```text
Choose a category:
  1. JavaScript Basics
  2. Node.js Fundamentals
  3. General Programming

How many questions?
  1. All questions
  2. 3 questions
  3. 5 questions

Question 1 of 5
What keyword is used to declare a constant in JavaScript?
  1. var
  2. let
  3. const
  4. define
```

## File Structure

```text
.
├── data/
│   └── questions.json     # Quiz content organized by category
├── index.js               # Application entry point and main game loop
├── package.json           # Project metadata and npm scripts
└── src/
    ├── colors.js         # ANSI color helper utilities
    ├── input.js          # Readline-based terminal input helpers
    └── quiz.js           # Quiz class and game logic
```

## How It Works

### `index.js`

- Loads questions from `data/questions.json`
- Displays the banner and manages the main menu flow
- Creates a `Quiz` instance for the chosen category
- Handles replay logic and application shutdown

### `src/quiz.js`

- Shuffles questions using the Fisher-Yates algorithm
- Tracks current question, progress, score, and answers
- Displays each question and validates user input
- Prints the final results and review section

### `src/input.js`

Provides reusable terminal input helpers:

- `createInterface()` - initializes `readline`
- `prompt()` - reads a line of input
- `select()` - presents numbered options and validates selection
- `confirm()` - handles yes/no prompts
- `pressEnter()` - pauses until Enter is pressed

### `src/colors.js`

Contains ANSI escape code helpers for consistent formatted terminal output.

### `data/questions.json`

Stores quiz categories and question objects. Each question includes:

- `question`
- `options`
- `answer` (zero-based index)
- `explanation`

## Adding or Updating Questions

To add more quiz content, edit `data/questions.json` and follow the existing structure:

- Add a new category key under `categories`
- Provide a human-friendly `name`
- Add question objects with four options and the correct answer index
- Include an `explanation` to improve learning value

## Scripts

- `npm start` - Launches the quiz app
- `npm test` - Runs Node's built-in test runner (`node --test`)

## Notes

- There are currently no test files in the repository, so `npm test` will succeed only if tests are added later.
- The project does not use third-party packages.
- Question order is randomized each time you start a quiz.

## License

MIT
