# Quiz CLI

An interactive command-line quiz game for learning JavaScript and Node.js fundamentals. The application runs in the terminal, lets you choose a category and question count, and then tracks your score with immediate feedback and a final review of incorrect answers.

---

## 🚀 Project Overview

This repository contains a Node.js CLI quiz application built with ES modules and the built-in `readline` and file system APIs. It loads quiz questions from `data/questions.json`, presents them in the terminal, and uses ANSI color output for a more readable quiz experience.

---

## ✨ Key Features

- **Category-based quizzes** — Choose from the available question categories defined in `data/questions.json`.
- **Selectable question counts** — Run all questions or limit the session to a smaller set when available.
- **Shuffled questions** — Questions are randomized before the quiz begins.
- **Immediate feedback** — Each answer is marked correct or incorrect right away.
- **Progress display** — A text progress bar shows quiz completion progress.
- **Review mode** — Incorrect answers are listed at the end for quick revision.
- **No external runtime dependencies** — The project uses Node.js built-in modules only.

---

## 🛠️ Setup Instructions

### Prerequisites

- **Node.js 18.0.0 or higher**

The repository's `package.json` specifies:
- `type: "module"`
- `engines.node: ">=18.0.0"`

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd test-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

   The repository does not declare any external dependencies in `package.json`, but running `npm install` is still the standard setup step.

---

## 💻 How to Run the Project

### Start the quiz

Run the CLI using the npm script:

```bash
npm start
```

Or run the entry point directly:

```bash
node index.js
```

### Run tests

The project defines a test script:

```bash
npm test
```

This maps to:

```bash
node --test
```

---

## 📚 Usage Examples

When you start the app, it will:

1. Display a welcome banner.
2. Ask you to choose a category.
3. Ask how many questions to include.
4. Present each question with numbered answer choices.
5. Show whether your answer was correct.
6. Display your final score and review incorrect answers.
7. Offer to play again.

### Example interaction

```bash
$ npm start
```

You will then see prompts similar to:

```text
Choose a category:
How many questions?
Your choice (enter number):
Would you like to play again? (y/n):
```

---

## 🗂️ File Structure

```text
index.js
package.json
data/questions.json
src/colors.js
src/input.js
src/quiz.js
```

### File responsibilities

- **`index.js`** — Application entry point; loads questions, coordinates the quiz flow, and handles the main loop.
- **`src/quiz.js`** — Quiz game logic, including question rendering, scoring, progress, and results.
- **`src/input.js`** — Terminal input helpers built on Node.js `readline`.
- **`src/colors.js`** — ANSI color formatting helpers for terminal output.
- **`data/questions.json`** — Quiz data source containing categories, questions, answer options, and explanations.
- **`package.json`** — Project metadata, scripts, module type, and Node engine requirement.

---

## ⚙️ Configuration Specifics

The application behavior is defined directly in the repository code and data files:

- **Questions are loaded from** `data/questions.json`
- **Main entry point** is `index.js`
- **Module system** uses ES modules (`"type": "module"`)
- **Node version requirement** is `>=18.0.0`
- **Available scripts**:
  - `npm start` → `node index.js`
  - `npm test` → `node --test`

---

## 🔍 Implementation Notes

A few repository-specific details worth noting:

- The quiz questions are shuffled with a Fisher-Yates implementation in `src/quiz.js`.
- The app uses only built-in Node.js modules such as `node:fs/promises`, `node:url`, `node:path`, and `node:readline`.
- Terminal colors are implemented manually with ANSI escape codes in `src/colors.js`.
- The quiz supports explanations for answers and shows them after each question when available.

---

## 📄 License

This project is licensed under the **MIT License** as declared in `package.json`.

---

## 🤝 Contribution Guidelines

No dedicated contribution guide file (such as `CONTRIBUTING.md`) is present in the repository snapshot. If you plan to contribute, follow the existing project structure and coding style used in the source files.

---

## Additional Notes

- The repository is a small CLI application focused on learning and practice.
- The content in `data/questions.json` currently includes categories for **JavaScript Basics**, **Node.js Fundamentals**, and **General Programming**.
