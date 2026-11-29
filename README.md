# Reproduce the checks

Use PowerShell with Git, PHP 8.2, Composer, SQLite, Node.js, and Python 3.12. Enable Xdebug in PHP CLI for coverage runs. Clone `project-review` to get the application and test setup.

```powershell
git clone --branch project-review https://github.com/Abdul-Mueed92/SQE-PROJECT-FINAL.git SQE-Akaunting
cd SQE-Akaunting
if (!(Test-Path .env)) { Copy-Item .env.testing .env -ErrorAction Stop }
composer install --no-interaction --prefer-dist
npm.cmd ci
npm.cmd run production
python -m pip install PyYAML==6.0.3
npm.cmd ci --prefix sqe/browser
node sqe/browser/node_modules/@playwright/test/cli.js install chromium
```

Run unit, API, and generated-data checks from the repository root:

```powershell
php vendor/bin/phpunit --testsuite Unit
php vendor/bin/phpunit tests/Feature/Team/InvoicePaymentApiTest.php
python api/run_api_tests.py
python api/verify_regeneration.py
```

For browser tests, start the synthetic fixture in a separate PowerShell window from the same checkout:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\sqe\start-test-server.ps1
```

Then run Playwright in the first window:

```powershell
node sqe/browser/node_modules/@playwright/test/cli.js test --config sqe/browser/playwright.config.cjs
```

The [quality workflow](https://github.com/Abdul-Mueed92/SQE-PROJECT-FINAL/blob/project-review/.github/workflows/sqe-quality.yml) contains the focused coverage, mutation, and SonarQube commands. The final report gives the full environment and reproduction details.

## Results

| Check | Recorded result |
| --- | --- |
| PHP and browser suites | 644 PHPUnit tests with 3,006 assertions and all 18 Playwright tests passed. |
| Payment job coverage | 58/58 executable statements and 43/43 branches covered. |
| Payment mutation analysis | 57 of 61 mutants killed (93.44%). Both custom mutations were killed. |
