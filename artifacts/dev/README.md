# Quiz CLI

An interactive command-line quiz game for learning JavaScript.

## Project overview

`quiz-cli` is a Node.js CLI application that presents multiple-choice quiz questions from a JSON data file. It supports category selection, question-count selection, progress tracking, immediate feedback, and a final results summary with review of incorrect answers.

The codebase demonstrates:
- ES modules
- Async/await and Promises
- File system reading
- Terminal input handling with `readline`
- Classes and OOP concepts
- Array methods and destructuring
- ANSI terminal colors
- Error handling

## Setup instructions

### Requirements
- Node.js `>=18.0.0`

### Install
No external dependencies are declared in `package.json`.

### Run
```bash
npm start
```

### Test
```bash
npm test
```

## Usage examples

Start the quiz application:

```bash
npm start
```

Typical in-app flow:
1. Choose a category.
2. Choose how many questions to answer.
3. Enter the number of the answer option.
4. Press Enter between questions.
5. Review the final score and any incorrect answers.
6. Choose whether to play again.

The available quiz categories in `data/questions.json` are:
- JavaScript Basics
- Node.js Fundamentals
- General Programming

## File structure

```text
index.js
src/
  colors.js
  input.js
  quiz.js
data/
  questions.json
package.json
artifacts/
  dev/
    README.md
```

### File details
- `index.js` — application entry point; loads questions, shows the banner, coordinates category selection, quiz flow, and replay prompt.
- `src/colors.js` — ANSI color helpers and convenience formatting functions.
- `src/input.js` — `readline`-based helpers for prompting, selection, confirmation, and pause behavior.
- `src/quiz.js` — quiz state, question handling, progress display, scoring, and results output.
- `data/questions.json` — quiz content organized into categories with options, answers, and explanations.
- `package.json` — package metadata, module type, scripts, Node engine requirement, and MIT license.

## Additional details

### Quiz behavior
- Questions are loaded from `data/questions.json` at runtime.
- Questions are shuffled before a quiz starts.
- Progress is shown as a text progress bar.
- Correct and incorrect answers are displayed immediately after each question.
- Explanations are shown when present in the question data.
- The final results screen includes score, percentage, a performance message, and a review section for missed questions.

### Question data
Each question object in `data/questions.json` uses the following fields:
- `question`
- `options`
- `answer`
- `explanation`

### Output styling
The app uses ANSI escape codes for terminal colors and formatting. No external color library is used.

### Scripts
Defined in `package.json`:
- `npm start` → `node index.js`
- `npm test` → `node --test`

## License

The repository is licensed under the MIT License (`license: "MIT"` in `package.json`).

## Contribution guidelines

No contribution guidelines are present in the repository files that were inspected.

## Configuration

### Package metadata
- `name`: `quiz-cli`
- `version`: `1.0.0`
- `description`: `An interactive command-line quiz game for learning JavaScript`
- `type`: `module`
- `main`: `index.js`
- `keywords`: `cli`, `quiz`, `game`, `educational`

### Runtime requirement
- `engines.node`: `>=18.0.0`

### Data source
- Questions are stored in `data/questions.json` and read at runtime using `node:fs/promises`.
