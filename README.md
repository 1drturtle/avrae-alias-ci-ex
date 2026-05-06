# Avrae Alias CI/CD Example Repository

This repository shows one practical way to combine:

- [`1drturtle/avrae-ls`](https://github.com/1drturtle/avrae-ls) for alias and gvar tests.
- [`1drturtle/avrae-autoupdate`](https://github.com/1drturtle/avrae-autoupdate) for publishing changed aliases, snippets, docs, and gvars back to Avrae.

The detailed behavior lives in those projects. This repo is a small working example of how the pieces fit together in a normal alias repository.

## What The Workflow Does

The active workflow in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) follows a classic CI/CD pattern:

1. Run alias and gvar tests on every pull request and push.
2. Stop if tests fail.
3. Publish changed Avrae collections and gvars only after a successful push to `main`.

That means pull requests validate your aliases without updating live Avrae data. Merges to `main` validate again, then deploy.

The reusable workflow examples live in [`examples/`](examples):

- [`examples/test.yml`](examples/test.yml): test only.
- [`examples/autoupdate.yml`](examples/autoupdate.yml): update only.
- [`examples/test-and-update.yml`](examples/test-and-update.yml): test, then update after successful `main` pushes.

## Current Example Workflow

This repository uses:

```yaml
name: Test and Update Avrae Collections

on:
  pull_request:
  push:

jobs:
  test:
    name: Test aliases and gvars
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: 1drturtle/avrae-ls@main
        with:
          test-path: .
          config-path: .github/avrae/ci.avraels.json
          avrae-token: ${{ secrets.AVRAE_TOKEN }}

  update:
    name: Update Avrae collections
    runs-on: ubuntu-latest
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v6

      - id: modified-files
        uses: jitterbit/get-changed-files@master
        with:
          format: "json"

      - uses: 1drturtle/avrae-autoupdate@main
        with:
          avrae_token: "${{ secrets.AVRAE_TOKEN }}"
          modified_files: "${{ steps.modified-files.outputs.added_modified }}"
          collections_id_file_name: "collections.json"
          gvars_id_file_name: "gvars.json"
```

If your default branch is not `main`, update the `github.ref` check in the `update` job.

## Current Repository Shape

This repo intentionally includes one collection alias and one gvar:

```text
.
├── .github
│   ├── avrae
│   │   └── ci.avraels.json
│   └── workflows
│       └── ci.yml
├── Collections
│   └── Test Aliases
│       └── test-alias
│           ├── test-alias.alias
│           ├── test-alias.alias-test
│           └── test-alias.md
├── gvars
│   ├── test-gvar.gvar
│   └── test-gvar.gvar-test
├── collections.json
└── gvars.json
```

The collection map in [`collections.json`](collections.json) connects the local collection folder to the Avrae collection ID:

```json
{
    "Collections/Test Aliases": "5fa19a9814a62cb7e811c5c4"
}
```

The gvar map in [`gvars.json`](gvars.json) connects the local gvar file to the Avrae gvar ID:

```json
{
    "gvars/test-gvar.gvar": "a290eddb-e86e-49e8-8122-be2b55aee094"
}
```

## Alias Layout

`avrae-autoupdate` expects aliases to be stored in folders that match the alias tree from Avrae. A top-level alias gets its own folder:

```text
Collections/Test Aliases/test-alias/test-alias.alias
Collections/Test Aliases/test-alias/test-alias.md
```

If `test-alias` had a subalias named `child`, that subalias would be nested under the parent alias folder:

```text
Collections/Test Aliases/test-alias/child/child.alias
Collections/Test Aliases/test-alias/child/child.md
```

A larger repository using the same pattern might look like this:

```text
.
├── Collections
│   └── Cool Collection
│       └── my-alias
│           ├── my-alias.alias
│           ├── my-alias.alias-test
│           └── my-alias.md
├── gvars
│   ├── helpers.gvar
│   └── helpers.gvar-test
├── collections.json
└── gvars.json
```

`avrae-ls` discovers tests by filename, so keep test files next to the alias or gvar they cover.

## CI Config

The test job uses [`.github/avrae/ci.avraels.json`](.github/avrae/ci.avraels.json):

```json
{
    "enableGvarFetch": true,
    "avraeService": {
        "token": "${AVRAE_TOKEN}"
    }
}
```

The workflow passes `secrets.AVRAE_TOKEN` to the action. The config uses `${AVRAE_TOKEN}` so the token is injected at runtime instead of committed to the repository.

## Example Alias Test

The sample alias test is [`Collections/Test Aliases/test-alias/test-alias.alias-test`](Collections/Test%20Aliases/test-alias/test-alias.alias-test):

```text
!test-alias
---
This is an Example Alias
---
name: Alias gives expected output
```

Alias tests start with the command to run, then compare the alias result with the expected output.

## Example Gvar Test

The sample gvar test is [`gvars/test-gvar.gvar-test`](gvars/test-gvar.gvar-test):

```text
return test_gvar.EXAMPLE_CONSTANT
---
3
---
name: example constant is correct
```

The test runner imports the sibling gvar module automatically, then compares the returned value with the expected result.

## Setup Checklist

1. Add aliases, snippets, docs, and gvars using the folder structure expected by `avrae-autoupdate`.
2. Add test files beside aliases and gvars that need coverage.
3. Add `.github/avrae/ci.avraels.json`.
4. Add `collections.json` and `gvars.json`.
5. Add a repository secret named `AVRAE_TOKEN`.
6. Copy `examples/test-and-update.yml` to `.github/workflows/ci.yml`, or adapt the existing workflow.
7. Open a pull request and confirm the test job passes.
8. Merge to `main` and confirm the update job publishes the changed files.

Note: the first commit you make will likely not work, since the "files changed" detector doesn't work well. Make another commit with a change to an alias and observe the workflow.

## More Details

Use the upstream docs for full behavior and edge cases:

- [`avrae-ls` alias and gvar tests](https://github.com/1drturtle/avrae-ls/blob/main/docs/alias-tests.md)
- [`avrae-autoupdate` setup](https://github.com/1drturtle/avrae-autoupdate/blob/main/README.md)
