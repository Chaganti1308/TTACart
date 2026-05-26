# TTA Cart - Test Automation Project

Playwright-based end-to-end test automation framework for cart testing with TypeScript support.

## 📋 Prerequisites

- Node.js 18.x or higher
- npm 9.x or higher

## 🚀 Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables:**
   Create a `.env` file in the root directory:
   ```
   BASE_URL=http://localhost:3000
   CI=false
   ```

## 📁 Project Structure

```
src/
├── tests/          # Playwright test files
├── pages/          # Page Object Models
├── api/            # API helper functions
├── fixtures/       # Test fixtures and setup
├── config/         # Configuration files
├── testdata/       # Test data files
└── utils/          # Utility functions
```

## 🧪 Running Tests

### Run all tests
```bash
npm test
```

### Run tests in headed mode (see browser)
```bash
npm run test:headed
```

### Run tests with specific browser
```bash
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=chromium-headed
```

## ✅ Code Quality

### Type checking
```bash
npm run type-check
```

### Linting
```bash
npm run lint        # Check for linting issues
npm run lint:fix    # Auto-fix linting issues
```

## 📊 Test Reports

### Generate Allure Report
```bash
npm run allure:generate
npm run allure:open
```

### HTML Report
Test results are automatically generated in `playwright-report/` after test runs.

## 📝 Configuration Files

- **playwright.config.ts** - Playwright configuration (timeouts, reporters, browsers)
- **tsconfig.json** - TypeScript compiler configuration
- **.eslintrc.json** - ESLint rules for code quality
- **.env** - Environment variables (local only)

## 🔧 Test Configuration

- **Timeout:** 60 seconds per test
- **Expect Timeout:** 10 seconds
- **Retries:** 
  - Local: 0
  - CI: 2
- **Workers:** 
  - Local: 6
  - CI: 4
- **Browsers:** Chromium, Firefox, Chromium (headed)
- **Screenshots:** Captured on failure
- **Videos:** Retained on failure
- **Traces:** Enabled for debugging

## 📦 Dependencies

### Main
- `@playwright/test` - Test framework
- `dotenv` - Environment variable management
- `winston` - Logging
- `xlsx` - Excel file handling
- `csv-parse` - CSV parsing
- `@faker-js/faker` - Test data generation

### Dev
- `typescript` - TypeScript support
- `eslint` & `@typescript-eslint/*` - Code quality
- `allure-playwright` - Test reporting

## 🛠️ Development Workflow

1. Create test files in `src/tests/`
2. Use Page Objects from `src/pages/`
3. Run `npm run type-check && npm run lint` before committing
4. Run `npm test` to verify tests pass
5. Check reports in `test-results/` or `allure-report/`

## 📚 Playwright Documentation

- [Playwright Documentation](https://playwright.dev)
- [Best Practices](https://playwright.dev/docs/best-practices)
- [Debugging Tests](https://playwright.dev/docs/debug)

## 🐛 Debugging

### Run tests in debug mode
```bash
npx playwright test --debug
```

### View test traces
```bash
npx playwright show-trace test-results/trace.zip
```

## 📄 License

ISC

## 👤 Author

Neeharika Chaganti

---

**Last Updated:** May 26, 2026
