
# 💻 Test Automation Framework | API 

[![Playwright](https://img.shields.io/badge/Playwright-34495E?style=for-the-badge&logo=playwright&logoColor=white)](https://playwright.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)


[![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)](https://code.visualstudio.com/)
[![Playwright HTML Reporter](https://img.shields.io/badge/Playwright%20HTML%20Reporter-<COLOR>?style=for-the-badge&logo=playwright&logoColor=white)](https://www.npmjs.com/package/playwright-html-reporter)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions) 

## 📑 Table of Contents
<!-- # - [Video Tutorial](#video-tutorial) -->
- [💻 Test Automation Framework | API](#-test-automation-framework--api)
  - [📑 Table of Contents](#-table-of-contents)
  - [📖 Introduction](#-introduction)
  - [🛠️ Prerequisites](#️-prerequisites)
  - [▶️ Getting Started](#️-getting-started)
  - [🚀 Running Tests](#-running-tests)
  - [📁 Project Structure](#-project-structure)
  - [⚙️ Configuration](#️-configuration)
  - [🔄 Continuous Integration](#-continuous-integration)
  - [📊 Reporting](#-reporting)

## 📖 Introduction
This repository contains a **Test Automation Framework** built using **Playwright** and **Typescript** for automated testing of **REST APIs**.

<!-- ## 🎥 Video Tutorial

<a href="https://www.youtube.com/watch?v=g0nG6aPbpl4&list=PLrBBHmoBFxBUu9G7haETpa0B03H9GnfKX"> <img src="https://img.youtube.com/vi/g0nG6aPbpl4/0.jpg" alt="Test Automation Framework | WEB | Cypress + JS" width="200"> </a>

Click on the image above to watch the tutorials. -->

## 🛠️ Prerequisites

- [![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/) (v18.16.1 or higher recommended)
- [![npm](https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/) (v9.5.1 or higher recommended)

## ▶️ Getting Started

1. **Clone the repository:**

   ```bash
   git clone https://github.com/rajeshyemul/AutomationFramework_API_Playwright_TS.git
   ```

2. **Navigate to the project directory:**

   ```bash
   cd TestAutomationFramework_API_Playwright_TS
   ```

3. **To detect latest versions:**
  ```bash
  npx npm-check-updates
  ```
4. **To upgrade package.json to latest versions:**
  ```bash
  npx npm-check-updates -u
  npm install
  ```

## 🚀 Running Tests

  ```bash
  npm run playwright:tests
  ```

## 📁 Project Structure

The tests follow a modular and maintainable structure:

```
|-- .github
|     |-- workflows
|          |-- 01_api_tests.yml
|          |-- 02_api_tests_select_env.yml
|-- test-data
|     |-- request-body
|          |-- users
|              |-- user_create.json
|              |-- user_update_patch.json
|              |-- user_update_put.json
|     |-- schema
|          |-- users
|              |-- user_create.json
|              |-- user_update_patch.json
|              |-- user_update_put.json
|-- tests-reqres
|     |-- login.spec.ts
|     |-- register.spec.ts
|     |-- users.spec.ts
|-- utils
|     |-- EndpointUtils.ts
|     |-- RequestBodyUtils.ts
|     |-- RequestUtils.ts
|     |-- ResponseUtils.ts
|     |-- SchemaUtils.ts
|     |-- TokenUtils.ts
|     |-- VerificationUtils.ts
|-- .env.example
|-- .gitignore
|-- package.json
|-- playwright.config.ts
```

- `playwright-report`: Contains the HTML report for tests (Logs are attached).
- `test-data`: Contains external files (example: user create/update data) that can be used to mock data during tests.
- `tests-reqres`: Contains the actual test files. You can organize your tests into subdirectories as needed. 
- `utils`: Contains the Utilities that provides methods for asserting different conditions on web elements, handling requests and responses.

## ⚙️ Configuration

- Change `.env.example` to `.env` and modify configuration settings such as
  - `BASE_URL`
  - `APP_TOKEN`

- Modify `playwright.config.ts` for playwright configuration settings such as
  - `testDir`
  - `reporter`
  - `retries`
  - `trace`

## 🔄 Continuous Integration

This project is configured for CI using Github Actions. Check the configurations in `.github/workflows/*.yml`.

- `01_api_tests.yml`: This workflow executes tests in pre-defined environment PROD.
- `02_api_tests_select_env.yml`: This workflow will first ask User to select the environment (DEV / Pre-PROD / PROD) for tests execution.

## 📊 Reporting

Playwright HTML report (Logs are attached) is stored in the `playwright-report` directory.

Feel free to reach out if you have any questions, or suggestions, or just want to chat!


