# Playwright SDET Framework (Java)

A Playwright test-automation framework in Java, built the way I'd build one
for a product team: Page Object–ready structure, environment-based config,
TestNG suites, and CI that runs on every push and nightly.

## Stack

- Java 17, Maven
- Playwright for Java (Chromium / Firefox / WebKit)
- TestNG (smoke / regression groups, `testng.xml`)
- GitHub Actions + Azure Pipelines

## Structure

```
src/test/java/com/qa/
├── framework/
│   ├── base/       BaseTest — browser/context lifecycle
│   └── config/     ConfigReader — environment properties
└── tests/          ProductTest
src/test/resources/config/   qa.properties (per-environment config)
```

## Run locally

```bash
mvn test-compile
mvn exec:java -e -Dexec.mainClass=com.microsoft.playwright.CLI -Dexec.args="install --with-deps chromium"
mvn clean test -Denv=qa -Dbrowser=chromium -Dgroups=smoke -Dheadless=true
```

## CI

GitHub Actions (`.github/workflows/playwright-tests.yml`) runs on push,
pull request, nightly schedule, and manual dispatch with environment /
browser / group inputs. Surefire reports, screenshots and traces are
uploaded as artifacts on every run.

## About

Built by Vijay Kumar Chinnakotla — QA engineer working in API, functional,
UAT and non-functional testing, now specialising in Playwright automation
and AI testing.
