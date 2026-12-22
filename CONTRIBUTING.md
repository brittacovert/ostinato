# Contributing to Ostinato

Thanks for helping make planning software more humane.

## Before opening an issue

1. Search existing issues.
2. Confirm the problem still occurs after a hard refresh.
3. Do not attach exports, screenshots, or seed files containing private tasks.
4. Include browser, operating system, installation method, and reproduction steps.

## Development

Ostinato intentionally has no build system. Serve the repository locally:

```bash
python3 -m http.server 4176
```

Test changes at narrow and wide viewports. At minimum, verify:

- Existing browser data still loads.
- Routine and All filters remain independent.
- Handled tasks move below fresh tasks.
- Recurring refresh and stacking behavior both work.
- The app remains usable offline after one successful load.
- There is no horizontal overflow at 390px wide.

## Pull requests

Keep changes scoped. Explain the user problem, implementation, verification, and
any storage migration. Do not rename existing local-storage keys without a
migration because that makes existing task lists appear lost.

By contributing, you agree that your contribution is licensed under the MIT
License.
