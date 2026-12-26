# Contributing

Thanks for helping out. The list is only useful if it stays short and up to date, so please check the points below before opening a PR.

## What gets in

An app can be added when it:

1. **Replaces a paid or proprietary service** that many people use. Name that service in the "Instead of" column.
2. **Can be self-hosted** for free, by following its own docs.
3. **Is alive**: commits in the last 6 months and issues that get answers.
4. **Is popular or clearly the best at something**: as a rough guide, 1,000+ GitHub stars. Smaller projects are welcome if you explain why they stand out.
5. **Has its source code on GitHub** (the star badge needs it).

We do **not** add an app just because it is new. Each "Instead of" row should have at most three picks, the best ones.

## How to add an entry

Add one row to the table of the right section, in this format:

```markdown
| Service it replaces | [**App name**](https://github.com/owner/repo) | One short sentence on what it does. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/owner/repo?style=flat&label=) |
```

- **Description**: one sentence, no marketing words ("blazing", "revolutionary"), ends with a period.
- **License**: use the label from the README:
  - 🟢 OSI-approved open source (MIT, Apache-2.0, GPL, AGPL and so on)
  - 🟡 open core (open source app with some features under a commercial license)
  - 🟠 source-available (BSL, FSL, Elastic, Sustainable Use, Commons Clause, custom licenses)
- **Order**: inside a section, keep rows for the same "Instead of" service together.
- Bump the `apps-N` badge count at the top.

## Removing or fixing an entry

Open a pull request or an issue if a project has been archived, has had no commits for 6+ months, changed its license, or has a broken link. Please include a link that shows it.

## Pull request checklist

- [ ] One app per pull request.
- [ ] I checked it is not already in the list.
- [ ] The link points to the GitHub repository, not a website or a fork.
- [ ] The license label matches the project's LICENSE file.
- [ ] I am not the author of the app, or I said so in the pull request.
