
# Git & GitHub — Engineering Handbook

> A practical reference for version control, collaborative development,
> open-source contributions, debugging, CI/CD and repository maintenance.

---

## Table of Contents

1. [Git Architecture and Fundamentals](#1-git-architecture-and-fundamentals)
2. [Configuration and Identity](#2-configuration-and-identity)
3. [Repository Initialization and Cloning](#3-repository-initialization-and-cloning)
4. [Status and File Tracking](#4-status-and-file-tracking)
5. [Staging Changes](#5-staging-changes)
6. [Commit Management](#6-commit-management)
7. [Branch Management](#7-branch-management)
8. [Remote Repository Management](#8-remote-repository-management)
9. [Fetch Pull and Push](#9-fetch-pull-and-push)
10. [Merge Operations](#10-merge-operations)
11. [Rebase Operations](#11-rebase-operations)
12. [Conflict Resolution](#12-conflict-resolution)
13. [Restore Operations](#13-restore-operations)
14. [Reset Operations](#14-reset-operations)
15. [Revert Operations](#15-revert-operations)
16. [Recovery and Reflog](#16-recovery-and-reflog)
17. [Stash Management](#17-stash-management)
18. [Worktree Management](#18-worktree-management)
19. [Commit History and Inspection](#19-commit-history-and-inspection)
20. [Diff and Comparison](#20-diff-and-comparison)
21. [Code Search and Blame](#21-code-search-and-blame)
22. [Regression Debugging with Bisect](#22-regression-debugging-with-bisect)
23. [Cherry-Pick Operations](#23-cherry-pick-operations)
24. [Tags and Releases](#24-tags-and-releases)
25. [Patch Management](#25-patch-management)
26. [Large Repository Management](#26-large-repository-management)
27. [Submodules](#27-submodules)
28. [Git Large File Storage](#28-git-large-file-storage)
29. [Ignore Rules and Repository Cleanup](#29-ignore-rules-and-repository-cleanup)
30. [Git Internals and Advanced Operations](#30-git-internals-and-advanced-operations)
31. [Authentication and Security](#31-authentication-and-security)
32. [GitHub CLI](#32-github-cli)
33. [GitHub Issues](#33-github-issues)
34. [Pull Requests and Code Reviews](#34-pull-requests-and-code-reviews)
35. [GitHub Actions and CI/CD](#35-github-actions-and-cicd)
36. [Build and Testing Troubleshooting](#36-build-and-testing-troubleshooting)
37. [Common Git Errors and Recovery](#37-common-git-errors-and-recovery)
38. [Open-Source Contribution Workflow](#38-open-source-contribution-workflow)
39. [Engineering Best Practices](#39-engineering-best-practices)
40. [Practical Exercises](#40-practical-exercises)
41. [Quick Command Reference](#41-quick-command-reference)
42. [Official Resources](#42-official-resources)

---

# 1. Git Architecture and Fundamentals

Git is a distributed version control system that records changes to files
and maintains the historical evolution of a project.

Unlike centralized version control systems, a normal Git clone contains
repository history locally. Developers can create branches, inspect history,
commit changes and perform many recovery operations without an internet
connection.

GitHub is a collaboration platform built around Git. It provides repository
hosting, pull requests, issue tracking, code reviews, automation, access
management and project coordination.

## 1.1 Git vs GitHub

| Git | GitHub |
|---|---|
| Version control system | Repository hosting and collaboration platform |
| Runs locally | Primarily operates online |
| Tracks source code changes | Facilitates collaborative development |
| Manages commits and branches | Manages pull requests and reviews |
| Supports offline operations | Provides remote synchronization |
| Open-source software | Hosted commercial platform |

## 1.2 Git's four operational areas

```mermaid
flowchart TD
    A["Working Directory"]
    B["Staging Area / Index"]
    C["Local Repository"]
    D["Remote Repository"]

    A -->|git add| B
    B -->|git commit| C
    C -->|git push| D
    D -->|git fetch| C
    B -->|git restore| A
    C -->|git restore --staged| B
```

### Working directory

The working directory contains the actual files currently available for
editing. Changes made here are not automatically included in a commit.

### Staging area

The staging area, also known as the index, represents the proposed snapshot
for the next commit. It allows developers to selectively include changes
rather than committing everything at once.

### Local repository

The local repository stores commits, branches, references and Git objects.
Its metadata is normally maintained inside the `.git` directory.

### Remote repository

A remote repository is another repository accessible through a network or
filesystem location. GitHub repositories are common examples.

## 1.3 File lifecycle

```mermaid
stateDiagram-v2
    [*] --> Untracked
    Untracked --> Staged: git add
    Staged --> Committed: git commit
    Committed --> Modified: Edit file
    Modified --> Staged: git add
    Staged --> Modified: git restore --staged
    Modified --> Committed: git restore
    Committed --> Staged: git rm
```

## 1.4 Important terminology

| Term | Explanation |
|---|---|
| Commit | A recorded project snapshot with metadata and parent references. |
| Branch | A movable reference pointing to a commit. |
| HEAD | Reference identifying the current checkout. |
| Index | The staging area used to construct the next commit. |
| SHA | An object identifier derived from a cryptographic hash. |
| Origin | Conventional name for the repository from which a clone was created. |
| Upstream | Conventional name for the original repository when working with forks. |
| Fork | A separately hosted repository derived from another repository. |
| Pull request | A proposal to integrate changes into another branch or repository. |
| Merge base | A common ancestor used when comparing or integrating histories. |
| Detached HEAD | A state in which HEAD directly references a commit rather than a branch. |
| Reflog | Local history of reference updates. |
| Remote-tracking branch | Local reference representing a previously fetched remote branch state. |

## 1.5 Commit relationships

```mermaid
gitGraph
    commit id: "Initial"
    commit id: "Configuration"
    branch feature
    checkout feature
    commit id: "Implementation"
    commit id: "Tests"
    checkout main
    commit id: "Documentation"
    merge feature
```

Git commits form a directed acyclic graph. Each ordinary commit references
its parent, while a merge commit can reference multiple parents.

A branch does not contain a separate copy of the entire repository history.
It is primarily a reference to a commit.

---

# 2. Configuration and Identity

Git configuration controls author identity, editors, authentication
integration, merge behavior and repository-specific preferences.

## 2.1 Configuration hierarchy

```mermaid
flowchart TD
    A["System Configuration"]
    B["Global User Configuration"]
    C["Local Repository Configuration"]
    D["Worktree Configuration, if enabled"]
    E["Command-Level Overrides"]

    A --> B --> C --> D --> E
```

More specific settings generally override less specific settings.

### `git --version`

```bash
git --version
```

Displays the installed Git version. Check this when a command is unavailable
or behaves differently from documentation, because newer features may not
exist in older installations.

### `git config --global user.name`

```bash
git config --global user.name "Your Name"
```

Sets the default author name used when creating commits. This identifies
the commit author but does not authenticate you with GitHub.

### `git config --global user.email`

```bash
git config --global user.email "your-email@example.com"
```

Configures the email address associated with new commits. Use a verified
GitHub email or GitHub-provided private email if you want commits attributed
to your account.

### `git config --local user.email`

```bash
git config --local user.email "work@example.com"
```

Overrides the global email address for the current repository. This is
useful when maintaining separate personal, academic and professional
identities.

### `git config --list`

```bash
git config --list
```

Displays the configuration entries visible to Git. Use it to inspect
settings affecting commit creation, remotes, authentication and repository
behavior.

### `git config --list --show-origin`

```bash
git config --list --show-origin
```

Displays configuration entries alongside the files from which they were
loaded. This helps identify unexpected overrides or conflicting settings.

### `git config --get`

```bash
git config --get user.email
```

Retrieves the effective value of a particular configuration key. It is
useful when troubleshooting individual settings without inspecting the
entire configuration.

### `git config --global --unset`

```bash
git config --global --unset user.email
```

Removes a particular global configuration entry. This does not remove
equivalent settings defined in system or repository-level configuration.

### `git config --global init.defaultBranch`

```bash
git config --global init.defaultBranch main
```

Sets the initial branch name for newly initialized repositories. It does
not rename existing branches or modify repositories that have already
been created.

### `git config --global core.editor`

```bash
git config --global core.editor "code --wait"
```

Configures VS Code as the editor used for commit messages, interactive
rebases and similar operations. The `--wait` option ensures Git waits until
the editing operation is completed.

### `git config --global fetch.prune`

```bash
git config --global fetch.prune true
```

Automatically removes stale remote-tracking references during fetches.
This keeps local references aligned with branches that still exist on
the remote.

### `git config --global pull.ff`

```bash
git config --global pull.ff only
```

Restricts pulls to fast-forward integration. When branches have diverged,
Git stops and allows you to explicitly choose how to reconcile the histories.

### `git config --global pull.rebase`

```bash
git config --global pull.rebase true
```

Configures Git to prefer rebasing local commits when pulling remote changes.
Use this only when it aligns with the team's workflow, because rebasing
recreates local commits.

### `git config --global rerere.enabled`

```bash
git config --global rerere.enabled true
```

Enables reuse of recorded conflict resolutions. Git can recognize certain
previously resolved conflicts and reuse their resolutions, reducing
repetitive work during rebases.

### `git config --global alias`

```bash
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all --decorate"
```

Creates shortcuts for frequently used Git commands. Aliases improve
productivity but should not conceal destructive operations behind
ambiguous names.

---

# 3. Repository Initialization and Cloning

## 3.1 Repository creation workflow

```mermaid
flowchart LR
    A["Existing Local Project"] -->|git init| B["Local Git Repository"]
    C["Existing Remote Repository"] -->|git clone| B
    B -->|git add| D["Staged Snapshot"]
    D -->|git commit| E["Recorded Commit"]
    E -->|git push| F["GitHub Repository"]
```

### `git init`

```bash
git init
```

Initializes a Git repository in the current directory by creating its
repository metadata. Existing project files remain unchanged until you
stage and commit them.

### `git init -b`

```bash
git init -b main
```

Initializes a repository with an explicitly named initial branch. This
avoids needing to rename the branch after creating the first commit.

### `git clone`

```bash
git clone https://github.com/OWNER/REPOSITORY.git
```

Downloads a remote repository and creates a local working directory.
Git also configures the source repository as `origin` and normally checks
out its default branch.

### Clone into a custom directory

```bash
git clone REPOSITORY_URL custom-directory
```

Clones the repository into a directory with a name of your choice. This
is useful when maintaining multiple versions or avoiding directory-name
conflicts.

### `git clone -b`

```bash
git clone -b develop REPOSITORY_URL
```

Clones a repository and initially checks out the specified branch or tag.
This is useful when development occurs on a branch other than the
repository's default branch.

### `git clone --single-branch`

```bash
git clone --single-branch -b main REPOSITORY_URL
```

Restricts the initial clone and normal fetch configuration to a selected
branch. It reduces unnecessary history retrieval when other branches are
not relevant to your work.

### `git clone --depth`

```bash
git clone --depth 1 REPOSITORY_URL
```

Creates a shallow clone containing limited commit history. It reduces
initial download size but restricts operations that require historical
commits, such as some blame and bisect investigations.

### `git clone --filter=blob:none`

```bash
git clone --filter=blob:none REPOSITORY_URL
```

Creates a partial clone that defers downloading file-content objects
until they are required. The checked-out working tree still needs its
actual files, so this is most useful when combined with sparse checkout.

### `git clone --recurse-submodules`

```bash
git clone --recurse-submodules REPOSITORY_URL
```

Clones the main repository and initializes its registered submodules.
Use this when project source code depends on other repositories stored
as submodule references.

### `git clone --no-checkout`

```bash
git clone --no-checkout REPOSITORY_URL
```

Downloads repository data without immediately populating the working
directory. It is useful when you want to configure sparse checkout or
select a particular revision before materializing files.

### `git clone --bare`

```bash
git clone --bare REPOSITORY_URL repository.git
```

Creates a repository without a normal working directory. Bare repositories
are commonly used for hosting, repository transfers and specialized
backup workflows rather than application development.

### `git rev-parse --show-toplevel`

```bash
git rev-parse --show-toplevel
```

Displays the root directory of the current Git working tree. This is
particularly helpful when executing commands from deeply nested project
modules.

### `git rev-parse --is-inside-work-tree`

```bash
git rev-parse --is-inside-work-tree
```

Checks whether the current location belongs to a Git working tree. It is
useful in automation scripts that need to validate their execution context.

---

# 4. Status and File Tracking

Before performing any significant Git operation, understand the current
repository state.

### `git status`

```bash
git status
```

Displays the current branch, staged changes, unstaged changes, untracked
files and unresolved conflicts. This should be the first command used
when repository state is unclear.

### `git status -sb`

```bash
git status -sb
```

Displays a compact status summary with branch information. When tracking
information is available, it also indicates whether the local branch is
ahead of or behind its upstream branch.

### `git status --short`

```bash
git status --short
```

Displays file states using abbreviated status codes. It is particularly
useful when reviewing repositories containing many changed files.

### Status codes

| Code | Meaning |
|---|---|
| M | Modified |
| A | Added |
| D | Deleted |
| R | Renamed |
| C | Copied |
| ?? | Untracked |
| !! | Ignored |
| UU | Unmerged conflict |
| AM | Staged addition followed by unstaged modification |
| MM | Modified in both index and working directory |

The first status column represents the index and the second represents
the working directory, except for special states such as conflicts.

### `git status --ignored`

```bash
git status --ignored
```

Includes ignored files in the status output. This helps investigate
missing configuration files, generated artifacts and dependency directories.

### `git ls-files`

```bash
git ls-files
```

Lists files represented in the Git index. Use it to verify whether a file
is tracked rather than merely present in the working directory.

### `git ls-files --others --exclude-standard`

```bash
git ls-files --others --exclude-standard
```

Lists untracked files while respecting standard ignore rules. This helps
identify newly created source files that have not yet been staged.

### `git ls-files --stage`

```bash
git ls-files --stage
```

Displays index entries, including object identifiers, file modes and
staging information. It is useful for investigating executable permissions
and unresolved merge conflicts.

### `git ls-files --eol`

```bash
git ls-files --eol
```

Displays line-ending information for tracked files. Use this when scripts
or configuration files behave differently on Windows and Linux.

### `git ls-tree`

```bash
git ls-tree -r --name-only HEAD
```

Lists files contained in a particular committed tree. Unlike inspecting
the working directory, this shows the files recorded in the specified
revision.

---

# 5. Staging Changes

Staging allows developers to construct intentional commits containing
only the changes relevant to a particular task.

## 5.1 Selective staging

```mermaid
flowchart LR
    A["Modified Source File"]
    B["Change 1: Bug Fix"]
    C["Change 2: Debug Logging"]
    D["Change 3: Unrelated Refactor"]
    E["Staging Area"]
    F["Focused Commit"]

    A --> B
    A --> C
    A --> D
    B -->|git add -p| E
    E --> F
```

### `git add file`

```bash
git add src/UserService.java
```

Stages the current contents of the specified file. Any subsequent edits
remain unstaged until you run the command again.

### `git add directory`

```bash
git add src/
```

Stages additions, modifications and deletions within the selected directory.
This is useful when a contribution is restricted to a particular module.

### `git add .`

```bash
git add .
```

Stages changes under the current directory. Although convenient, it can
include unrelated changes, so inspect the staged diff before committing.

### `git add -A`

```bash
git add -A
```

Stages additions, modifications and deletions throughout the repository.
Use it when the entire change set intentionally belongs to one commit.

### `git add -u`

```bash
git add -u
```

Stages modifications and deletions of already tracked files. It excludes
new untracked files, which is useful when temporary files are present.

### `git add -p`

```bash
git add -p
```

Interactively stages individual portions of changes, known as hunks.
This is especially valuable when a file contains multiple unrelated
modifications that should be committed separately.

### Interactive staging options

| Option | Purpose |
|---|---|
| y | Stage the current hunk |
| n | Do not stage the current hunk |
| s | Split the hunk into smaller hunks |
| e | Manually edit the patch |
| q | Exit interactive staging |
| ? | Display available options |

### `git add -i`

```bash
git add -i
```

Opens an interactive staging interface for managing file-level and
patch-level changes. It provides more control than staging all files
with a single command.

### `git add -N`

```bash
git add -N new-file.java
```

Records the intention to add a new file without staging its complete
contents. This makes the file visible in ordinary diff operations and
supports selective staging of its contents.

### `git restore --staged`

```bash
git restore --staged src/UserService.java
```

Removes the selected file's changes from the staging area while preserving
the working-directory edits. Use it when a file was staged accidentally.

### `git diff --cached`

```bash
git diff --cached
```

Displays the differences between the staging area and the current commit.
This is the exact tracked-file change set intended for the next commit.

---

# 6. Commit Management

A good commit represents a coherent, understandable change that can be
reviewed, tested and investigated independently.

## 6.1 Commit lifecycle

```mermaid
flowchart TD
    A["Implement Change"]
    B["Review Working Diff"]
    C["Stage Relevant Files"]
    D["Review Staged Diff"]
    E["Execute Relevant Tests"]
    F{"Tests Pass?"}
    G["Create Commit"]
    H["Investigate and Correct"]

    A --> B --> C --> D --> E --> F
    F -->|Yes| G
    F -->|No| H --> B
```

### `git commit -m`

```bash
git commit -m "fix: validate registration input"
```

Creates a commit containing the currently staged changes. The commit
message should communicate the purpose of the change rather than merely
listing modified files.

### `git commit -am`

```bash
git commit -am "fix: update validation logic"
```

Stages modifications and deletions of tracked files before committing.
It does not include new untracked files, so verify whether newly created
tests or source files need separate staging.

### `git commit`

```bash
git commit
```

Opens the configured editor for writing a commit message. This is useful
when a change requires a detailed explanation of its motivation,
implementation and compatibility considerations.

### `git commit --amend`

```bash
git commit --amend
```

Replaces the latest commit with a new commit containing the updated
message and staged snapshot. Since the commit identifier changes, avoid
amending shared commits without coordination.

### `git commit --amend --no-edit`

```bash
git add forgotten-test.java
git commit --amend --no-edit
```

Adds newly staged changes to the replacement of the latest commit while
retaining its existing message. This is useful for correcting incomplete
local commits before publication.

### `git commit -s`

```bash
git commit -s -m "fix: resolve validation issue"
```

Adds a `Signed-off-by` trailer using the configured author identity.
Some open-source projects require this to certify contributions under
their Developer Certificate of Origin policy.

### `git commit -S`

```bash
git commit -S -m "feat: add reporting endpoint"
```

Cryptographically signs a commit using a configured signing mechanism.
Unlike DCO sign-off, cryptographic signing allows supported systems to
verify the signature associated with the commit.

### `git commit --dry-run`

```bash
git commit --dry-run
```

Displays information about what would be included in a commit without
creating it. This provides an additional verification step before
recording important changes.

### `git commit --allow-empty`

```bash
git commit --allow-empty -m "ci: trigger verification"
```

Creates a commit without modifying the project snapshot. It can be useful
when intentionally triggering commit-based automation, provided the
repository's workflow permits it.

### `git commit --fixup`

```bash
git commit --fixup TARGET_SHA
```

Creates a commit intended to be combined with an earlier commit during
interactive rebase. It is useful for addressing review feedback while
preserving a clean final commit series.

## 6.2 Conventional commit examples

| Prefix | Purpose |
|---|---|
| feat | Introduce functionality |
| fix | Correct a defect |
| test | Add or improve tests |
| refactor | Improve internal structure without intentional behavior changes |
| docs | Update documentation |
| perf | Improve performance |
| build | Modify build configuration or dependencies |
| ci | Modify automation |
| chore | Perform maintenance |
| revert | Reverse a previous change |

Example:

```text
fix(auth): reject expired verification tokens

Validate token expiry before processing account verification.
Add regression coverage for expired and valid tokens.
```

Follow the project's established commit conventions rather than
introducing a new convention without approval.

---

# 7. Branch Management

Branches allow independent development without immediately affecting
the primary integration branch.

## 7.1 Parallel development

```mermaid
gitGraph
    commit id: "Initial"
    commit id: "Base"
    branch feature-auth
    checkout feature-auth
    commit id: "Auth"
    checkout main
    branch fix-validation
    checkout fix-validation
    commit id: "Validation"
    checkout main
    merge fix-validation
    merge feature-auth
```

### `git branch`

```bash
git branch
```

Lists local branches and identifies the currently checked-out branch.
Use it to confirm your development context before modifying files.

### `git branch -r`

```bash
git branch -r
```

Lists remote-tracking branches known to the local repository. These
references reflect previously fetched information and may not represent
the remote's current state until you fetch again.

### `git branch -a`

```bash
git branch -a
```

Lists both local and remote-tracking branches. This is useful when locating
a branch that exists remotely but has not yet been created locally.

### `git branch -vv`

```bash
git branch -vv
```

Displays local branches, their latest commits and configured tracking
relationships. It helps diagnose incorrect upstream configuration and
branch divergence.

### `git branch branch-name`

```bash
git branch feature-reporting
```

Creates a new branch pointing to the current commit without switching to
it. The working directory remains associated with the existing checkout.

### `git switch`

```bash
git switch feature-reporting
```

Switches the working directory to an existing branch. Git may refuse the
operation if switching would overwrite incompatible local changes.

### `git switch -c`

```bash
git switch -c fix/issue-123
```

Creates a new branch and switches to it immediately. This is the preferred
modern command for starting an isolated contribution.

### Create a branch from upstream

```bash
git fetch upstream
git switch -c fix/issue-123 upstream/main
```

Creates a contribution branch from the latest fetched upstream main
reference. This prevents unrelated changes from your personal default
branch entering the contribution.

### `git switch -`

```bash
git switch -
```

Switches back to the previously checked-out branch. It is convenient
when alternating between a feature branch and a baseline branch.

### `git checkout`

```bash
git checkout feature-reporting
```

Switches branches using Git's older multipurpose checkout command.
Modern Git separates branch switching and file restoration into
`git switch` and `git restore` for greater clarity.

### `git checkout -b`

```bash
git checkout -b feature-reporting
```

Creates and switches to a branch using the older checkout syntax.
It remains common in project documentation and older Git installations.

### `git branch -m`

```bash
git branch -m improved-branch-name
```

Renames the current local branch while preserving its commit history.
If the old branch was published, remote references and tracking
configuration may require separate updates.

### `git branch -d`

```bash
git branch -d feature-reporting
```

Deletes a local branch when Git considers its history safely merged.
This is preferable to forced deletion because it provides protection
against accidentally losing unmerged work.

### `git branch -D`

```bash
git branch -D abandoned-feature
```

Force-deletes a local branch even when it contains unmerged commits.
Use it only after confirming that the commits are backed up or no
longer needed.

### `git branch --contains`

```bash
git branch --contains COMMIT_SHA
```

Lists branches containing the specified commit in their reachable
history. It is useful when determining whether a bug fix has reached
a particular development or release branch.

### `git branch --merged`

```bash
git branch --merged main
```

Lists branches whose tips are reachable from the specified commit.
It helps identify completed branches that may be candidates for cleanup.

### `git branch --no-merged`

```bash
git branch --no-merged main
```

Lists branches whose tips are not reachable from the specified commit.
A squash-merged branch can appear here because its original commit
identifiers were not integrated directly.

### `git branch --set-upstream-to`

```bash
git branch --set-upstream-to=origin/feature-reporting
```

Configures the tracking relationship for the current branch. This allows
status, pull and push operations to use the appropriate remote-tracking
reference.

## 7.2 Detached HEAD

```mermaid
flowchart TD
    A["Commit A"] --> B["Commit B"] --> C["Commit C"]
    D["main"] --> C
    E["HEAD: detached"] --> B
    F["New recovery branch"] -.-> B
```

### `git switch --detach`

```bash
git switch --detach COMMIT_SHA
```

Checks out a specific commit without attaching HEAD to a branch.
This is useful for testing historical versions without moving an
existing branch reference.

### Preserve work created in detached HEAD

```bash
git switch -c recovered-work
```

Creates a branch pointing to the currently checked-out commit.
Use this before leaving detached HEAD if you have created commits
that need to remain easily accessible.

---

# 8. Remote Repository Management

Remote names are local aliases for repository locations.

In open-source development, `origin` usually refers to your fork and
`upstream` refers to the original organization repository.

## 8.1 Fork architecture

```mermaid
flowchart TD
    A["Organization Repository"]
    B["Your GitHub Fork"]
    C["Local Repository"]
    D["Contribution Branch"]

    A -->|Fork| B
    B -->|Clone| C
    A -->|Fetch upstream| C
    C --> D
    D -->|Push origin| B
    B -->|Pull Request| A
```

### `git remote`

```bash
git remote
```

Lists the remote aliases configured in the current repository.
It does not display their URLs or verify that the repositories are
currently reachable.

### `git remote -v`

```bash
git remote -v
```

Displays configured fetch and push URLs for each remote.
Always inspect this before pushing when working with forks or
multiple organizational repositories.

### `git remote add`

```bash
git remote add origin REPOSITORY_URL
```

Registers a repository location under the specified remote alias.
It does not automatically download the remote's commits.

### Add an upstream repository

```bash
git remote add upstream ORIGINAL_REPOSITORY_URL
```

Registers the original organization repository as an additional remote.
This allows you to retrieve upstream changes independently of your fork.

### `git remote show`

```bash
git remote show upstream
```

Displays information about the remote's branches, default branch and
tracking relationships. By default, Git may contact the remote to
retrieve current information.

### `git remote set-url`

```bash
git remote set-url origin NEW_REPOSITORY_URL
```

Changes the configured URL for an existing remote.
It is useful when a repository is renamed or when switching between
HTTPS and SSH authentication.

### `git remote rename`

```bash
git remote rename origin old-origin
```

Renames a remote alias and updates associated local configuration.
The actual repository hosted at the remote location is unaffected.

### `git remote remove`

```bash
git remote remove upstream
```

Removes a remote's local configuration and associated remote-tracking
references. It does not delete the repository from GitHub.

### `git remote prune`

```bash
git remote prune origin
```

Removes stale local remote-tracking references for branches that no
longer exist remotely. It does not delete ordinary local branches.

### `git ls-remote`

```bash
git ls-remote --heads upstream
```

Queries branch references directly from the remote repository.
This is useful for checking remote branch availability without
performing a full fetch.

---

# 9. Fetch Pull and Push

## 9.1 Fetch operation

```mermaid
sequenceDiagram
    participant R as Remote Repository
    participant T as Remote-Tracking Reference
    participant L as Local Branch

    L->>R: git fetch
    R-->>T: Download objects and update reference
    Note over L: Local branch remains unchanged
```

### `git fetch origin`

```bash
git fetch origin
```

Downloads available objects and updates configured remote-tracking
references from origin. It does not automatically merge those changes
into the current branch.

### `git fetch upstream`

```bash
git fetch upstream
```

Retrieves the latest available changes from the original organization
repository. This is an essential operation before starting a new
open-source contribution.

### `git fetch --all`

```bash
git fetch --all
```

Fetches from all normally configured remotes.
Use it when maintaining several remote repositories and you need
their latest available reference states.

### `git fetch --prune`

```bash
git fetch --prune
```

Fetches updates and removes stale remote-tracking references.
It helps prevent deleted remote branches from appearing as though
they are still active.

### `git fetch --tags`

```bash
git fetch --tags
```

Fetches remote tags in addition to normal fetch behavior.
This is useful when investigating releases or historical versions.

## 9.2 Pull operation

```mermaid
flowchart TD
    A["git pull"]
    B["Fetch Remote Changes"]
    C{"Integration Strategy"}
    D["Merge"]
    E["Rebase"]
    F["Fast-Forward Only"]
    G["Updated Local Branch"]
    H["Stop if Diverged"]

    A --> B --> C
    C --> D --> G
    C --> E --> G
    C --> F
    F -->|Possible| G
    F -->|Not possible| H
```

### `git pull`

```bash
git pull
```

Fetches remote changes and integrates them into the current branch
according to the configured pull strategy. Because integration can
modify local history or files, inspect repository status before pulling.

### `git pull --rebase`

```bash
git pull --rebase
```

Fetches remote changes and reapplies applicable local commits on top
of the updated remote history. This can maintain a linear history
but changes the identifiers of replayed commits.

### `git pull --ff-only`

```bash
git pull --ff-only
```

Updates the current branch only when a fast-forward is possible.
If the local and remote histories have diverged, Git stops without
automatically creating a merge commit.

## 9.3 Push operation

```mermaid
sequenceDiagram
    participant L as Local Branch
    participant R as Remote Repository
    L->>R: git push
    R->>R: Validate permissions and branch rules
    alt Update permitted
        R-->>L: Push accepted
    else Update rejected
        R-->>L: Authentication, divergence or ruleset error
    end
```

### `git push`

```bash
git push
```

Uploads the required local Git objects and requests an update to the
configured remote reference. The operation can be rejected because
of permissions, branch protection or divergent history.

### `git push -u`

```bash
git push -u origin fix/issue-123
```

Publishes the branch and establishes its upstream tracking relationship.
Subsequent pushes can normally use the shorter `git push` command.

### Push a specific branch

```bash
git push origin feature-reporting
```

Requests an update to the corresponding branch on origin using the
specified local branch. This is useful when you want to explicitly
control which branch is published.

### `git push --delete`

```bash
git push origin --delete feature-reporting
```

Deletes the specified branch from the remote repository when permissions
allow it. The corresponding local branch is not automatically deleted.

### `git push --dry-run`

```bash
git push --dry-run
```

Previews the requested push without updating remote references.
It is useful for checking the intended destination, although it does
not guarantee that every server-side rule will accept the real push.

### `git push --force-with-lease`

```bash
git push --force-with-lease origin fix/issue-123
```

Requests a non-fast-forward update while checking the expected remote
reference. It is safer than unconditional force-push but still requires
care, particularly if background fetches update tracking references.

Use only when intentionally rewriting a branch you control and when
repository policies permit it.

### `git push --force`

```bash
git push --force origin feature-reporting
```

Requests a remote reference update even when the update is not a
fast-forward. This can overwrite other contributors' branch history
and should not be used as a routine solution to push rejection.

---

# 10. Merge Operations

Merge integrates histories while preserving existing commit identities.

## 10.1 Fast-forward merge

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    checkout feature
    commit id: "C"
    commit id: "D"
```

If main still points to B, it can move directly to D without creating
a separate merge commit.

## 10.2 Three-way merge

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    checkout feature
    commit id: "Feature"
    checkout main
    commit id: "Main Update"
    merge feature id: "Merge Commit"
```

### `git merge`

```bash
git merge feature-reporting
```

Integrates the specified branch into the currently checked-out branch.
Git performs a fast-forward when appropriate or creates a merge commit
when histories require explicit integration.

### `git merge --ff-only`

```bash
git merge --ff-only upstream/main
```

Allows integration only when the current branch can advance directly
to the target commit. This is particularly useful when synchronizing
a personal default branch with upstream.

### `git merge --no-ff`

```bash
git merge --no-ff feature-reporting
```

Creates an explicit merge commit even when fast-forward integration
would otherwise be possible. It preserves a visible integration
boundary in the commit history.

### `git merge --squash`

```bash
git merge --squash feature-reporting
git commit -m "feat: add reporting module"
```

Combines the feature branch's changes into the staging area without
recording a normal merge relationship. The resulting commit contains
the combined changes rather than the feature's original commit history.

### `git merge --no-commit --no-ff`

```bash
git merge --no-commit --no-ff feature-reporting
```

Performs integration but pauses before creating the merge commit.
This allows you to inspect the combined result and execute tests
before recording the merge.

### `git merge --abort`

```bash
git merge --abort
```

Attempts to cancel an unfinished merge and restore the pre-merge state.
Recovery may be incomplete when unrelated uncommitted changes existed
before the merge began.

### `git merge --continue`

```bash
git merge --continue
```

Completes an interrupted merge after conflicts have been resolved and
staged. Git may open the configured editor to finalize the merge message.

### `git merge-base`

```bash
git merge-base main feature-reporting
```

Finds a common ancestor used for history comparison and integration.
It is useful when determining which changes belong specifically to
a feature branch.

---

# 11. Rebase Operations

Rebase moves a series of changes onto another base by recreating commits.

## 11.1 Before rebase

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    checkout feature
    commit id: "E"
    commit id: "F"
    checkout main
    commit id: "C"
    commit id: "D"
```

## 11.2 After rebase

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "C"
    commit id: "D"
    branch feature
    checkout feature
    commit id: "E-prime"
    commit id: "F-prime"
```

The feature commits have been recreated on top of D.
Their commit identifiers differ from the original E and F.

### `git rebase main`

```bash
git rebase main
```

Reapplies applicable commits from the current branch on top of main.
This is useful for updating a feature branch while maintaining a
linear development history.

### `git rebase upstream/main`

```bash
git fetch upstream
git rebase upstream/main
```

Rebases your contribution onto the latest fetched upstream main
reference. It is a common way to update open-source pull requests
when the project prefers a linear history.

### `git rebase -i`

```bash
git rebase -i HEAD~5
```

Opens an interactive editor for rewriting a selected series of
commits. You can reorganize, combine, edit or remove commits before
publishing a clean contribution.

### Interactive rebase operations

| Operation | Purpose |
|---|---|
| pick | Preserve a commit |
| reword | Modify its message |
| edit | Pause to modify its contents |
| squash | Combine with the previous commit and edit the message |
| fixup | Combine with the previous commit, normally discarding its message |
| drop | Remove a commit |
| exec | Execute a shell command |

### `git rebase --autosquash`

```bash
git rebase -i --autosquash upstream/main
```

Automatically arranges compatible fixup and squash commits next to
their intended target commits. This simplifies cleaning up review
feedback before finalizing a contribution.

### `git rebase --continue`

```bash
git rebase --continue
```

Continues replaying commits after the current conflicts have been
resolved and staged. Additional conflicts may occur as subsequent
commits are processed.

### `git rebase --abort`

```bash
git rebase --abort
```

Cancels an ongoing rebase and attempts to restore the original branch
state. Use it when the rebase strategy was incorrect or the conflict
resolution becomes unsafe.

### `git rebase --skip`

```bash
git rebase --skip
```

Skips the commit currently being replayed. Only use it when the
commit's changes are redundant or intentionally unwanted, because
skipping can remove required functionality.

### `git rebase --autostash`

```bash
git rebase --autostash main
```

Temporarily stores compatible local modifications before rebasing and
attempts to reapply them afterward. Reapplying those modifications
can itself produce conflicts.

### `git rebase --onto`

```bash
git rebase --onto main old-base feature
```

Moves a selected commit range from one base to another.
This is useful when a feature was created from the wrong branch
or depends on commits that should not enter the final contribution.

## 11.3 Merge vs rebase

| Consideration | Merge | Rebase |
|---|---|---|
| Existing commit identities | Preserved | Recreated for replayed commits |
| History | Can contain integration branches | Usually more linear |
| Shared branch suitability | Generally suitable | Requires coordination |
| Conflict handling | Usually one integration operation | May occur for several commits |
| Typical use | Integrating completed work | Updating personal feature branches |

---

# 12. Conflict Resolution

Conflicts occur when Git cannot automatically determine how competing
changes should be integrated.

## 12.1 Conflict resolution workflow

```mermaid
flowchart TD
    A["Merge / Rebase / Cherry-Pick"]
    B{"Conflict Detected?"}
    C["Inspect git status"]
    D["Understand Both Changes"]
    E["Resolve Correct Behavior"]
    F["Stage Resolved Files"]
    G["Continue Operation"]
    H["Run Tests"]
    I["Operation Complete"]

    A --> B
    B -->|No| H
    B -->|Yes| C --> D --> E --> F --> G
    G --> B
    H --> I
```

### Example conflict

```java
<<<<<<< HEAD
return userRepository.findByEmail(email);
=======
return userRepository.findActiveByEmail(email);
>>>>>>> feature
```

The correct resolution depends on application requirements.
Do not automatically retain one side without understanding the
behavior introduced by both changes.

### `git status`

```bash
git status
```

Identifies unresolved files and the Git operation currently in progress.
It also provides guidance on whether you need to continue, commit or
abort the operation.

### `git diff --name-only --diff-filter=U`

```bash
git diff --name-only --diff-filter=U
```

Lists files that remain unmerged. This is useful when a large integration
contains many changed files but only a subset requires manual resolution.

### `git diff --cc`

```bash
git diff --cc
```

Displays a combined diff that can help inspect conflicted changes.
It provides additional context when comparing the competing versions
in an unresolved merge.

### `git ls-files -u`

```bash
git ls-files -u
```

Displays unmerged index entries for conflicted files. Depending on
the conflict, these entries represent the common base, ours and theirs.

### Inspect the common ancestor

```bash
git show :1:path/to/File.java
```

Displays the common-base version of a conflicted file when available.
This helps determine how both sides independently modified the
original implementation.

### Inspect ours

```bash
git show :2:path/to/File.java
```

Displays the index's ours version without modifying the working file.
Use it to understand one side of a conflict before deciding how
the final implementation should behave.

### Inspect theirs

```bash
git show :3:path/to/File.java
```

Displays the index's theirs version when available.
Comparing it with the base and ours versions provides a clearer
understanding of competing changes.

### `git checkout --ours`

```bash
git checkout --ours -- path/to/File.java
```

Replaces the working file with the index's ours version.
This can discard the other side's changes for that file, so use it
only when that behavior is intentional.

### `git checkout --theirs`

```bash
git checkout --theirs -- path/to/File.java
```

Replaces the working file with the index's theirs version.
During rebase, ours and theirs have different practical meanings
from an ordinary branch merge.

### `git mergetool`

```bash
git mergetool
```

Launches the configured merge-resolution tool for conflicted files.
Graphical tools can make complex three-way comparisons easier to
understand.

### `git add resolved-file`

```bash
git add path/to/File.java
```

Records the resolved working file in the staging area and marks
its conflict as resolved. Staging does not prove the resolution
is logically correct, so testing remains necessary.

### `git rerere`

```bash
git rerere
```

Records or reuses compatible conflict-resolution information when
the feature is enabled. It can reduce repetitive manual resolutions
during recurring integration operations.

### `git rerere diff`

```bash
git rerere diff
```

Displays differences between recorded conflict preimages and current
resolutions. Use it to inspect what Git is learning or reusing.

## 12.2 Conflict stages

```mermaid
flowchart TD
    A["Stage 1: Common Base"]
    B["Stage 2: Ours"]
    C["Stage 3: Theirs"]
    D["Manual Resolution"]
    E["Stage 0: Resolved Index Entry"]

    A --> B
    A --> C
    B --> D
    C --> D
    D -->|git add| E
```

After resolving conflicts, always run the affected tests and inspect
the final diff for unintended behavior changes.

---

# 13. Restore Operations

Restore modifies file contents or staging state without normally moving
the current branch reference.

```mermaid
flowchart LR
    A["Committed Snapshot"]
    B["Staging Area"]
    C["Working Directory"]

    A -->|restore --staged| B
    B -->|restore| C
    A -->|restore --source=HEAD| C
```

### `git restore file`

```bash
git restore src/UserService.java
```

Restores the working file from its staged version.
This discards unstaged modifications to that file, so inspect the
diff before using it.

### `git restore .`

```bash
git restore .
```

Discards unstaged tracked-file changes under the current directory.
It does not normally delete untracked files, but discarded tracked
edits may not be recoverable through Git.

### `git restore --staged`

```bash
git restore --staged src/UserService.java
```

Resets the selected index entry to the committed version while
preserving working-directory changes. Use it to correct accidental
staging without losing your implementation.

### `git restore --source=HEAD`

```bash
git restore --source=HEAD src/UserService.java
```

Restores the working file directly from the current commit.
Unlike the default restore operation, this explicitly uses HEAD
rather than the staging area as the source.

### Restore from a historical commit

```bash
git restore --source=COMMIT_SHA -- path/to/File.java
```

Retrieves a file's contents from a specified historical commit.
This is useful when recovering an earlier implementation without
switching the entire repository to that revision.

### Restore both index and working directory

```bash
git restore --source=HEAD --staged --worktree -- path/to/File.java
```

Resets both the staged and working versions to the current committed
snapshot. This discards all staged and unstaged changes for the
selected file.

### `git restore -p`

```bash
git restore -p src/UserService.java
```

Interactively restores selected portions of a file.
It is safer than restoring the entire file when some modifications
are still required.

---

# 14. Reset Operations

Reset can change the current branch reference and optionally modify
the staging area and working directory.

## 14.1 Reset modes

```mermaid
flowchart TD
    A["git reset"]
    B["--soft"]
    C["--mixed"]
    D["--hard"]

    A --> B
    A --> C
    A --> D

    B --> E["Move Branch Reference"]
    C --> F["Move Branch + Reset Index"]
    D --> G["Move Branch + Reset Index + Working Tree"]
```

### `git reset --soft`

```bash
git reset --soft HEAD~1
```

Moves the current branch back by one commit while preserving the
index and working directory. The removed commit's changes normally
remain staged, making this useful for reorganizing local commits.

### `git reset --mixed`

```bash
git reset --mixed HEAD~1
```

Moves the branch backward and resets the index to the selected
commit. Working-directory changes remain available for editing
and selective restaging.

### `git reset --hard`

```bash
git reset --hard HEAD~1
```

Moves the branch backward and resets the index and tracked working
files to the selected commit. It can permanently destroy uncommitted
changes and should never be used without inspecting repository state.

### Reset to upstream

```bash
git fetch upstream
git branch backup-before-reset
git reset --hard upstream/main
```

Makes the current branch match the fetched upstream main commit.
The backup branch preserves committed history, but it does not
preserve uncommitted working-directory changes.

Back up or stash required uncommitted changes separately.

### `git reset HEAD file`

```bash
git reset HEAD src/UserService.java
```

Resets the selected file's index entry without modifying the
working file. It is the older equivalent of common
`git restore --staged` usage.

### `git reset --merge`

```bash
git reset --merge ORIG_HEAD
```

Can undo certain integration operations while preserving compatible
local changes. Inspect ORIG_HEAD before using it because other
operations may have overwritten that reference.

## 14.2 Reset comparison

| Mode | Branch moves | Index resets | Working files reset |
|---|---|---|---|
| Soft | Yes | No | No |
| Mixed | Yes | Yes | No |
| Hard | Yes | Yes | Yes |

## 14.3 Safety decision

```mermaid
flowchart TD
    A["Need to Undo Changes"]
    B{"Already Published?"}
    C["Prefer git revert"]
    D{"Preserve Staging?"}
    E["Soft Reset"]
    F{"Preserve Working Files?"}
    G["Mixed Reset"]
    H["Back Up and Verify"]
    I["Hard Reset if Necessary"]

    A --> B
    B -->|Yes| C
    B -->|No| D
    D -->|Yes| E
    D -->|No| F
    F -->|Yes| G
    F -->|No| H --> I
```

---

# 15. Revert Operations

Revert creates new commits that reverse earlier changes without removing
the original commits from history.

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "Faulty Change"
    commit id: "Revert Faulty Change"
```

### `git revert`

```bash
git revert COMMIT_SHA
```

Creates a new commit that reverses the changes introduced by the
specified commit. It is generally the preferred approach for undoing
changes that have already been shared with other developers.

### `git revert HEAD`

```bash
git revert HEAD
```

Creates a new commit reversing the latest commit's changes.
The original commit remains part of the repository history.

### `git revert --no-commit`

```bash
git revert --no-commit COMMIT_SHA
```

Applies the inverse changes to the index and working directory
without immediately creating a commit. This allows inspection,
testing or combining multiple reversals into one commit.

### Revert a merge commit

```bash
git revert -m 1 MERGE_COMMIT_SHA
```

Reverses a merge relative to its selected mainline parent.
This requires understanding the merge's parent order and can affect
how subsequent merges integrate the reverted history.

### `git revert --continue`

```bash
git revert --continue
```

Continues a revert operation after conflicts have been resolved
and staged. It completes the pending reversal using the corrected
working state.

### `git revert --abort`

```bash
git revert --abort
```

Cancels an unfinished revert operation.
Use it when the selected commit was incorrect or the reversal
requires a different implementation strategy.

## 15.1 Restore vs reset vs revert

| Operation | Primary purpose | Rewrites branch history |
|---|---|---|
| Restore | Recover or discard file changes | No |
| Reset | Move a branch or reset staging | Potentially |
| Revert | Reverse committed behavior | No |
| Amend | Replace the latest commit | Yes |
| Rebase | Recreate commits on another base | Yes |

---

# 16. Recovery and Reflog

Git retains local records of many reference movements, allowing
developers to recover commits after accidental resets, rebases
and branch deletions.

## 16.1 Recovery architecture

```mermaid
flowchart TD
    A["Commit A"]
    B["Commit B"]
    C["Commit C: Lost Branch Tip"]
    D["Current Branch after Reset"]
    E["Reflog Entry"]
    F["Recovery Branch"]

    A --> B --> C
    D --> B
    E -.-> C
    F -.-> C
```

### `git reflog`

```bash
git reflog
```

Displays recent movements of HEAD, including commits, branch switches,
resets and rebases. It is one of the most useful recovery tools
when committed work appears to have disappeared.

### `git reflog --all`

```bash
git reflog --all
```

Displays reflog entries across available local references.
Use it when the required commit cannot be located in HEAD's
recent movement history.

### Inspect a previous reflog entry

```bash
git show "HEAD@{1}"
```

Displays the commit referenced by the previous HEAD reflog entry.
Always inspect the commit before resetting or creating a recovery
branch from it.

### `git branch recovery`

```bash
git branch recovery LOST_COMMIT_SHA
```

Creates a new branch referencing the discovered commit without
changing your current checkout. This is a safe initial step for
preserving recovered committed work.

### `git switch -c recovery`

```bash
git switch -c recovery LOST_COMMIT_SHA
```

Creates and checks out a branch at the recovered commit.
You can then inspect, test or transfer its changes into the
appropriate development branch.

### `git show ORIG_HEAD`

```bash
git show ORIG_HEAD
```

Inspects a reference saved before certain history-changing operations.
It can help recover the pre-operation state, but its value may be
replaced by later commands.

### `git fsck`

```bash
git fsck --full
```

Checks the integrity and connectivity of Git objects.
It is useful when investigating missing objects, corrupted repositories
or commits that are no longer referenced by ordinary branches.

### `git fsck --lost-found`

```bash
git fsck --lost-found
```

Searches for dangling objects and writes eligible content into
lost-found locations. This is an advanced recovery option when
normal branch references and reflogs are insufficient.

## Important limitation

Reflog is local and subject to expiration and object cleanup.
It is not a permanent backup system.

Uncommitted changes discarded by destructive operations may never
have been stored as recoverable Git objects.

---

# 17. Stash Management

Stash temporarily stores incomplete modifications so that another
task can be performed without creating an ordinary commit.

## 17.1 Context switching

```mermaid
sequenceDiagram
    participant W as Working Directory
    participant S as Stash
    participant B as Other Branch

    W->>S: git stash push
    W->>B: git switch
    Note over B: Complete another task
    B->>W: Switch back
    S->>W: git stash apply
```

### `git stash`

```bash
git stash
```

Temporarily stores staged and unstaged tracked-file changes.
By default, untracked and ignored files are not included.

### `git stash push -m`

```bash
git stash push -m "Incomplete authentication investigation"
```

Creates a stash with a descriptive message.
Named stashes are easier to identify when maintaining multiple
unfinished tasks.

### `git stash push -u`

```bash
git stash push -u
```

Includes untracked files in addition to tracked modifications.
Use it when newly created source files must be preserved during
a branch switch.

### `git stash push -a`

```bash
git stash push -a
```

Includes tracked, untracked and ignored files.
This can unexpectedly capture large dependency directories,
generated artifacts or local configuration, so use it cautiously.

### `git stash push --keep-index`

```bash
git stash push --keep-index
```

Temporarily stores modifications while keeping already staged
changes available. This is useful when testing whether the staged
portion of a contribution works independently.

### `git stash list`

```bash
git stash list
```

Displays available stash entries with their identifiers and
descriptions. Inspect the list before applying or deleting a
particular stash.

### `git stash show -p`

```bash
git stash show -p "stash@{0}"
```

Displays the patch associated with a stash.
This helps identify the correct saved changes before modifying
the current working directory.

### `git stash apply`

```bash
git stash apply "stash@{0}"
```

Reapplies a selected stash without deleting its stored entry.
This is preferable when you want to preserve the stash until
the restored work has been verified.

### `git stash pop`

```bash
git stash pop
```

Applies the latest stash and removes it if application succeeds.
If conflicts occur, Git normally retains the stash so the
changes are not immediately lost.

### `git stash apply --index`

```bash
git stash apply --index "stash@{0}"
```

Attempts to restore the original staging state alongside working
changes. This is useful when staged and unstaged modifications
represented different tasks.

### `git stash drop`

```bash
git stash drop "stash@{0}"
```

Deletes a specific stash entry.
Confirm that its contents are no longer required because recovery
after deletion is not guaranteed.

### `git stash clear`

```bash
git stash clear
```

Removes all stash entries.
This is destructive and should only be used after verifying that
every stored task has been completed or backed up.

### `git stash branch`

```bash
git stash branch recovered-task "stash@{0}"
```

Creates a branch from the stash's original base and reapplies its
changes. This can reduce conflicts when the current branch has
changed significantly since the stash was created.

---

# 18. Worktree Management

Worktrees allow multiple checkouts to share a repository's underlying
Git object storage.

```mermaid
flowchart TD
    A["Shared Git Object Database"]
    B["Main Working Directory"]
    C["Issue 123 Worktree"]
    D["Baseline Test Worktree"]

    A --> B
    A --> C
    A --> D
```

### `git worktree list`

```bash
git worktree list
```

Displays working directories associated with the repository.
It includes their locations, checked-out commits and branch
information.

### Create a contribution worktree

```bash
git worktree add -b fix/issue-123 ../issue-123 upstream/main
```

Creates a separate working directory and a new branch based on
upstream main. This allows independent development without repeatedly
switching the original checkout.

### Create a detached baseline worktree

```bash
git worktree add --detach ../baseline upstream/main
```

Creates an independent checkout of the upstream baseline without
creating a normal development branch. It is useful for comparing
build and test results against your contribution.

### `git worktree remove`

```bash
git worktree remove ../issue-123
```

Removes an additional working directory when it is no longer needed.
Git normally protects worktrees containing uncommitted or untracked
changes unless removal is forced.

### `git worktree prune`

```bash
git worktree prune
```

Removes stale metadata for worktrees that no longer exist.
It is useful after a worktree directory has been removed outside Git.

### `git worktree lock`

```bash
git worktree lock ../external-worktree
```

Protects a worktree's metadata from automatic pruning.
This is useful when the working directory resides on a removable
drive or temporarily unavailable filesystem.

### `git worktree unlock`

```bash
git worktree unlock ../external-worktree
```

Removes the metadata protection from a previously locked worktree.
Use it when the worktree is permanently available again or ready
for normal removal.

Worktrees share Git objects but do not automatically share every
dependency directory, generated artifact or build output.

---

# 19. Commit History and Inspection

### `git log`

```bash
git log
```

Displays commit history with identifiers, authors, timestamps and
messages. It is the starting point for understanding how a
repository evolved.

### `git log --oneline`

```bash
git log --oneline
```

Displays each commit using a shortened identifier and subject line.
This provides a compact overview of development history.

### Graph-based history

```bash
git log --oneline --graph --all --decorate
```

Displays commit relationships across available branches and tags.
This is especially useful when investigating merges, rebases and
divergent histories.

### Limit the number of commits

```bash
git log -10
```

Displays the latest ten commits reachable from the selected revision.
Use it when investigating recent changes without reading the entire
repository history.

### `git log --author`

```bash
git log --author="Developer Name"
```

Filters commits using author information.
It can help locate changes made by a particular contributor,
although author metadata alone does not prove ownership.

### `git log --since`

```bash
git log --since="2 weeks ago"
```

Restricts history to commits matching the specified date condition.
It is useful when investigating recently introduced behavior.

### `git log --grep`

```bash
git log --grep="authentication"
```

Searches commit messages for matching text.
Use it to locate changes associated with a feature, issue or
technical decision.

### File-specific history

```bash
git log -- path/to/File.java
```

Displays commits that modified the specified path.
This helps narrow investigation to the implementation responsible
for a reported issue.

### `git log --follow`

```bash
git log --follow -- path/to/File.java
```

Attempts to continue a single file's history across detected renames.
It is useful when investigating code that has moved between
directories or modules.

### `git log -p`

```bash
git log -p -- path/to/File.java
```

Displays historical patches associated with the selected file.
This provides context about exactly how an implementation changed
over time.

### `git log --stat`

```bash
git log --stat
```

Displays commit history alongside summaries of affected files.
It helps identify large changes and modules involved in historical
development.

### `git log -S`

```bash
git log -S "validateUser" --all
```

Finds commits where the occurrence count of a particular string
changed. This is useful for locating when a method, configuration
key or error message was introduced or removed.

### `git log -G`

```bash
git log -G "validate.*User" --all
```

Finds commits containing added or removed lines matching a regular
expression. Unlike `-S`, it focuses on matching changed lines rather
than changes in occurrence count.

### Compare branch commit ranges

```bash
git log upstream/main..HEAD
```

Displays commits reachable from HEAD but not from upstream main.
Use it to verify which commits your contribution introduces.

### Inspect missing upstream commits

```bash
git log HEAD..upstream/main
```

Displays commits reachable from upstream main but not from your
current branch. This helps determine which upstream changes have
not yet been integrated.

### Inspect both sides of divergence

```bash
git log --oneline --left-right HEAD...origin/feature
```

Displays commits unique to either side of the comparison.
This is particularly useful when investigating non-fast-forward
push rejection.

### `git show`

```bash
git show COMMIT_SHA
```

Displays a selected commit's metadata and patch.
Use it to understand the complete change associated with a
historical implementation decision.

### Inspect a historical file

```bash
git show COMMIT_SHA:path/to/File.java
```

Displays the file contents recorded at a particular commit.
It does not modify the current working directory.

### `git shortlog`

```bash
git shortlog -sn --all
```

Summarizes commit counts by author across the selected history.
This can help identify historical contributors, but commit counts
are not reliable measures of contribution quality.

### `git rev-list --count`

```bash
git rev-list --count upstream/main..HEAD
```

Counts commits reachable from the current branch but not from
upstream main. It is useful for summarizing contribution history
or validating automated branch checks.

---

# 20. Diff and Comparison

## 20.1 Diff relationships

```mermaid
flowchart LR
    A["HEAD"]
    B["Index"]
    C["Working Directory"]

    A <-->|git diff --staged| B
    B <-->|git diff| C
    A <-->|git diff HEAD| C
```

### `git diff`

```bash
git diff
```

Displays differences between the working directory and staging area.
It shows unstaged tracked-file modifications rather than every
change in the repository.

### `git diff --staged`

```bash
git diff --staged
```

Displays differences between the staging area and HEAD.
Review this before committing to ensure that only intended changes
are included.

### `git diff HEAD`

```bash
git diff HEAD
```

Displays staged and unstaged tracked-file differences relative to
the current commit. It is useful for reviewing the complete local
change set, excluding ordinary untracked files.

### `git diff --stat`

```bash
git diff --stat
```

Summarizes changed files and insertion or deletion counts.
Use it to quickly assess the size and scope of unstaged changes.

### `git diff --name-only`

```bash
git diff --name-only
```

Displays only the paths affected by the selected comparison.
It is useful when identifying modules requiring tests or review.

### `git diff --name-status`

```bash
git diff --name-status
```

Displays affected paths together with their change classifications.
This helps distinguish additions, modifications, deletions and
detected renames.

### Compare branch snapshots

```bash
git diff main feature
```

Compares the committed snapshots at the two branch tips.
It includes differences resulting from changes on either branch.

### Compare a contribution against its base

```bash
git diff upstream/main...HEAD
```

Compares HEAD against the merge base shared with upstream main.
This is generally more useful than a direct tip comparison when
reviewing the changes introduced by a pull request.

### Compare two commits

```bash
git diff OLD_SHA NEW_SHA
```

Displays snapshot differences between two selected commits.
Use it to investigate changes between a working version and
a failing version.

### File-specific diff

```bash
git diff -- path/to/File.java
```

Restricts the unstaged comparison to the selected path.
This is useful when investigating a particular source file within
a large working change set.

### `git diff --word-diff`

```bash
git diff --word-diff
```

Highlights changes at word level instead of relying only on
whole-line comparisons. It is particularly useful for documentation
and small changes within long lines.

### `git diff --check`

```bash
git diff --check
git diff --cached --check
```

Checks the inspected changes for introduced whitespace errors and
conflict markers. Running both forms verifies unstaged and staged
changes separately.

### `git diff --numstat`

```bash
git diff --numstat
```

Displays insertion and deletion counts in a machine-friendly format.
It is useful for scripts that analyze the size of changes.

### `git diff --no-index`

```bash
git diff --no-index old-file.txt new-file.txt
```

Compares filesystem paths even when they are not tracked by Git.
It can be used as a general-purpose comparison tool outside a
repository.

### `git range-diff`

```bash
git range-diff OLD_BASE..OLD_TIP NEW_BASE..NEW_TIP
```

Compares two versions of a commit series and attempts to match
corresponding changes. It is particularly valuable after rebasing
or restructuring a pull request.

## 20.2 Direct vs merge-base comparison

```mermaid
flowchart TD
    A["Common Ancestor"]
    B["Upstream Changes"]
    C["Feature Changes"]

    A --> B
    A --> C

    B -.->|Direct tip comparison| C
    A -.->|Three-dot diff| C
```

---

# 21. Code Search and Blame

### `git grep`

```bash
git grep "registerPatient"
```

Searches tracked repository content for matching text.
It is often faster and more focused than searching an entire
filesystem containing dependencies and generated files.

### `git grep -n`

```bash
git grep -n "registerPatient"
```

Includes line numbers alongside matching text.
This makes it easier to navigate directly to relevant source
locations in an IDE.

### `git grep -i`

```bash
git grep -i "authentication"
```

Performs a case-insensitive search.
Use it when naming conventions vary or the exact capitalization
of a configuration value is unknown.

### Search selected file types

```bash
git grep -n "Controller" -- "*.java"
```

Restricts matching to paths satisfying the supplied pattern.
This is useful in multi-language repositories where unrelated
matches would otherwise increase investigation time.

### Search a historical revision

```bash
git grep -n "methodName" COMMIT_SHA
```

Searches the selected committed snapshot instead of the current
working state. It helps locate historical implementations without
checking out an older revision.

### `git blame`

```bash
git blame src/UserService.java
```

Displays the commit and author associated with each current line.
Use it to investigate the historical context of an implementation,
not to assign personal responsibility for a defect.

### `git blame -L`

```bash
git blame -L 50,100 src/UserService.java
```

Restricts blame analysis to a specified line range.
This is useful when a stack trace or failing test identifies a
small region of a large source file.

### `git blame -w`

```bash
git blame -w src/UserService.java
```

Ignores whitespace differences during attribution.
It can help identify meaningful historical changes hidden by
formatting-only commits.

### `git blame -C`

```bash
git blame -C src/UserService.java
```

Attempts to identify lines copied or moved from other files under
supported detection rules. This is useful when code has been
reorganized between modules.

## 21.1 Historical investigation workflow

```mermaid
flowchart TD
    A["Reported Bug"]
    B["Locate Method with git grep"]
    C["Inspect Relevant Lines"]
    D["Identify Historical Commit with git blame"]
    E["Inspect Commit with git show"]
    F["Read Related File History"]
    G["Understand Original Intent"]
    H["Design Correct Fix"]

    A --> B --> C --> D --> E --> F --> G --> H
```

---

# 22. Regression Debugging with Bisect

Git bisect uses binary-search-style revision selection to identify
the commit that introduced a reproducible regression.

## 22.1 Bisect workflow

```mermaid
flowchart TD
    A["Known Good Commit"]
    B["Known Bad Commit"]
    C["Test Intermediate Commit"]
    D{"Result"}
    E["Narrow Toward Newer Commits"]
    F["Narrow Toward Older Commits"]
    G["Skip Untestable Commit"]
    H["Identify First Bad Commit"]

    A --> C
    B --> C
    C --> D
    D -->|Good| E --> C
    D -->|Bad| F --> C
    D -->|Untestable| G --> C
    C -->|Search complete| H
```

### `git bisect start`

```bash
git bisect start
```

Starts a regression investigation session.
Git requires known working and failing revisions before it can
select useful intermediate commits.

### `git bisect bad`

```bash
git bisect bad HEAD
```

Marks the specified revision as containing the regression.
This should be based on an actual reproducible failure rather
than an assumption.

### `git bisect good`

```bash
git bisect good KNOWN_GOOD_SHA
```

Marks a historical revision as not containing the regression.
Once both boundaries are established, Git selects an intermediate
revision for testing.

### Classify the current revision

```bash
git bisect good
git bisect bad
```

Use one of these commands after testing the currently selected
revision. Git narrows the remaining search space according to
the observed result.

### `git bisect skip`

```bash
git bisect skip
```

Marks the current revision as unsuitable for meaningful testing.
This is useful when unrelated dependency or compilation failures
prevent you from evaluating the target regression.

### `git bisect run`

```bash
git bisect run ./regression-test.sh
```

Automatically runs a test command against selected revisions.
The script should return zero for good, an appropriate nonzero
status for bad, and 125 for revisions that cannot be tested.

### `git bisect log`

```bash
git bisect log
```

Displays the decisions recorded during the bisect session.
This is useful for documenting the investigation or reproducing
its search process.

### `git bisect reset`

```bash
git bisect reset
```

Ends the bisect session and returns to the original checkout
unless another target is specified. It should be executed after
the investigation is complete.

## 22.2 Maven regression example

```bash
git bisect start
git bisect bad HEAD
git bisect good KNOWN_GOOD_SHA

git bisect run mvn -q -Dtest=RegistrationRegressionTest test

git bisect reset
```

This example is suitable only when the selected test exists and
works consistently across the investigated revisions.

A build failure unrelated to the target defect can produce an
incorrect bisect result. For complex projects, use a dedicated
classification script.

---

# 23. Cherry-Pick Operations

Cherry-pick transfers selected commit changes to another branch
without integrating the complete source branch.

```mermaid
gitGraph
    commit id: "Base"
    branch development
    checkout development
    commit id: "Feature"
    commit id: "Critical Fix"
    commit id: "Other Work"
    checkout main
    commit id: "Release"
    cherry-pick id: "Critical Fix"
```

### `git cherry-pick`

```bash
git cherry-pick COMMIT_SHA
```

Applies the changes introduced by the selected commit to the current
branch and normally creates a new commit. The new commit has a
different identity because it belongs to another history context.

### Cherry-pick multiple commits

```bash
git cherry-pick SHA1 SHA2 SHA3
```

Applies selected commits in the supplied order.
Ensure that required dependencies between the commits are preserved
to avoid incomplete functionality.

### Cherry-pick a range

```bash
git cherry-pick START_SHA..END_SHA
```

Applies commits selected by the revision range, excluding the
starting boundary. Inspect the range with `git log` before
executing the operation.

### `git cherry-pick --no-commit`

```bash
git cherry-pick --no-commit COMMIT_SHA
```

Applies the selected changes without immediately creating a commit.
This allows additional editing, testing or combining changes from
multiple commits.

### `git cherry-pick -x`

```bash
git cherry-pick -x COMMIT_SHA
```

Includes a reference to the original commit in the new commit
message when supported by the operation. It is particularly useful
for traceability when backporting fixes between public branches.

### `git cherry-pick --continue`

```bash
git cherry-pick --continue
```

Continues the operation after conflicts have been resolved and
staged. Additional commits in a multi-commit operation may still
require resolution.

### `git cherry-pick --abort`

```bash
git cherry-pick --abort
```

Cancels an unfinished cherry-pick and attempts to restore the
pre-operation state. Use it when the selected commit cannot be
safely transferred.

### `git cherry-pick --skip`

```bash
git cherry-pick --skip
```

Skips the commit currently being processed in a cherry-pick sequence.
Use it only after confirming that its changes are redundant or
unnecessary.

---

# 24. Tags and Releases

Tags identify particular commits, commonly for versioned releases.

```mermaid
gitGraph
    commit id: "Initial"
    commit id: "Stable Release" tag: "v1.0.0"
    commit id: "Enhancement"
    commit id: "Minor Release" tag: "v1.1.0"
    commit id: "Breaking Changes"
    commit id: "Major Release" tag: "v2.0.0"
```

### `git tag`

```bash
git tag
```

Lists locally available tags.
Use it to discover release identifiers and historical version
references.

### `git tag -l`

```bash
git tag -l "v1.*"
```

Lists tags matching a supplied pattern.
This is useful when investigating releases within a particular
major version.

### Create a lightweight tag

```bash
git tag v1.0.0
```

Creates a direct tag reference to the current commit.
Lightweight tags do not contain the separate metadata associated
with annotated tag objects.

### Create an annotated tag

```bash
git tag -a v1.0.0 -m "Stable release"
```

Creates a tag object containing metadata and a message.
Annotated tags are generally more appropriate for formal releases.

### Tag a historical commit

```bash
git tag -a v1.0.0 COMMIT_SHA -m "Release"
```

Creates an annotated tag referencing a selected historical commit.
This is useful when identifying an earlier stable snapshot.

### `git show tag`

```bash
git show v1.0.0
```

Displays the selected tag and its referenced commit information.
Annotated tags also expose their stored metadata and message.

### Push a tag

```bash
git push origin v1.0.0
```

Publishes the selected local tag to the remote repository.
Ordinary branch pushes do not necessarily publish all local tags.

### `git push --tags`

```bash
git push origin --tags
```

Publishes local tag references to the remote.
Review the available tags first to avoid publishing temporary
or unintended release identifiers.

### `git tag -d`

```bash
git tag -d v1.0.0
```

Deletes a local tag reference.
It does not remove the corresponding remote tag or the underlying
commit.

### Delete a remote tag

```bash
git push origin --delete refs/tags/v1.0.0
```

Requests deletion of the specified remote tag.
Published release tags should not normally be removed or rewritten
without coordination.

### `git describe`

```bash
git describe --tags --always
```

Generates a readable identifier based on reachable tags and commit
history. Build systems often use this to derive development version
information.

---

# 25. Patch Management

Patches represent changes that can be inspected, transferred and
applied independently of ordinary branch synchronization.

```mermaid
flowchart LR
    A["Local Changes"]
    B["Patch File"]
    C["Compatibility Check"]
    D["Target Working Directory"]

    A -->|git diff| B
    B -->|git apply --check| C
    C -->|git apply| D
```

### Export unstaged changes

```bash
git diff > changes.patch
```

Writes the unstaged tracked-file diff into a patch file.
This is useful for transferring changes without creating a commit,
but it does not include staged changes or ordinary untracked files.

### Export all tracked local changes

```bash
git diff HEAD > changes.patch
```

Exports staged and unstaged tracked-file differences relative to HEAD.
New untracked files must be handled separately or added to the index
before generating the appropriate patch.

### `git apply --check`

```bash
git apply --check changes.patch
```

Checks whether a patch can be applied to the current working state
without modifying files. Use it before applying changes obtained
from another development environment.

### `git apply`

```bash
git apply changes.patch
```

Applies the patch to the working directory without creating an
ordinary commit. Review the resulting diff and execute tests before
recording the changes.

### `git apply --reverse`

```bash
git apply --reverse changes.patch
```

Attempts to reverse changes represented by a patch.
The operation requires a compatible working state and can fail
if subsequent edits overlap with the patch.

### `git format-patch`

```bash
git format-patch -1 HEAD
```

Exports the selected commit as an email-compatible patch containing
commit metadata. It is useful in projects that accept contributions
through mailing lists or patch-based workflows.

### `git am`

```bash
git am 0001-example.patch
```

Applies a formatted commit patch while preserving relevant author
and message information. Unlike ordinary `git apply`, it normally
creates a commit.

### `git am --continue`

```bash
git am --continue
```

Continues a patch application after resolving and staging conflicts.
Use it when the patch is still appropriate but requires adaptation
to the target branch.

### `git am --abort`

```bash
git am --abort
```

Cancels the unfinished patch application session.
This restores the pre-operation branch state when the patch
cannot be integrated safely.

---

# 26. Large Repository Management

Large repositories may consume storage through Git history, working
files, dependency caches, build outputs and external assets.

## 26.1 Storage architecture

```mermaid
flowchart TD
    A["Development Storage"]
    B["Git Object Database"]
    C["Working Directory"]
    D["Dependency Caches"]
    E["Build Artifacts"]
    F["Docker Images and Volumes"]
    G["Datasets and Model Weights"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
```

Git optimization primarily addresses repository objects and checked-out
files. It does not automatically reduce Maven, npm, Python or Docker
storage.

## 26.2 Clone strategy comparison

```mermaid
flowchart TD
    A["Repository Too Large"]
    B{"Main Storage Problem?"}
    C["Commit History"]
    D["Working Files"]
    E["Dependencies and Build Outputs"]
    F["Shallow Clone"]
    G["Partial Clone + Sparse Checkout"]
    H["Cloud Environment or External Storage"]

    A --> B
    B --> C --> F
    B --> D --> G
    B --> E --> H
```

### Shallow clone

```bash
git clone --depth 1 REPOSITORY_URL
```

Downloads limited commit history and the selected working snapshot.
This reduces initial repository storage but may restrict historical
debugging and merge-base calculations.

### `git fetch --deepen`

```bash
git fetch --deepen=50
```

Extends the available shallow history by additional commits.
Use it when you need more historical context without immediately
downloading complete history.

### `git fetch --unshallow`

```bash
git fetch --unshallow
```

Converts a shallow repository into a complete-history repository
when the remote can provide that history. This restores historical
operations but can significantly increase storage usage.

### Partial clone with sparse checkout

```bash
git clone --filter=blob:none --sparse REPOSITORY_URL
```

Defers downloading file-content objects and initially restricts the
working directory. This is useful for large modular repositories
when your contribution concerns only a small portion of the project.

### `git sparse-checkout set`

```bash
git sparse-checkout set backend docs
```

Configures selected directories to be populated in the working tree.
In cone mode, required ancestor-level files may also be included.

### `git sparse-checkout add`

```bash
git sparse-checkout add frontend
```

Expands the current sparse checkout to include another directory.
Additional objects may be downloaded when previously unavailable
files become necessary.

### `git sparse-checkout list`

```bash
git sparse-checkout list
```

Displays the configured sparse checkout selections.
Use it when investigating apparently missing source directories
or incomplete build inputs.

### `git sparse-checkout disable`

```bash
git sparse-checkout disable
```

Restores a normal full working-directory checkout.
In a partial clone, this may trigger substantial additional
downloads and storage consumption.

### `git count-objects -vH`

```bash
git count-objects -vH
```

Displays Git object storage statistics in human-readable units.
It helps determine whether the `.git` object database is a
significant contributor to disk usage.

### `git gc`

```bash
git gc
```

Performs repository housekeeping and object optimization.
It may consolidate objects and remove eligible unreachable content,
but it does not clean external dependencies or application caches.

### `git maintenance run`

```bash
git maintenance run
```

Executes configured Git maintenance tasks.
This can improve repository performance and storage organization,
especially in long-lived repositories.

## 26.3 Sparse checkout model

```mermaid
flowchart TD
    A["Complete Repository Tree"]
    B["Backend"]
    C["Frontend"]
    D["Documentation"]
    E["Large Assets"]
    F["Local Sparse Working Tree"]

    A --> B
    A --> C
    A --> D
    A --> E
    B --> F
    D --> F
    C -.->|Not selected| F
    E -.->|Not selected| F
```

Sparse checkout is not guaranteed to support independent builds.
A selected module may still depend on files from other directories.

---

# 27. Submodules

Submodules allow a repository to reference another Git repository
at a specific commit.

```mermaid
flowchart TD
    A["Parent Repository"]
    B["Application Source"]
    C["Submodule Reference"]
    D["External Repository"]
    E["Pinned Commit"]

    A --> B
    A --> C
    C --> D
    D --> E
```

### `git submodule status`

```bash
git submodule status
```

Displays registered submodules and their checked-out commit states.
It helps identify missing, uninitialized or mismatched submodule
dependencies.

### `git submodule init`

```bash
git submodule init
```

Initializes local configuration for registered submodules.
It does not by itself download and check out every required
submodule repository.

### `git submodule update --init --recursive`

```bash
git submodule update --init --recursive
```

Initializes and checks out submodules at the revisions expected
by the parent repository, including nested submodules.
This is a common setup step when building projects with external
source dependencies.

### `git submodule sync --recursive`

```bash
git submodule sync --recursive
```

Synchronizes local submodule URL configuration with `.gitmodules`.
Use it when upstream has changed a submodule repository location.

### `git submodule update --remote`

```bash
git submodule update --remote
```

Updates submodules toward their configured remote branch states.
This may introduce newer dependency revisions rather than restoring
the versions recorded by the parent repository.

### `git submodule foreach`

```bash
git submodule foreach 'git status --short'
```

Executes a command inside initialized submodules.
It is useful when checking whether nested repositories contain
uncommitted modifications.

### `git diff --submodule`

```bash
git diff --submodule
```

Displays differences involving submodule commit references.
Use it to inspect whether your contribution unintentionally changes
an external repository revision.

---

# 28. Git Large File Storage

Git LFS manages large binary assets separately from ordinary Git
file-content storage.

```mermaid
flowchart LR
    A["Git Repository"]
    B["Small LFS Pointer"]
    C["LFS Object Storage"]
    D["Actual Large File"]
    E["Working Directory"]

    A --> B
    B -.-> C
    C --> D
    D --> E
```

### `git lfs install`

```bash
git lfs install
```

Configures Git LFS integration for the local environment.
Git LFS must be installed before this command can configure its
filters and hooks.

### `git lfs ls-files`

```bash
git lfs ls-files
```

Lists files managed through Git LFS.
This helps identify assets that may require separate downloads.

### `git lfs pull`

```bash
git lfs pull
```

Downloads LFS objects required by the current checkout and updates
the corresponding working files. Use it when assets appear as
pointer text instead of their actual contents.

### `git lfs fetch`

```bash
git lfs fetch
```

Downloads selected LFS objects into local storage without necessarily
updating the working directory. It is useful when preparing objects
for subsequent checkout.

### `git lfs checkout`

```bash
git lfs checkout
```

Replaces eligible LFS pointer files with actual contents already
available in local LFS storage. It does not necessarily download
missing objects.

### `git lfs status`

```bash
git lfs status
```

Displays the state of LFS-managed files and relevant changes.
Use it before committing large assets to ensure they are handled
through the intended storage mechanism.

### `git lfs track`

```bash
git lfs track "*.bin"
```

Configures matching file patterns for LFS management through
`.gitattributes`. Existing historical files are not automatically
converted simply by adding a tracking rule.

### `git lfs prune`

```bash
git lfs prune
```

Removes eligible older LFS objects from local storage according
to retention rules. Review project requirements before pruning
objects needed for offline development.

---

# 29. Ignore Rules and Repository Cleanup

## 29.1 Ignore configuration

```mermaid
flowchart TD
    A["Untracked File"]
    B["Project .gitignore"]
    C["Repository .git/info/exclude"]
    D["Global Ignore Configuration"]
    E{"Matching Ignore Rules?"}
    F["Ignored File"]
    G["Visible Untracked File"]

    A --> B --> C --> D --> E
    E -->|Yes| F
    E -->|No| G
```

### `git check-ignore -v`

```bash
git check-ignore -v .env
```

Identifies the ignore rule responsible for excluding a selected path.
It displays the rule source and pattern, helping diagnose unexpected
ignore behavior.

### `git add -f`

```bash
git add -f required-generated-file.txt
```

Forces an ignored file into the staging area.
Use this only when the project intentionally requires that file
to be tracked.

### `git rm`

```bash
git rm obsolete-file.java
```

Removes a tracked file from the working directory and stages its
deletion. The deletion becomes part of repository history after
a commit is created.

### `git rm --cached`

```bash
git rm --cached .env
```

Removes the file from the index while preserving its local
working-directory copy. This is useful when a file should remain
local but should no longer be tracked.

It does not remove the file from historical commits.

### `git rm -r --cached`

```bash
git rm -r --cached generated-directory/
```

Recursively removes selected paths from tracking while preserving
their local files. Add appropriate ignore rules when those files
should remain untracked in future development.

### `git mv`

```bash
git mv old-name.java new-name.java
```

Renames or moves a tracked file and updates the index accordingly.
Git ultimately detects renames from snapshot differences rather
than storing a permanent rename relationship.

### `git clean -n`

```bash
git clean -n
```

Previews untracked files that would be removed by a corresponding
clean operation. Always use a preview before deleting files
through Git.

### `git clean -nd`

```bash
git clean -nd
```

Previews removal of untracked files and directories.
Ignored files remain excluded unless additional options are supplied.

### `git clean -fd`

```bash
git clean -fd
```

Deletes ordinary untracked files and directories.
It can permanently remove newly created source files that have
not been staged or otherwise backed up.

### `git clean -ndX`

```bash
git clean -ndX
```

Previews removal of ignored files and directories only.
This is useful when investigating generated artifacts and
dependency directories.

### `git clean -fdX`

```bash
git clean -fdX
```

Deletes ignored files and directories.
It can remove local environment files, dependencies and build
outputs, so inspect the preview and preserve required configuration.

### `git clean -fdx`

```bash
git clean -fdx
```

Deletes both ignored and ordinary untracked files and directories.
This is highly destructive and should generally be restricted
to disposable development environments.

### `git clean -i`

```bash
git clean -i
```

Provides an interactive interface for selecting untracked files
to remove. It offers more control than unconditional cleanup.

## 29.2 Safe cleanup decision

```mermaid
flowchart TD
    A["Need More Disk Space"]
    B["Identify Large Directories"]
    C{"Generated by Build Tool?"}
    D["Use Build Tool Cleanup"]
    E["Preview git clean"]
    F{"Required Local Files Included?"}
    G["Preserve or Exclude Files"]
    H["Perform Selective Cleanup"]

    A --> B --> C
    C -->|Yes| D
    C -->|No| E --> F
    F -->|Yes| G --> E
    F -->|No| H
```

## 29.3 Typical ignore file

```gitignore
# Java
target/
build/
.gradle/

# JavaScript
node_modules/
dist/

# Python
.venv/
__pycache__/
.pytest_cache/

# Local configuration
.env
.env.local

# IDE files
.idea/
```

These are illustrative rules. Do not replace an existing project's
ignore configuration without understanding which generated or IDE
files the maintainers intentionally track.

---

# 30. Git Internals and Advanced Operations

## 30.1 Git object architecture

```mermaid
flowchart TD
    A["Branch Reference"]
    B["Commit Object"]
    C["Parent Commit"]
    D["Tree Object"]
    E["Blob: Source File"]
    F["Blob: Configuration File"]
    G["Nested Tree"]
    H["Blob: Test File"]

    A --> B
    B --> C
    B --> D
    D --> E
    D --> F
    D --> G
    G --> H
```

### Blob

Stores file contents without inherently storing the filename.
Identical content can reference the same Git object.

### Tree

Represents directory entries, including filenames, modes and object
references.

### Commit

References a tree, parent commits and metadata describing the
recorded snapshot.

### Tag object

An annotated tag object stores metadata and a reference to another
Git object.

### `git rev-parse HEAD`

```bash
git rev-parse HEAD
```

Displays the full object identifier associated with HEAD.
Use it when recording the exact source revision used for a
build, deployment or test result.

### `git cat-file -t`

```bash
git cat-file -t OBJECT_SHA
```

Displays the type of a Git object.
It is useful when investigating low-level repository structure.

### `git cat-file -p`

```bash
git cat-file -p OBJECT_SHA
```

Displays a readable representation of a Git object.
This allows inspection of commit metadata, trees and stored file
contents directly from the object database.

### `git cat-file -s`

```bash
git cat-file -s OBJECT_SHA
```

Displays the object's uncompressed size in bytes.
This can help investigate unexpectedly large stored objects.

### `git hash-object`

```bash
git hash-object example.txt
```

Calculates the Git object identifier corresponding to a file's
contents. Without an object-writing option, it does not normally
store that object in the repository.

### `git show-ref`

```bash
git show-ref
```

Lists available references and their associated object identifiers.
It is useful when investigating branches, tags and ambiguous
reference names.

### `git symbolic-ref`

```bash
git symbolic-ref --short HEAD
```

Displays the branch name referenced by HEAD when HEAD is symbolic.
The command fails in detached HEAD state because HEAD then points
directly to a commit.

### `git rev-list`

```bash
git rev-list HEAD
```

Lists commit identifiers reachable from the specified revision.
It is commonly used in automation and repository-analysis scripts.

### `git archive`

```bash
git archive --format=zip --output=source.zip HEAD
```

Exports files from a committed tree without including ordinary
Git history. This is useful for distributing a source snapshot,
although submodule contents and external assets may need separate
handling.

### `git bundle create`

```bash
git bundle create repository.bundle --all
```

Creates a portable bundle containing selected references and their
required Git objects. It is useful for offline repository transfer
or backing up committed history.

A bundle does not automatically preserve uncommitted files,
external dependencies or all repository configuration.

### `git bundle verify`

```bash
git bundle verify repository.bundle
```

Checks whether a bundle is valid and whether its prerequisites
are available in the current repository. Use it before importing
or relying on a transferred bundle.

### `git notes add`

```bash
git notes add -m "Verified against integration environment" COMMIT_SHA
```

Attaches additional information to a commit without modifying the
commit object itself. Notes use separate references and require
appropriate synchronization when shared.

### `git notes show`

```bash
git notes show COMMIT_SHA
```

Displays notes associated with the selected object.
This can be useful for storing supplementary review or build
information without rewriting commit history.

### `git check-attr`

```bash
git check-attr -a -- script.sh
```

Displays applicable Git attributes for a selected path.
It helps investigate line-ending normalization, diff behavior
and other file-specific processing rules.

### `git update-index --chmod`

```bash
git update-index --chmod=+x script.sh
```

Updates the executable bit recorded in the index.
This is useful when preparing shell scripts on Windows for
execution in Linux-based CI environments.

### `git add --renormalize`

```bash
git add --renormalize .
```

Reapplies configured clean filters and normalization rules to
tracked files. It is useful after an intentional `.gitattributes`
change but may produce a large staged diff.

## 30.2 Git hooks

Git hooks are scripts invoked at particular stages of Git operations.

```mermaid
flowchart LR
    A["git commit"]
    B["pre-commit"]
    C["prepare-commit-msg"]
    D["commit-msg"]
    E["Commit Created"]
    F["post-commit"]

    A --> B --> C --> D --> E --> F
```

Common hooks:

| Hook | Purpose |
|---|---|
| pre-commit | Validate staged changes |
| commit-msg | Validate commit message |
| pre-push | Run checks before publication |
| post-checkout | Perform actions after checkout |
| post-merge | Perform actions after merge |
| pre-rebase | Validate rebase conditions |

### `git config core.hooksPath`

```bash
git config core.hooksPath .githooks
```

Configures an alternative directory containing Git hooks.
Only enable repository-provided hooks after reviewing their
contents and installation instructions.

### `git commit --no-verify`

```bash
git commit --no-verify -m "message"
```

Bypasses certain local commit hooks.
This does not bypass server-side rules or CI checks and should
not be used to conceal unresolved quality or security failures.

---

# 31. Authentication and Security

## 31.1 Authentication model

```mermaid
flowchart TD
    A["Git Client"]
    B{"Connection Method"}
    C["HTTPS"]
    D["SSH"]
    E["Credential Manager or Token"]
    F["SSH Key Authentication"]
    G["GitHub Permission Validation"]
    H["Repository Operation"]

    A --> B
    B --> C --> E --> G
    B --> D --> F --> G
    G --> H
```

### Generate an SSH key

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Creates an SSH key pair for supported authentication workflows.
Protect the private key and upload only the public key to GitHub.

### Test GitHub SSH authentication

```bash
ssh -T git@github.com
```

Tests whether GitHub recognizes the SSH identity presented by
your environment. Successful authentication does not automatically
grant access to every repository.

### Switch a remote to SSH

```bash
git remote set-url origin git@github.com:OWNER/REPOSITORY.git
```

Changes the remote to use SSH authentication.
This is useful when SSH keys are already configured and HTTPS
credential handling is unnecessary.

### Inspect credential helper configuration

```bash
git config --show-origin --get-all credential.helper
```

Displays configured credential helpers and their configuration
sources. It helps diagnose repeated authentication prompts or
unexpected credential behavior.

### Verify a commit signature

```bash
git verify-commit COMMIT_SHA
```

Checks the cryptographic signature associated with a signed commit
using the configured verification mechanism. A valid signature
does not independently prove that the code is safe or correct.

### Verify an annotated tag signature

```bash
git verify-tag TAG_NAME
```

Checks the signature associated with a signed tag object.
This is useful when validating the authenticity of a release
reference.

## 31.2 Accidental credential exposure

```mermaid
flowchart TD
    A["Credential Found in Commit"]
    B["Immediately Revoke or Rotate"]
    C{"Already Published?"}
    D["Correct Local Files"]
    E["Amend or Rewrite Local History"]
    F["Notify Maintainers or Security Team"]
    G["Coordinate History Cleanup"]
    H["Verify Exposure Is Contained"]

    A --> B --> C
    C -->|No| D --> E --> H
    C -->|Yes| F --> G --> H
```

Removing a secret from the latest snapshot does not remove it from
historical commits, forks, caches or previously downloaded copies.

For published credentials, coordinate with maintainers and follow
the hosting platform's sensitive-data removal guidance.

Never attempt to solve credential exposure solely through `.gitignore`.

---

# 32. GitHub CLI

GitHub CLI is a separate command-line application for interacting with
GitHub repositories, issues, pull requests and Actions.

Its commands generally require network access and authentication.

### `gh --version`

```bash
gh --version
```

Displays the installed GitHub CLI version.
Check it when documented flags or commands are unavailable.

### `gh auth login`

```bash
gh auth login
```

Starts GitHub CLI's supported authentication workflow.
Choose the appropriate account and authentication method for your
development environment.

### `gh auth status`

```bash
gh auth status
```

Displays the current authentication state and available account
information. Use it when repository or API operations fail
because of missing authentication.

### `gh auth setup-git`

```bash
gh auth setup-git
```

Configures Git to use GitHub CLI as a credential helper for
supported hosts. This can simplify HTTPS authentication for
ordinary Git commands.

### `gh auth switch`

```bash
gh auth switch
```

Switches between authenticated GitHub accounts when multiple
accounts are configured. Verify the active account before performing
operations against organizational repositories.

### `gh repo view`

```bash
gh repo view OWNER/REPOSITORY
```

Displays repository information such as its description and
available metadata. It is useful when exploring a project
without opening a browser.

### `gh repo view --web`

```bash
gh repo view --web
```

Opens the repository in the configured web browser.
Use it when graphical issue navigation or repository settings
are more convenient than terminal operations.

### `gh repo clone`

```bash
gh repo clone OWNER/REPOSITORY
```

Clones a GitHub repository using GitHub CLI's repository resolution
and configured authentication. The resulting checkout is an ordinary
Git repository.

### `gh repo fork`

```bash
gh repo fork OWNER/REPOSITORY --clone
```

Creates a fork and clones it locally.
Inspect the configured remotes afterward to ensure origin and
upstream correspond to the intended repositories.

### `gh repo sync`

```bash
gh repo sync YOUR_USERNAME/REPOSITORY
```

Synchronizes a repository branch with its upstream source when
permissions and branch state allow it. It can fail when the fork
contains conflicting or divergent changes.

### `gh repo list`

```bash
gh repo list OWNER --limit 50
```

Lists repositories belonging to the selected account or organization.
This is useful when exploring projects within a large open-source
organization.

### `gh repo create`

```bash
gh repo create
```

Starts an interactive repository creation workflow.
It can create a new GitHub repository and optionally associate
it with a local project.

### `gh api`

```bash
gh api repos/OWNER/REPOSITORY
```

Makes an authenticated request to a GitHub API endpoint.
It is useful for retrieving repository metadata not exposed by
higher-level CLI commands.

API operations may be subject to authentication scopes, repository
permissions and rate limits.

---

# 33. GitHub Issues

Issues are used to track defects, features, maintenance work and
technical discussions.

## 33.1 Issue lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Triaged
    Triaged --> Assigned
    Assigned --> InProgress
    InProgress --> PullRequest
    PullRequest --> Review
    Review --> InProgress: Changes requested
    Review --> Resolved: Accepted
    Resolved --> Closed
    Closed --> Open: Reopened
```

### `gh issue list`

```bash
gh issue list --repo OWNER/REPOSITORY
```

Lists open issues in the selected repository.
Use it to identify potential contribution opportunities.

### Filter beginner-friendly issues

```bash
gh issue list --label "good first issue"
```

Restricts the issue list to the specified label.
Label definitions vary between organizations, so read the actual
issue requirements before assuming its difficulty.

### Search unassigned issues

```bash
gh issue list --search "no:assignee"
```

Finds issues without a recorded assignee.
An unassigned issue may still have someone working on it, so
inspect comments and linked pull requests.

### `gh issue view`

```bash
gh issue view 123
```

Displays the selected issue's description and available metadata.
Read its expected behavior, reproduction steps and acceptance
criteria before implementing a solution.

### View issue comments

```bash
gh issue view 123 --comments
```

Includes the discussion associated with the issue.
This is essential for understanding maintainer decisions and
whether another contributor has already started work.

### `gh issue view --web`

```bash
gh issue view 123 --web
```

Opens the selected issue in a browser.
This is useful when reviewing screenshots, linked discussions
or complex issue formatting.

### `gh issue comment`

```bash
gh issue comment 123 --body "I would like to investigate this issue."
```

Posts a comment to the selected issue.
Use meaningful communication rather than repeatedly asking for
assignments without demonstrating investigation.

### `gh issue create`

```bash
gh issue create
```

Starts an interactive issue creation workflow.
A useful bug report should include expected behavior, actual
behavior, reproduction steps and environment details.

### `gh issue edit --add-assignee`

```bash
gh issue edit 123 --add-assignee @me
```

Requests assignment of the issue to the authenticated account.
The operation requires appropriate permissions and must comply
with the project's assignment policy.

## 33.2 Issue selection decision

```mermaid
flowchart TD
    A["Potential Issue"]
    B{"Relevant to Your Skills?"}
    C{"Already Assigned or Active?"}
    D{"Requirements Understandable?"}
    E{"Can Reproduce or Verify?"}
    F["Discuss Approach if Required"]
    G["Begin Implementation"]
    H["Select Another Issue or Ask for Clarification"]

    A --> B
    B -->|Yes| C
    B -->|No| H
    C -->|No| D
    C -->|Yes| H
    D -->|Yes| E
    D -->|No| H
    E -->|Yes| F --> G
    E -->|No| H
```

---

# 34. Pull Requests and Code Reviews

A pull request proposes changes for integration into another branch
or repository.

## 34.1 Pull request lifecycle

```mermaid
sequenceDiagram
    participant C as Contributor
    participant F as Fork
    participant U as Upstream
    participant CI as CI Pipeline
    participant M as Maintainer

    C->>F: Push contribution branch
    C->>U: Open pull request
    U->>CI: Execute required checks
    CI-->>U: Report results
    M->>U: Review changes
    alt Changes requested
        M-->>C: Review feedback
        C->>F: Push corrections
        F->>U: Update existing PR
    else Approved and checks pass
        M->>U: Merge contribution
    end
```

### `gh pr list`

```bash
gh pr list --repo OWNER/REPOSITORY
```

Lists open pull requests in the selected repository.
Use it to identify active contributions and avoid duplicating
existing work.

### `gh pr status`

```bash
gh pr status
```

Displays pull requests associated with your current account and
development context. It is useful for tracking review and
integration status.

### `gh pr create`

```bash
gh pr create
```

Starts an interactive pull request creation workflow.
Verify the base repository, target branch and contribution branch
before submitting.

### Create a cross-fork pull request

```bash
gh pr create \
  --repo OWNER/REPOSITORY \
  --base main \
  --head YOUR_USERNAME:fix/issue-123
```

Creates a pull request from your fork's contribution branch into
the specified upstream branch. This is the typical workflow for
external open-source contributors.

### `gh pr create --draft`

```bash
gh pr create --draft
```

Creates a draft pull request indicating that the contribution is
not ready for final review. Use draft PRs when the project
permits early implementation discussion.

### `gh pr view`

```bash
gh pr view 123
```

Displays the pull request's metadata, status and available review
information. It helps verify whether your contribution is open,
closed or merged.

### `gh pr view --comments`

```bash
gh pr view 123 --comments
```

Displays discussion associated with the pull request.
Review inline code comments separately when necessary, because
not every review detail appears in the same CLI output.

### `gh pr diff`

```bash
gh pr diff 123
```

Displays the changes included in the pull request.
Use it to verify that unrelated files or unexpected changes
have not entered the contribution.

### `gh pr checkout`

```bash
gh pr checkout 123
```

Checks out a pull request locally for investigation or testing.
Inspect the code before executing unfamiliar build scripts,
especially when reviewing contributions from external sources.

### `gh pr checks`

```bash
gh pr checks 123
```

Displays the status checks associated with the pull request.
It helps identify failed builds, tests and required verification
jobs.

### `gh pr checks --watch`

```bash
gh pr checks 123 --watch
```

Monitors the pull request's checks until they complete or the
watch operation ends. It is useful after pushing review
corrections.

### `gh pr ready`

```bash
gh pr ready 123
```

Marks a draft pull request as ready for review.
Use it only after the implementation and relevant verification
are sufficiently complete.

### `gh pr review`

```bash
gh pr review 123 --comment --body "Reviewed the validation behavior."
```

Submits a review comment to the pull request.
Approval and change-request operations are also available,
subject to GitHub's review rules and repository permissions.

### `gh pr close`

```bash
gh pr close 123
```

Closes a pull request without merging it when permissions allow.
This is useful when a contribution is obsolete, duplicated or
requires a fundamentally different approach.

### `gh pr merge`

```bash
gh pr merge 123 --squash
```

Requests a squash merge of the selected pull request.
The operation depends on repository permissions, configured
merge methods and required status checks.

External contributors normally do not have permission to merge
their own pull requests into upstream.

## 34.2 Pull request template

```text
## Summary

Describe the problem and intended behavior.

## Related Issue

Fixes #123

## Root Cause

Explain why the original behavior occurred.

## Implementation

Describe the important changes and design decisions.

## Testing

List the tests actually executed and their results.

## Compatibility

Mention relevant migration, API or behavior considerations.

## Screenshots

Include visual evidence when applicable.
```

## 34.3 Merge strategy comparison

```mermaid
flowchart TD
    A["Approved Pull Request"]
    B["Merge Commit"]
    C["Squash Merge"]
    D["Rebase Merge"]

    A --> B
    A --> C
    A --> D

    B --> E["Original commits plus merge commit"]
    C --> F["One combined commit"]
    D --> G["Recreated commits on target branch"]
```

---

# 35. GitHub Actions and CI/CD

GitHub Actions executes configured automation workflows in response
to repository events.

## 35.1 Typical CI pipeline

```mermaid
flowchart LR
    A["Push or Pull Request"]
    B["Checkout"]
    C["Install Dependencies"]
    D["Lint"]
    E["Build"]
    F["Unit Tests"]
    G["Integration Tests"]
    H["Publish Results"]

    A --> B --> C --> D --> E --> F --> G --> H
```

### `gh workflow list`

```bash
gh workflow list
```

Lists configured GitHub Actions workflows.
Use it to discover the automation responsible for builds,
tests, deployment or maintenance.

### `gh workflow view`

```bash
gh workflow view CI
```

Displays information about a selected workflow.
Inspect its configuration when investigating differences between
local and automated verification.

### `gh run list`

```bash
gh run list
```

Lists recent workflow executions and their statuses.
It is useful for identifying the run associated with your latest
commit or pull request.

### Filter runs by branch

```bash
gh run list --branch fix/issue-123
```

Restricts workflow execution results to the selected branch.
This reduces unrelated output when investigating a specific
contribution.

### `gh run view`

```bash
gh run view RUN_ID
```

Displays workflow execution details and job statuses.
Use it to identify which stage of the pipeline failed.

### `gh run view --log`

```bash
gh run view RUN_ID --log
```

Displays available logs for the workflow execution.
This is useful when investigating setup, compilation and
runtime behavior.

### `gh run view --log-failed`

```bash
gh run view RUN_ID --log-failed
```

Displays logs associated with failed workflow steps.
Start with the first meaningful error rather than assuming
the final failure summary identifies the root cause.

### `gh run watch`

```bash
gh run watch RUN_ID
```

Monitors the selected workflow execution.
Use it when waiting for a newly triggered verification run.

### `gh run rerun --failed`

```bash
gh run rerun RUN_ID --failed
```

Requests another execution of failed jobs when permissions allow.
Rerunning is useful for investigating suspected infrastructure
or flaky-test failures, but it does not fix deterministic defects.

### `gh run download`

```bash
gh run download RUN_ID
```

Downloads available artifacts generated by a workflow.
These may include test reports, coverage reports, compiled outputs
or diagnostic logs.

### `gh workflow run`

```bash
gh workflow run CI
```

Triggers a workflow configured to support manual dispatch.
The operation requires appropriate repository permissions and
workflow configuration.

### `gh run cancel`

```bash
gh run cancel RUN_ID
```

Requests cancellation of a running workflow.
Use it when a run is obsolete or consuming resources unnecessarily,
provided you have permission.

## 35.2 CI failure classification

```mermaid
flowchart TD
    A["CI Failure"]
    B{"Failure Stage"}
    C["Environment Setup"]
    D["Dependency Installation"]
    E["Compilation"]
    F["Tests"]
    G["Quality Checks"]
    H["Deployment"]

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
    B --> H

    C --> I["Check tool versions and runner"]
    D --> J["Check manifests and lockfiles"]
    E --> K["Inspect compiler errors and source diff"]
    F --> L["Reproduce failing test"]
    G --> M["Run lint or static analysis"]
    H --> N["Inspect configuration and permissions"]
```

---

# 36. Build and Testing Troubleshooting

Git is not a compiler, package manager or database migration tool.

Its role in troubleshooting is to help reproduce source states,
compare changes, isolate regressions and recover known-good versions.

## 36.1 General diagnostic workflow

```mermaid
flowchart TD
    A["Build or Test Failure"]
    B["Record Exact Error"]
    C["Inspect Branch and Commit"]
    D["Inspect Local Changes"]
    E["Verify Dependencies and Environment"]
    F["Test Clean Upstream Baseline"]
    G{"Baseline Passes?"}
    H["Investigate Contribution Changes"]
    I["Investigate Environment or Upstream Defect"]
    J["Implement Verified Correction"]
    K["Run Regression and Broader Tests"]

    A --> B --> C --> D --> E --> F --> G
    G -->|Yes| H --> J
    G -->|No| I --> J
    J --> K
```

## Issue 1: Repository fails to build immediately after cloning

### Possible causes

- Unsupported Java, Python or Node.js version.
- Missing submodules.
- Missing Git LFS assets.
- Incorrect dependency installation.
- Missing environment configuration.
- Unavailable external services.
- Existing upstream build failure.

### Git investigation

```bash
git status -sb
git rev-parse HEAD
git submodule status
git lfs ls-files
git ls-files
```

These commands establish the exact source revision and identify
whether required repository content is present.

### Potential corrective operations

```bash
git submodule update --init --recursive
git lfs pull
```

Execute these only when the repository actually uses submodules
or Git LFS.

### Build-tool verification

```bash
java -version
mvn -version
node --version
npm --version
python --version
docker --version
```

Use the versions required by the project rather than automatically
installing the latest versions.

---

## Issue 2: Upstream builds successfully but your branch fails

### Investigation

```bash
git fetch upstream
git status -sb
git diff HEAD
git diff upstream/main...HEAD
git log upstream/main..HEAD
```

These commands isolate local modifications and commits introduced
by your contribution.

### Establish a separate baseline

```bash
git worktree add --detach ../baseline upstream/main
```

Build the baseline and contribution using equivalent dependency
versions, configuration and external services.

```mermaid
flowchart TD
    A["Same Development Environment"]
    B["Clean Upstream Worktree"]
    C["Contribution Worktree"]
    D["Build Result A"]
    E["Build Result B"]
    F["Compare Results"]

    A --> B --> D
    A --> C --> E
    D --> F
    E --> F
```

If only the contribution fails, investigate its source and
configuration differences first.

---

## Issue 3: Build fails after pulling upstream changes

### Investigation

```bash
git reflog -10
git log --oneline -10
git diff OLD_SHA HEAD
git log -p -- pom.xml
```

Identify the revisions introduced during the update and inspect
changes to source code, dependencies and build configuration.

### Test the previous revision

```bash
git worktree add --detach ../previous-build OLD_SHA
```

This allows you to verify the previously working source state
without resetting your current contribution.

---

## Issue 4: Missing dependencies

### Typical errors

```text
Module not found
Package does not exist
Could not resolve dependencies
ClassNotFoundException
ImportError
```

### Git checks

```bash
git submodule status
git lfs ls-files
git status
git log -p -- pom.xml
git log -p -- package.json
```

Determine whether the missing dependency is represented by a
submodule, large asset or package declaration.

### Dependency manager commands

| Technology | Representative command |
|---|---|
| Maven | `mvn dependency:resolve` |
| Gradle | `./gradlew dependencies` |
| Node.js | `npm ci` |
| Python | `pip install -r requirements.txt` |
| uv | `uv sync` |

On Windows, Gradle projects may use `gradlew.bat` instead.

Git does not install ordinary application dependencies. Follow
the repository's documented package-manager workflow.

---

## Issue 5: Dependency version incompatibility

### Investigation

```bash
git diff upstream/main...HEAD -- pom.xml
git log -p -- pom.xml
git blame pom.xml
```

For JavaScript:

```bash
git diff upstream/main...HEAD -- package.json package-lock.json
```

For Python:

```bash
git log -p -- pyproject.toml
git log -p -- requirements.txt
```

These comparisons reveal changes to dependency declarations and
lockfiles.

Do not restore an older dependency version merely because the
current build fails. First determine whether the version change
was intentional and whether source code must be adapted.

---

## Issue 6: Tests pass locally but fail in GitHub Actions

```mermaid
flowchart TD
    A["Local Tests Pass"]
    B["CI Tests Fail"]
    C["Compare Source Revision"]
    D["Compare Runtime Versions"]
    E["Compare Environment Variables"]
    F["Compare Services and Database"]
    G["Compare OS and File Behavior"]
    H["Reproduce Exact CI Command"]

    A --> C
    B --> C
    C --> D --> E --> F --> G --> H
```

### Investigation

```bash
git status --short
git diff HEAD
git rev-parse HEAD
git ls-files
git log -p -- .github/workflows/
```

### Inspect CI logs

```bash
gh run list
gh run view RUN_ID
gh run view RUN_ID --log-failed
```

### Common differences

| Cause | Investigation |
|---|---|
| Runtime version | Compare Java, Node or Python versions |
| Uncommitted files | Inspect Git status |
| Missing secrets | Review workflow configuration |
| Database version | Compare service images |
| Timezone | Compare environment settings |
| File permissions | Inspect index modes |
| Filename case | Compare tracked filenames |
| Dependency resolution | Verify lockfiles |
| Flaky tests | Repeat controlled executions |

---

## Issue 7: Tests fail after several successful commits

Use bisect when the failure is reproducible and you have a
known-good historical revision.

```bash
git bisect start
git bisect bad HEAD
git bisect good GOOD_SHA
git bisect run ./regression-test.sh
git bisect reset
```

A focused regression test is usually more efficient than executing
the entire test suite for every selected revision.

---

## Issue 8: Stale generated files cause build failure

### Investigation

```bash
git status --ignored
git clean -ndX
```

Inspect generated directories before removing anything.

### Prefer build-specific cleanup

| Technology | Representative cleanup |
|---|---|
| Maven | `mvn clean` |
| Gradle | `./gradlew clean` |
| Node.js | `npm ci` for clean dependency installation |
| Python | Recreate an incompatible virtual environment |

Do not use `git clean -fdx` as a routine build repair command.
It can delete configuration, dependency directories and unfinished
untracked work.

---

## Issue 9: Missing environment configuration

### Investigation

```bash
git ls-files
git status --ignored
git check-ignore -v .env
git log -p -- .env.example
```

Configuration files containing credentials are commonly excluded
from Git intentionally.

Use documented environment templates and approved credentials.
Git cannot generate valid database passwords, API keys or
external service access.

---

## Issue 10: Dependency lockfile conflict

```mermaid
flowchart TD
    A["Lockfile Conflict"]
    B["Inspect Both Dependency Declarations"]
    C["Resolve Manifest Requirements"]
    D["Use Expected Package Manager Version"]
    E["Regenerate Lockfile"]
    F["Install Dependencies"]
    G["Run Tests"]
    H["Stage and Continue Integration"]

    A --> B --> C --> D --> E --> F --> G --> H
```

### Investigation

```bash
git status
git diff --name-only --diff-filter=U
```

Resolve the underlying dependency requirements before regenerating
the lockfile.

### Example

```bash
git add package.json package-lock.json
git rebase --continue
```

Use `git merge --continue` instead when resolving an ordinary merge.

Blindly choosing one lockfile version can remove dependencies
required by the other branch.

---

## Issue 11: Build works on Windows but fails on Linux

### Common causes

- Case-sensitive filenames.
- CRLF line endings.
- Missing executable permissions.
- OS-specific path separators.
- Shell incompatibilities.

### Investigation

```bash
git ls-files --eol
git ls-files --stage
git check-attr -a -- script.sh
git config --show-origin --get core.autocrlf
```

### Correct executable permission

```bash
git update-index --chmod=+x script.sh
```

### Correct case-only rename

```bash
git mv UserService.java TemporaryName.java
git mv TemporaryName.java CorrectName.java
```

Choose the final filename required by the language and project
conventions.

Do not change global line-ending settings merely to fix one
repository. Inspect its `.gitattributes` policy first.

---

## Issue 12: Build fails after switching branches

```mermaid
flowchart TD
    A["Branch A"]
    B["Branch B"]
    C["Shared Working Environment"]
    D["Old Dependencies"]
    E["Old Generated Files"]
    F["Old Database State"]
    G["Compatibility Failure"]

    A --> C
    B --> C
    C --> D --> G
    C --> E --> G
    C --> F --> G
```

### Investigation

```bash
git status
git log -1
git diff previous-branch HEAD -- pom.xml
git diff previous-branch HEAD -- package-lock.json
```

Git switches tracked source files but does not automatically
recreate databases, Docker volumes, dependency caches or virtual
environments.

Reconcile those external resources using the project's documented
development procedures.

---

## Issue 13: Database migration failure

### Typical errors

```text
Migration checksum mismatch
Column already exists
Unknown migration revision
Schema version mismatch
```

### Investigation

```bash
git log --oneline -- path/to/migrations/
git diff upstream/main...HEAD -- path/to/migrations/
git status
```

Determine whether migration files were modified, removed or applied
in an incompatible sequence.

### Representative read-only checks

```bash
alembic current
alembic history
```

For Java projects, use the configured Flyway or Liquibase
inspection commands.

Never assume that resetting Git also resets the database.
Avoid destructive migration operations against shared or production
databases.

---

## Issue 14: Tests fail after conflict resolution

### Investigation

```bash
git log --oneline --graph -15
git show HEAD
git diff upstream/main...HEAD
```

For a merge commit:

```bash
git show --cc MERGE_SHA
git show --remerge-diff MERGE_SHA
```

These commands help inspect whether the integration removed
important behavior from one side of the conflict.

Correct the implementation and rerun relevant regression and
integration tests.

---

## Issue 15: Unresolved conflict markers remain in source code

### Investigation

```bash
git grep -n -E '^(<<<<<<<|=======|>>>>>>>)'
git diff --check
git diff --cached --check
```

These commands help locate accidentally retained conflict markers
and malformed patches.

Some search matches may be legitimate separators, so inspect
the surrounding source before modifying them.

---

## Issue 16: Git history is too shallow for the build

Some projects derive versions from historical tags or commit counts.

### Investigation

```bash
git rev-parse --is-shallow-repository
git describe --tags --always
git tag
```

### Potential resolution

```bash
git fetch --deepen=100
git fetch --tags
```

If the complete history is genuinely required:

```bash
git fetch --unshallow
```

Downloading additional history can increase storage consumption,
so determine the actual build requirement first.

---

## Issue 17: Test results are inconsistent

### Possible causes

- Test order dependencies.
- Shared database state.
- Time-dependent assertions.
- Network calls.
- Race conditions.
- Uncontrolled random values.
- Resource limitations.

### Git investigation

```bash
git rev-parse HEAD
git status -sb
git log -p -- path/to/test/
git blame path/to/test/TestFile.java
```

Record the exact revision and environment for each execution.

Do not repeatedly rerun CI until a flaky test passes and treat
that as a verified fix. Investigate the source of nondeterminism.

---

## Issue 18: Insufficient disk space during build

### Investigation

```bash
git count-objects -vH
git status --ignored
git clean -ndX
docker system df
```

Determine whether storage is consumed by Git history, dependencies,
generated outputs, Docker resources or datasets.

### Typical storage consumers

| Technology | Storage location |
|---|---|
| Maven | `.m2/repository`, `target/` |
| Gradle | `.gradle/`, `build/` |
| Node.js | `node_modules/`, npm cache |
| Python | Virtual environments, pip cache |
| Docker | Images, containers and volumes |
| Machine learning | Datasets, model weights and runtime libraries |

Possible solutions include selective cleanup, partial clones,
external storage and cloud development environments.

---

# 37. Common Git Errors and Recovery

## 37.1 Error reference

| Error | Likely cause | Recommended investigation |
|---|---|---|
| not a git repository | Wrong directory | `git rev-parse --show-toplevel` |
| remote origin already exists | Remote already configured | `git remote -v` |
| repository not found | URL or access problem | Verify remote and authentication |
| Permission denied (publickey) | SSH authentication problem | `ssh -T git@github.com` |
| Authentication failed | Invalid credentials | `gh auth status` |
| non-fast-forward | Divergent branch history | Fetch and compare histories |
| src refspec does not match any | Missing branch or initial commit | `git branch`, `git log` |
| nothing to commit | No staged changes | `git status` |
| local changes would be overwritten | Incompatible working changes | Commit or stash |
| untracked files would be overwritten | Path collision | Preserve untracked files |
| unmerged paths | Unresolved conflicts | `git status` |
| MERGE_HEAD exists | Unfinished merge | Continue or abort merge |
| detached HEAD | Commit checkout | Create branch if preserving work |
| unrelated histories | Different repository ancestry | Verify repository identity |
| could not lock ref | Concurrent operation or ref conflict | Inspect repository processes |
| index.lock already exists | Active or interrupted Git operation | Verify no Git process is active |
| bad object | Missing or corrupt object | `git fsck --full` |
| shallow update not allowed | Restricted history | Deepen or unshallow |
| protected branch update failed | Branch protection | Use a contribution branch |
| GH013 rule violations | Repository ruleset | Inspect reported rules |
| pathspec did not match | Incorrect path or branch | `git branch -a`, `git ls-files` |

## 37.2 Non-fast-forward push rejection

```mermaid
flowchart TD
    A["Push Rejected"]
    B["Fetch Remote State"]
    C["Inspect Divergence"]
    D{"Expected Remote Changes?"}
    E["Integrate via Approved Merge or Rebase"]
    F["Investigate Unexpected History"]
    G["Run Tests"]
    H["Push Again"]

    A --> B --> C --> D
    D -->|Yes| E --> G --> H
    D -->|No| F
```

```bash
git fetch origin
git log --oneline --left-right HEAD...origin/feature
```

If rebasing is appropriate:

```bash
git rebase origin/feature
git push
```

Do not immediately force-push after a non-fast-forward rejection.

---

## 37.3 Accidentally committed on the wrong branch

Assuming one unpublished accidental commit and a clean working tree:

```bash
git switch -c correct-feature
git switch main
git reset --hard HEAD~1
git switch correct-feature
```

The new branch preserves the accidental commit before main is
reset.

If the commit was already published, coordinate an appropriate
revert or correction instead of rewriting shared history.

---

## 37.4 Accidentally deleted a branch

```bash
git reflog
git branch recovered-branch LOST_SHA
git switch recovered-branch
```

Locate the original branch tip and create a new reference to it.
Recovery is possible only while the required commit objects remain
available.

---

## 37.5 Accidentally staged unrelated files

```bash
git diff --cached
git restore --staged unrelated-file.java
git diff --cached
```

Unstaging removes the file from the proposed commit while preserving
its working-directory changes.

---

## 37.6 Accidentally included unrelated changes in a PR

```bash
git fetch upstream
git diff upstream/main...HEAD
git log upstream/main..HEAD
```

If the file should exactly match upstream:

```bash
git restore --source=upstream/main -- path/to/File.java
git add path/to/File.java
git commit -m "fix: remove unrelated changes"
git push
```

For complicated branch histories, creating a clean branch and
cherry-picking only intended commits may be easier to review.

---

## 37.7 Accidentally committed a large file

If the file exists only in the latest unpublished commit:

```bash
git rm --cached large-file.bin
git commit --amend --no-edit
```

Add an appropriate ignore or LFS rule when required.

If the file exists in earlier commits, amending only the latest
commit will not remove it from those historical snapshots.

Published history cleanup requires coordination and may need
specialized history-rewriting tools.

---

## 37.8 Interrupted merge or rebase

```bash
git status
```

Determine which operation is active.

For a merge:

```bash
git merge --continue
```

Or:

```bash
git merge --abort
```

For a rebase:

```bash
git rebase --continue
```

Or:

```bash
git rebase --abort
```

Do not start another integration operation while the current
one remains unfinished.

---

## 37.9 Repository lock error

A lock file can indicate that another Git process is modifying
repository metadata.

First close or inspect active Git processes and IDE operations.
Only remove a stale lock after confirming that no legitimate
Git process is using it.

Deleting an active lock can lead to inconsistent repository state.

---

## 37.10 Repository corruption

```bash
git fsck --full
git reflog
git remote -v
```

Preserve the damaged repository before attempting repairs.

A fresh clone from a healthy remote is often safer than manually
modifying Git object files. Recover unpublished commits separately
when they remain available.

---

# 38. Open-Source Contribution Workflow

This section consolidates the commands into a reusable contribution
process suitable for GSoC and professional open-source development.

## 38.1 Complete contribution lifecycle

```mermaid
flowchart TD
    A["Explore Organization"]
    B["Read Contribution Guidelines"]
    C["Fork and Clone"]
    D["Configure Upstream"]
    E["Build and Test Baseline"]
    F["Identify Suitable Issue"]
    G["Reproduce and Investigate"]
    H["Discuss or Request Assignment"]
    I["Create Contribution Branch"]
    J["Design and Implement Fix"]
    K["Run Tests"]
    L["Review and Commit"]
    M["Push and Open PR"]
    N["CI and Maintainer Review"]
    O{"Changes Requested?"}
    P["Address Feedback"]
    Q["Merge"]
    R["Synchronize Fork"]

    A --> B --> C --> D --> E --> F --> G --> H
    H --> I --> J --> K --> L --> M --> N --> O
    O -->|Yes| P --> K
    O -->|No, approved| Q --> R
```

## Stage 1: Repository onboarding

Read the repository's:

- README.
- Contribution guidelines.
- Architecture documentation.
- Code of conduct.
- Build configuration.
- Testing requirements.
- AI usage policy.
- Pull request templates.

## Stage 2: Fork and clone

```bash
git clone YOUR_FORK_URL
cd repository-name

git remote add upstream ORIGINAL_REPOSITORY_URL
git remote -v
git fetch upstream
git remote show upstream
```

Confirm that origin points to your fork and upstream points to
the original organization repository.

## Stage 3: Establish the baseline

```bash
git status -sb
git rev-parse HEAD
```

Install the documented dependencies and execute the project's
existing build and tests.

Record any pre-existing failures before implementing changes.

## Stage 4: Investigate the issue

```bash
gh issue view ISSUE_NUMBER --comments

git grep -n "relevantMethod"
git log -- path/to/File.java
git blame path/to/File.java
git log -p -- path/to/File.java
```

Identify the affected execution flow, expected behavior and
underlying root cause.

Request assignment or maintainer guidance when the project's
contribution policy requires it.

## Stage 5: Create a clean branch

```bash
git fetch upstream
git switch -c fix/issue-123 upstream/main
git status -sb
```

Replace main with the project's actual target branch.

## Stage 6: Implement using regression tests

```mermaid
flowchart LR
    A["RED: Reproduce Failure"]
    B["GREEN: Implement Correct Fix"]
    C["REFACTOR: Improve Structure"]

    A --> B --> C --> A
```

Write a failing regression test where appropriate, implement the
smallest correct solution and verify that existing behavior
remains unaffected.

## Stage 7: Review and stage

```bash
git status
git diff
git diff --check
git add -p
git diff --cached
git diff --cached --check
```

Confirm that the contribution contains only relevant source,
tests and documentation.

## Stage 8: Commit

```bash
git commit -m "fix: resolve registration validation"
```

Use the project's commit convention and add DCO sign-off or
cryptographic signatures when required.

## Stage 9: Synchronize the contribution

If the project uses a rebase-based workflow:

```bash
git fetch upstream
git rebase upstream/main
```

Resolve conflicts carefully and rerun affected tests.

## Stage 10: Final contribution inspection

```bash
git log --oneline upstream/main..HEAD
git diff upstream/main...HEAD --stat
git diff upstream/main...HEAD
```

Review the complete contribution rather than only the most
recent working-directory changes.

## Stage 11: Push and submit

```bash
git push -u origin fix/issue-123
```

```bash
gh pr create \
  --repo OWNER/REPOSITORY \
  --base main \
  --head YOUR_USERNAME:fix/issue-123
```

Include the root cause, implementation details, related issue
and tests actually executed.

## Stage 12: Handle review feedback

```bash
git add changed-files
git commit -m "fix: address review feedback"
git push
```

The existing pull request updates automatically.

If you intentionally rewrite your published personal branch,
use an appropriate lease-protected push only when the repository's
workflow permits it.

## Stage 13: Monitor verification

```bash
gh pr checks PR_NUMBER --watch
gh pr view PR_NUMBER
```

Investigate failures and respond to reviewer feedback until
the contribution is accepted or otherwise resolved.

## Stage 14: Synchronize after merge

```bash
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

After confirming that the contribution is integrated and no
unique work remains, clean up completed branches.

```bash
git branch -d fix/issue-123
```

A squash-merged branch may require additional verification
because its original commit identities were not merged directly.

## 38.2 Contributor permissions

| Operation | Upstream permission generally required? |
|---|---|
| View public repository | No |
| Fork public repository | No |
| Clone public repository | No |
| Modify local files | No |
| Create local commits | No |
| Push to your own fork | No upstream permission |
| Request issue assignment | Depends on project policy |
| Submit a pull request | Generally no write access required |
| Push directly to upstream | Yes |
| Approve protected changes | Depends on repository rules |
| Merge into upstream | Yes |

Repository settings and organizational policies can impose
additional restrictions.

---

# 39. Engineering Best Practices

## 39.1 Command safety classification

| Category | Commands |
|---|---|
| Inspection | status, log, diff, show, blame, grep |
| Ordinary development | add, commit, switch, fetch |
| Integration | merge, pull, rebase, cherry-pick |
| Recovery | reflog, revert, recovery branches |
| Potentially destructive | restore, reset, clean, stash drop |
| History rewriting | amend, rebase, force-push |
| Advanced maintenance | gc, fsck, object and reference tools |

The safety of a command depends on its options and repository
state. For example, `git reset HEAD file` is very different from
`git reset --hard`.

## 39.2 Before destructive operations

```mermaid
flowchart TD
    A["Potentially Destructive Command"]
    B["Inspect git status"]
    C["Inspect Relevant Diff"]
    D["Identify Work That Must Be Preserved"]
    E["Create Backup or Stash"]
    F["Verify Target Revision"]
    G["Execute Only Necessary Operation"]
    H["Verify Result"]

    A --> B --> C --> D --> E --> F --> G --> H
```

## 39.3 Professional development principles

1. Keep each commit focused on a coherent change.
2. Use dedicated branches for independent tasks.
3. Inspect staged changes before committing.
4. Preserve regression tests alongside fixes.
5. Do not blindly accept merge-conflict resolutions.
6. Avoid rewriting shared history without coordination.
7. Never commit credentials or personal environment files.
8. Use project-specific dependency versions.
9. Verify the upstream baseline before reporting build defects.
10. Read CI logs before attempting random fixes.
11. Avoid unrelated refactoring in bug-fix contributions.
12. Follow the project's contribution and AI usage policies.
13. Document important technical decisions.
14. Treat Git history as engineering evidence, not merely a backup.
15. Prefer reversible operations when investigating unfamiliar states.

## 39.4 Permission and safety reminder

GitHub permissions, branch protection, required reviews and CI
rules are intentional collaboration controls.

Do not attempt to bypass them. Resolve the underlying requirement
or request appropriate maintainer assistance.

---

# 40. Practical Exercises

Practice destructive operations in a disposable repository rather
than an active production or open-source checkout.

| No. | Practical task | Commands |
|---:|---|---|
| 1 | Initialize a repository and configure identity | init, config |
| 2 | Create several tracked source files | add, commit |
| 3 | Separate unrelated changes into two commits | add -p, diff |
| 4 | Create independent development branches | branch, switch |
| 5 | Perform a fast-forward merge | merge --ff-only |
| 6 | Perform a three-way merge | merge |
| 7 | Deliberately create and resolve a conflict | status, add, merge |
| 8 | Rebase an outdated feature branch | fetch, rebase |
| 9 | Resolve conflicts during rebase | rebase --continue |
| 10 | Combine several commits | rebase -i |
| 11 | Correct a local commit message | commit --amend |
| 12 | Preserve incomplete work | stash |
| 13 | Recover a deleted branch | reflog |
| 14 | Undo a published faulty commit | revert |
| 15 | Compare soft, mixed and hard reset | reset |
| 16 | Transfer a fix to another branch | cherry-pick |
| 17 | Find when a method was introduced | log -S |
| 18 | Find historical changes matching a pattern | log -G |
| 19 | Investigate the origin of a faulty line | blame, show |
| 20 | Locate a regression through binary search | bisect |
| 21 | Compare two versions of a commit series | range-diff |
| 22 | Develop two tasks simultaneously | worktree |
| 23 | Clone only relevant modules | sparse-checkout |
| 24 | Recover missing submodule content | submodule |
| 25 | Investigate ignored files | check-ignore |
| 26 | Safely remove generated files | clean -n |
| 27 | Simulate a rejected push | fetch, log, rebase |
| 28 | Submit a pull request to a test repository | gh pr create |
| 29 | Diagnose a failing CI workflow | gh run view |
| 30 | Resolve a dependency lockfile conflict | merge, diff |
| 31 | Recover committed work after a reset | reflog |
| 32 | Export and apply a patch | diff, apply |
| 33 | Create an annotated release tag | tag |
| 34 | Inspect Git object structure | cat-file |
| 35 | Transfer committed history offline | bundle |
| 36 | Diagnose Windows/Linux script permissions | ls-files, update-index |
| 37 | Compare clean baseline and feature builds | worktree, diff |
| 38 | Investigate a missing configuration file | status, check-ignore |
| 39 | Clean a contribution's commit history | fixup, rebase |
| 40 | Complete an entire simulated GSoC contribution | Combined workflow |

## Recommended learning progression

```mermaid
flowchart TD
    A["Level 1: Git Fundamentals"]
    B["Level 2: Branches and Remotes"]
    C["Level 3: Integration and Conflicts"]
    D["Level 4: Recovery and History"]
    E["Level 5: Advanced Repository Operations"]
    F["Level 6: GitHub and CI/CD"]
    G["Level 7: Real Open-Source Contributions"]

    A --> B --> C --> D --> E --> F --> G
```

| Level | Estimated focused practice |
|---|---|
| Fundamentals | 1–2 days |
| Branching and synchronization | 2 days |
| Merge and rebase | 2–3 days |
| Recovery and debugging | 2–3 days |
| Advanced operations | 2–3 days |
| GitHub and CI/CD | 2 days |
| Practical contribution simulation | 3–5 days |

The estimates are flexible. Actual proficiency depends on practical
experience rather than the number of commands memorized.

---

# 41. Quick Command Reference

## Daily development

```bash
git status -sb
git fetch upstream
git switch -c fix/issue-123 upstream/main
git diff
git add -p
git diff --cached
git commit -m "fix: describe change"
git push -u origin fix/issue-123
```

## Historical investigation

```bash
git log --oneline --graph --all --decorate
git log -- path/to/File.java
git log -p -- path/to/File.java
git blame path/to/File.java
git show COMMIT_SHA
git grep -n "methodName"
```

## Contribution review

```bash
git fetch upstream
git log upstream/main..HEAD
git diff upstream/main...HEAD
git diff --check
git diff --cached --check
```

## Recovery

```bash
git status
git reflog
git show LOST_SHA
git branch recovery LOST_SHA
```

## Conflict resolution

```bash
git status
git diff --name-only --diff-filter=U
git diff --cc
git add resolved-file
git rebase --continue
```

Use the continuation command appropriate to the active operation.

## CI investigation

```bash
gh pr checks PR_NUMBER
gh run list
gh run view RUN_ID
gh run view RUN_ID --log-failed
```

## Storage investigation

```bash
git count-objects -vH
git status --ignored
git clean -ndX
docker system df
```

---

# 42. Official Resources

## Git

- Git documentation: https://git-scm.com/docs
- Pro Git book: https://git-scm.com/book/en/v2
- Git glossary: https://git-scm.com/docs/gitglossary
- Git tutorial: https://git-scm.com/docs/gittutorial

## GitHub

- GitHub documentation: https://docs.github.com/
- GitHub CLI manual: https://cli.github.com/manual/
- GitHub Skills: https://skills.github.com/
- GitHub Actions documentation:
  https://docs.github.com/en/actions

## Additional resources

- Git LFS: https://git-lfs.com/
- Learn Git Branching: https://learngitbranching.js.org/
- Mermaid documentation: https://mermaid.js.org/
- Conventional Commits: https://www.conventionalcommits.org/

---

## Final Perspective

Learning Git is not primarily about memorizing hundreds of commands.

It is about understanding repository state, commit relationships,
collaboration boundaries and the consequences of each operation.

A proficient engineer should be able to:

- Enter an unfamiliar repository and establish a working baseline.
- Identify the source of a regression.
- Maintain focused and reviewable contributions.
- Integrate upstream changes without losing work.
- Recover safely from common development mistakes.
- Diagnose CI failures systematically.
- Collaborate effectively with maintainers and other engineers.

The objective is not merely to use Git successfully when everything
works. It is to remain productive and preserve engineering integrity
when development becomes complicated.

---

**Document:** Git & GitHub Engineering Handbook

**Coverage:** Beginner to advanced practical software engineering

**Applications:** Open-source contributions, GSoC, backend development,
team collaboration, debugging, CI/CD and production maintenance

**Maintenance:** Extend this handbook with verified project-specific
commands and lessons learned during actual development.

