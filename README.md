# Singlish to Sinhala Translation Tester

Automated end-to-end testing suite for validating the Singlish to Sinhala translation functionality of [SwiftTranslator](https://www.swifttranslator.com/) using Playwright.

## Project Overview

This testing framework validates translation accuracy across multiple test scenarios including:
- Positive functional tests (correct translations)
- Negative functional tests (edge cases and limitations)
- UI interaction tests

The test suite includes 42 test cases covering various sentence structures, punctuation handling, mixed language input, and error scenarios.

## Repository

[https://github.com/madhubhashi26/IT23833234.git](https://github.com/madhubhashi26/IT23833234.git)

## Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager

## Installation

1. Clone the repository:
```bash
git clone https://github.com/madhubhashi26/IT23833234.git
cd IT23833234
```

2. Install dependencies:
```bash
npm install
```

3. Install Playwright browsers:
```bash
npx playwright install
```

## Running Tests

Run all tests:
```bash
npx playwright test
```

Run tests in a specific browser:
```bash
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit
```

Run tests in headed mode (visible browser):
```bash
npx playwright test --headed
```

Run a specific test file:
```bash
npx playwright test test/translator.spec.js
```

## View Test Results

After running tests, view the HTML report:
```bash
npx playwright show-report
```

## Test Categories

- **Positive Functional Tests**: Validate successful translation of standard Singlish input
- **Negative Functional Tests**: Verify handling of edge cases, slang, typos, and malformed input
- **UI Tests**: Test real-time update and clearing functionality

## Project Structure

```
pamod/
├── test/
│   └── translator.spec.js    # Main test specifications
├── playwright.config.js       # Playwright configuration
├── package.json              # Project dependencies
└── playwright-report/        # Generated test reports
```

## Technology Stack

- Playwright (v1.58.1) - End-to-end testing framework
- Node.js - Runtime environment
- JavaScript - Programming language

## License

ISC
