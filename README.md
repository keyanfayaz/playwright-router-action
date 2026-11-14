# Playwright AI Router

Run your Playwright tests and get an AI explanation when they fail, directly in GitHub Actions. The router starts with one model and asks a second when the answer needs another pass.

It suggests fixes. It does not change your code, and a failed test still fails the job.

## Quick start

You need an existing Playwright project with its dependencies, browsers, and app ready to test.

1. Add your OpenRouter key as a repository secret named `OPENROUTER_API_KEY`.
2. Add this step after your existing test setup:

```yaml
- name: Run tests and explain failures
  uses: keyanfayaz/playwright-router-action@cf4754c752b2d1501838125bdce4466b52795fc0
  with:
    test-command: npx playwright test --reporter=list
    api-key: ${{ secrets.OPENROUTER_API_KEY }}
```

3. Run the workflow. Read the result in the Actions run summary, or download the `playwright-ai-router-report` HTML artifact.

Want a complete starting point? Copy the [manual-run workflow](examples/example.yml) and adjust its test command for your project.

The example pins the implementation under review in [PR #2](https://github.com/keyanfayaz/playwright-router-action/pull/2), not a released version.

## Choose when to use AI

| `mode` | What happens |
| --- | --- |
| `failure-analysis` (default) | AI explains failed tests; passing tests make no AI call. |
| `review` | AI reviews every run, including passing tests. |
| `off` | Run tests without AI or an HTML report. |

The default provider is OpenRouter. Use `fast-model` and `smart-model` to choose models, or `provider` and `base-url` for another compatible endpoint. See the [reference](GUIDE.md) for details.

## Before you use it

- AI calls send test logs and artifact metadata to your provider and may incur charges. Keep secrets and private data out of test output.
- Only run trusted code in jobs with provider credentials. This action is not a sandbox for untrusted pull requests.
- Missing API key? Tests still run, but AI analysis is skipped.
- Analysis is text-only. The model cannot see screenshot pixels or inspect traces.
- Automatic test generation (`test-plan`) is disabled until it can run in a separate, credential-free environment.

## Development

```sh
npm ci --ignore-scripts
npm test
npx playwright install --with-deps chromium
npm run test:browser
```

Checks include unit tests and a real Chromium failure → analysis → report → passing assertion flow. AI responses in these tests are mocked; this is not a live-model accuracy benchmark.

[MIT license](LICENSE).
