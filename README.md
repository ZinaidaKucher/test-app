# quiz-cli

An interactive command-line quiz game for learning JavaScript and general programming concepts. The application runs in Node.js, presents multiple-choice questions by category, tracks score, and shows explanations and review feedback after each quiz.

---

## 🚀 Key Features

- **Interactive CLI gameplay** - Users select a category, choose the number of questions, and answer prompts directly in the terminal.
- **Multiple quiz categories** - Questions are organized into **JavaScript Basics**, **Node.js Fundamentals**, and **General Programming**.
- **Immediate feedback** - Each answer is marked correct or incorrect, with the correct answer shown when needed.
- **Explanations for answers** - Questions may include short explanations that are displayed after each response.
- **Progress tracking** - The quiz shows a visual progress bar and question count while running.
- **Results review** - Final results include score, percentage, a performance message, and a review of missed questions.
- **Terminal styling** - Output uses ANSI color formatting for readable, highlighted CLI feedback.

---

## 🛠️ Setup Instructions

### Prerequisites

- **Node.js 18.0.0 or higher**

This requirement is declared in `package.json` under `engines`.

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd test-app
   ```

2. **Use Node.js 18+**
   Ensure your local Node.js version satisfies the repository engine requirement.

### Configuration

No environment file or external configuration file is present in the repository. The quiz loads its questions directly from:

```text
data/questions.json
```

---

## 💻 How to Run the Project

### Start the quiz

The application entry point is `index.js`.

```bash
npm start
```

Or run it directly with Node.js:

```bash
node index.js
```

### Run tests

The repository defines a test script using Node's built-in test runner:

```bash
npm test
```

This maps to:

```bash
node --test
```

---

## 🎮 Usage Examples

When you start the application, it will:

1. Display a welcome banner.
2. Ask you to choose a category.
3. Ask how many questions you want to answer.
4. Present each multiple-choice question.
5. Show correct/incorrect feedback and explanations.
6. Display final results and a review of incorrect answers.
7. Prompt you to play again.

Example runtime flow:

```text
Choose a category:
  1. JavaScript Basics
  2. Node.js Fundamentals
  3. General Programming
```

Then you select a question count:

```text
How many questions?
  1. All questions
  2. 3 questions
  3. 5 questions
```

---

## 📁 File Structure

```text
.
├── data/questions.json   # Quiz categories, questions, options, answers, explanations
├── index.js              # Application entry point and main game loop
├── package.json          # Project metadata, scripts, engine requirement, license
└── src
    ├── colors.js         # ANSI color helpers for terminal output
    ├── input.js          # Readline-based prompt, select, confirm, and pause helpers
    └── quiz.js           # Quiz class, question handling, scoring, and results
```

---

## ⚙️ Configuration Details

From `package.json` and the source files:

- **Project name:** `quiz-cli`
- **Version:** `1.0.0`
- **Main entry:** `index.js`
- **Module type:** ES Modules (`"type": "module"`)
- **Start script:** `node index.js`
- **Test script:** `node --test`
- **License:** `MIT`
- **Node engine:** `>=18.0.0`

---

## 🧩 Implementation Notes

The codebase demonstrates:

- ES module imports and exports
- Async/await and Promises
- Node.js file reading via `node:fs/promises`
- CLI input handling with `node:readline`
- Class-based quiz logic
- Array utilities such as `map`, `filter`, `slice`, and `forEach`
- Fisher-Yates shuffling for question order
- Terminal formatting with ANSI escape codes

The quiz content currently includes:

- JavaScript Basics
- Node.js Fundamentals
- General Programming

---

## 🤝 Contribution Guidelines

No dedicated contribution guide, issue template, or project policy file is present in the repository content reviewed for this README. If you add one later, reference it here.

---

## 📄 License

This project is licensed under the **MIT** license, as declared in `package.json`.
