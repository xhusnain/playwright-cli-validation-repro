# Playwright test CLI: invalid numeric options are accepted

Minimal reproduction. Playwright 1.65.2.

```
npm install
```

## The config file rejects these values

```
npx playwright test -c bad-retries.config.js
# Error: bad-retries.config.js: config.retries must be a non-negative number

npx playwright test -c bad-timeout.config.js
# Error: bad-timeout.config.js: config.timeout must be a non-negative number
```

## The same values on the command line are accepted

```
npx playwright test --retries=-1
# 1 passed, exit code 0

npx playwright test --retries=abc
# 1 passed, exit code 0, the option is ignored

npx playwright test --timeout=-5
# 1) tests/example.spec.js:3:1 › one
#    Fixture "playwright" timeout of -5ms exceeded during setup.
# exit code 1
```

`--repeat-each=abc`, `--max-failures=abc` and `--global-timeout=abc` are ignored the same way.
