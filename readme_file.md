# quiz-cli

An interactive command-line quiz game for learning JavaScript and general programming concepts. The application runs in Node.js, loads quiz questions from a JSON data file, and presents categories, question counts, scoring, explanations, and a results review at the end.

---

## 🚀 Key Features

- **Interactive CLI flow** — Uses Node.js readline prompts to guide the user through category selection, question count selection, answers, and replay prompts.
- **Multiple quiz categories** — Questions are organized into **JavaScript Basics**, **Node.js Fundamentals**, and **General Programming**.
- **Score tracking and review** — Tracks correct answers, shows a final score summary, and lists incorrect answers for review.
- **Colored terminal output** — Uses ANSI escape codes for status, emphasis, and result messages without external dependencies.
- **Question explanations** — Each question in the dataset includes an explanation displayed after answering.
- **ES Modules** — The project uses `type: "module"` and native `import` / `export` syntax.

---

## 🛠️ Setup Instructions

### Prerequisites

- **Node.js 18.0.0 or higher** (`package.json` specifies `"engines": { "node": ">=18.0.0" }`)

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

   The project does not declare external runtime dependencies in `package.json`.

---

## 💻 How to Run the Project

### Start the quiz

```bash
npm start
```

This runs `node index.js`.

### Run tests

```bash
npm test
```

This runs Node's built-in test runner (`node --test`). No test files are present in the repository files currently listed.

---

## 📦 Usage Example

When the app starts, it:

1. Displays a welcome banner.
2. Lets you choose a quiz category.
3. Lets you choose how many questions to answer.
4. Shows one question at a time with numbered options.
5. Displays whether the answer is correct and shows the explanation.
6. Presents a final score summary and review of missed questions.
7. Asks whether you want to play again.

### Example command

```bash
npm start
```

### Example user flow

```text
Choose a category:
1. JavaScript Basics
2. Node.js Fundamentals
3. General Programming

How many questions?
1. All questions
2. 3 questions
3. 5 questions
```

---

## 📁 File Structure

```text
.
├── data/
│   └── questions.json
├── index.js
├── package.json
├── readme_file.md
└── src/
    ├── colors.js
    ├── input.js
    └── quiz.js
```

### File responsibilities

- **`index.js`** — Application entry point. Loads questions, renders the banner, orchestrates quiz flow, and handles replay/error logic.
- **`src/input.js`** — Readline-based input helpers for prompts, selection, confirmation, and Enter-to-continue behavior.
- **`src/quiz.js`** — Quiz class and game logic, including shuffling, scoring, progress display, and result review.
- **`src/colors.js`** — ANSI color utilities for terminal styling.
- **`data/questions.json`** — Question bank grouped by category.
- **`package.json`** — Project metadata, scripts, module type, license, and Node version requirement.

---

## ⚙️ Configuration Details

### Package metadata

- **Name:** `quiz-cli`
- **Version:** `1.0.0`
- **Description:** `An interactive command-line quiz game for learning JavaScript`
- **Module type:** ES Modules (`"type": "module"`)
- **Entry point:** `index.js`
- **License:** `MIT`
- **Keywords:** `cli`, `quiz`, `game`, `educational`

### Scripts

- **`npm start`** → `node index.js`
- **`npm test`** → `node --test`

### Data source

Questions are loaded at runtime from:

```text
data/questions.json
```

The file contains three categories:

- JavaScript Basics
- Node.js Fundamentals
- General Programming

Each question includes:

- `question`
- `options`
- `answer`
- `explanation`

---

## 🧪 Testing

The repository defines a test script in `package.json`:

```bash
npm test
```

No test files were present in the repository listing provided.

---

## 📄 License

The project is licensed under **MIT** according to `package.json`.

---

## 🤝 Contribution Notes

No contribution guidelines, issue templates, or pull request templates were present in the repository files provided.

---

## Additional Implementation Notes

- The application uses the Node.js built-in `fs/promises`, `path`, `url`, and `readline` modules.
- Question order is randomized with a Fisher-Yates shuffle in `src/quiz.js`.
- Progress is displayed during the quiz using a text-based progress bar.
- The app exits with a non-zero status if an unrecoverable error occurs while loading data or running the quiz.
