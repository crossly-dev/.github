# Contributing

Thanks for helping. A few things make a contribution land quickly:

- **Generated SDKs** (`crossly-python`, `crossly-go` and the other language repos) are generated from the OpenAPI specs. Please open an issue describing the problem rather than a pull request against generated code, which the next release would overwrite.
- **Recipes** (`crossly-automations`, `crossly-recipes`): one recipe per pull request, valid against the schema in the repo, with a short note on what it does and which marketplaces it covers.
- **Everything else**: open an issue first for anything bigger than a small fix, so we can agree on the approach before you spend time on it.

Keep pull requests focused, say how you tested the change, and never include API keys, tokens or cookies in code, issues or logs.

## Tests

The TypeScript SDK, MCP server and CLI repos (`crossly-sdk`, `crossly-mcp`, `crossly-cli`) each hold a seller package and a buyer package, and each package has its own test suite ([Vitest](https://vitest.dev)). To run one, from a clone of the repo with Node 22:

```bash
cd seller        # or: cd buyer
npm install
npm run build
npm test
```

CI runs the same steps for both packages on every push and pull request (`.github/workflows/ci.yml` in each repo) and prints a coverage summary. Tests live next to the code, in `src/__tests__/` or as `*.test.ts` files. Other repos say how to run their tests in their README.

Our test policy:

- A change that adds functionality adds tests for it in the same change.
- A bug fix adds a test that fails without the fix.
- This applies to maintainers and to outside contributors alike. A pull request that changes behavior without tests will be asked for them before it is accepted.
- Tests must pass in CI before a change is released.
