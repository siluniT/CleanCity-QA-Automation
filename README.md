# 🌱 CleanCity QA Automation

Welcome to **CleanCity QA Automation**! 🧪

This repository contains my QA automation learning and practice project based on the CleanCity application.

The main goal is to develop practical skills in software testing, starting with traditional UI test automation and progressing towards AI-powered test automation.

## 🎯 Project Goals

- 🧪 Build practical UI automation testing skills.
- 🎭 Learn and implement Playwright with JavaScript.
- 🏗️ Apply the Page Object Model (POM) design pattern.
- 🔍 Automate functional and regression test scenarios.
- ⚙️ Integrate automated tests with GitHub Actions.
- 🤖 Explore AI-assisted test generation and failure analysis in the next stage.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| JavaScript | Test scripting |
| Node.js | JavaScript runtime |
| Playwright | Browser automation |
| Git & GitHub | Version control |
| GitHub Actions | Continuous Integration |
| HTML Reporter | Test reporting |

## 📂 Project Structure

```text
CleanCity-QA-Automation/
│
├── .github/
│   └── workflows/
│       └── playwright.yml
│
├── stage-1-traditional-automation/
│   ├── pages/
│   ├── test-data/
│   ├── tests/
│   ├── utils/
│   ├── package.json
│   ├── package-lock.json
│   └── playwright.config.js
│
├── stage-2-ai-automation/
│
├── .gitignore
└── README.md
```

## 🚀 Stage 1 – Traditional Automation QA

**Focus:** Browser-based UI test automation using Playwright.

Planned activities:

- 🧪 Create and execute automated test cases.
- 🔍 Test application functionality and user workflows.
- 🏗️ Implement Page Object Model (POM).
- 📊 Generate and analyze Playwright HTML reports.
- ⚙️ Run automated tests using GitHub Actions.
- 🔄 Maintain and improve automated test scripts.

### 📦 Requirements

- Node.js 20 or later
- npm

### ⚙️ Installation

Open your terminal and navigate to the Stage 1 project directory:

```bash
cd stage-1-traditional-automation
```

Install project dependencies:

```bash
npm ci
```

Install Playwright browsers:

```bash
npx playwright install
```

### ▶️ Run Tests

```bash
npx playwright test
```

### 📊 View HTML Test Report

```bash
npx playwright show-report
```


## 🤖 Stage 2 – AI-Powered Automation QA

**Focus:** Integrating AI capabilities into the automation testing process.

Planned features:

- 🧠 AI-assisted test case generation.
- 🔍 AI-based analysis of test failures.
- 💡 Intelligent test scenario recommendations.
- 📸 Failure analysis using screenshots and logs.
- 📑 AI-assisted test report summaries.

*AI-generated test scenarios will be reviewed before execution. Playwright will remain responsible for browser test execution.*

## 🔄 Project Development Approach

The project will progress through two stages:

1. **Stage 1:** Build a traditional Playwright automation framework.
2. **Stage 2:** Extend the testing workflow with AI-assisted capabilities.

## 🌐 Application Under Test

**CleanCity** – Original application repository:

[View CleanCity Project on GitHub](https://github.com/GatwiriIreri/CleanCity-Project)

This repository is maintained separately from the QA automation project.

## 👩‍💻 Project Purpose

This is a practical QA engineering portfolio project focused on developing automation testing skills, understanding real-world testing workflows, and exploring the future of AI-powered software testing.




<!-- CleanCity QA Automation Project -->
