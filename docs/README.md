## Installation

```shell
gh extension install ahmadnassri/gh-dependabot
```

### Upgrading

```shell
gh extension upgrade dependabot
```

## Usage

```shell
gh dependabot [list] [--repo OWNER/REPO]
gh dependabot <command> <pr> [--repo OWNER/REPO] [--dry-run]
```

### Arguments

| argument  | description                                                     |
| --------- | --------------------------------------------------------------- |
| `command` | Dependabot command to post (e.g. `rebase`, `recreate`, `merge`) |
| `pr`      | PR number to target, or `all` for all open Dependabot PRs       |

### Options

| option              | description                                                |
| ------------------- | ---------------------------------------------------------- |
| `--repo OWNER/REPO` | Target a specific repo (default: current directory's repo) |
| `--dry-run`         | List PRs that would be acted on, but do nothing            |

### Examples

```shell
# list all open Dependabot PRs
gh dependabot
gh dependabot list

# rebase a single PR
gh dependabot rebase 42

# rebase all open Dependabot PRs
gh dependabot rebase all

# preview without acting
gh dependabot recreate all --dry-run

# target a specific repo
gh dependabot merge 42 --repo owner/repo
```
