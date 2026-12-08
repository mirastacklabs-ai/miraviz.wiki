# miraviz documentation

miraviz turns observability data (metrics, logs, traces, profiles) into interactive HTML, SVG and PNG.
You give Claude an ask and a data file or a configured source. Claude writes a small JSON spec; the
deterministic `miraviz` CLI profiles the data, validates the spec and renders the charts. Claude never reads raw
data and never writes chart code.

## Start here

| Goal | Page | Time |
| --- | --- | --- |
| Build the CLI, or install it from npm or the marketplace | [Install](Install) | a few min |
| First chart from a file | [Quickstart: file](Quickstart-file) | about 2 min after install |
| First live chart from a backend | [Quickstart: live](Quickstart-live) | about 5 min after install |

## Reference

- [Sources](Sources): every connector, its query object and its auth options.
- [CLI](CLI): every command, flag, exit code and the `--json` envelope.
- [Spec](Spec): the JSON spec in one page, with links to the full reference.
- [Error codes](Error-codes): every diagnostic code with its exit code.
- [Security model](Security-model): what runs where, and what never leaves your machine.
- [Troubleshooting](Troubleshooting): common failures and fixes.

## Related documents

- [Plan](https://github.com/mirastacklabs-ai/miraviz/blob/main/docs/plan.md): the product spec.
- [Contracts](https://github.com/mirastacklabs-ai/miraviz/blob/main/docs/contracts.md): the frozen interfaces.
- [Skill references](https://github.com/mirastacklabs-ai/miraviz/blob/main/plugin/skills/visualize/references/spec-reference.md): the spec reference and
  representation rules that Claude follows.

These pages are plain Markdown, rendered by GitHub. At each release they are also copied to the project's GitHub Wiki
(`scripts/wiki-sync.sh`).
