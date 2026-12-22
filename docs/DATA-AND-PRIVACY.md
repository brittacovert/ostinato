# Data and Privacy

Ostinato currently stores all user data in browser `localStorage`. Nothing is
sent to a project server because there is no project server.

## Important consequences

- Data belongs to one browser profile and one exact site origin.
- A laptop and phone do not synchronize.
- Clearing site data removes the task list.
- Moving from one domain or repository URL to another starts a new store.
- Private/incognito storage may be temporary.

## Legacy Notion seed

`notion-data.js` is not loaded by the app and is ignored by Git. It may contain
private historical tasks and Notion URLs. Do not publish it.

If that file has ever been committed, adding it to `.gitignore` is not enough:
it remains in Git history. The safest public-release approach is a new clean
repository containing only the public files. An existing repository requires a
history rewrite and rotation of any exposed secrets or private links.

## Backups

Use **More → Export backup** to download a versioned JSON file. **Import backup**
validates and restores that file after warning that current device data will be
replaced. Backups contain task names and all other app data, so store and share
them as private files.

There is still no automatic synchronization. Export regularly and before
clearing browser data, moving domains, or changing devices.
