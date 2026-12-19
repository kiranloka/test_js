# Workflow Sandbox

A tiny JavaScript project for trying a local test command and a GitHub Actions CI workflow.

## Run locally

Requires Node.js 22 or newer.

```sh
npm test
npm start
```

The GitHub Actions workflow runs `npm test` on every push and pull request. You can run the same test command locally before pushing. To simulate the Actions runner locally, install Docker and [`act`](https://github.com/nektos/act), then run `act push` from this directory.
# test_js
