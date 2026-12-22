# Open-Source Release Checklist

## Safest route: a clean public repository

1. Create a new empty repository.
2. Add this folder except `notion-data.js`.
3. Review the files for names, private links, and task content.
4. Enable Issues, Discussions if desired, and private vulnerability reporting.
5. Add repository topics such as `productivity`, `pwa`, `local-first`, and
   `task-management`.
6. Publish through GitHub Pages using `docs/DEPLOYMENT.md`.

## Existing repository

If `notion-data.js` is tracked, stop tracking it for future commits:

```bash
git rm --cached notion-data.js
git add .gitignore seed-data.js
git commit -m "Remove private task seed from public build"
```

This does **not** remove old copies from history. Before announcing the project,
either create a clean repository or use a history-rewriting tool such as
`git-filter-repo`, then force-push and ask collaborators to re-clone. Make a
private backup first.

## Repository settings

- Add a concise description: “Fit projects into your rhythm.”
- Add the Pages URL to the repository homepage field.
- Enable branch protection once more than one person contributes.
- Require pull-request review for storage migrations.
- Create labels for `bug`, `enhancement`, `accessibility`, `data-model`, and
  `good first issue`.

## Recommended next engineering work

1. Automated recurrence and reset-cycle tests.
2. Versioned storage migrations.
3. Accessibility audit and keyboard drag alternatives.
4. Optional encrypted sync, kept separate from the local-first core.
