# Contribution Guidelines

Group 2 - Nausicaä's Global Green Initiative

This document describes how team members should work with
Git, GitHub and Jira throughout the project.

## 1. Branching Strategy

| Branch | Purpose |
| --- | --- |
| `main` | Production |
| `develop` | Development integration and staging |
| Working branches | Individual Jira work items |

- `develop` is the default branch.
- Regular working branches are created from `develop`.
- Completed work is merged into `develop` through pull requests.
- Production releases are merged from `develop` into `main`.
- Both permanent branches are protected.
- Completed working branches are retained for project traceability.

## 2. Naming Conventions

### Branch Names

Format:

`<type>/KAN-<number>-<short-description>`

### Commit Messages and Pull Request Titles

Format:

`<type>(KAN-<number>): <short-description>`

| Branch Type | Commit / PR Type | Purpose |
| --- | --- | --- |
| feature | feat | New functionality |
| fix | fix | Bug fixes |
| docs | docs | Documentation |
| infra | infra | Infrastructure |
| ci | ci | CI/CD configuration |
| test | test | Automated tests |
| refactor | refactor | Code improvements without changing functionality |
| chore | chore | Project maintenance |
| hotfix | fix | Urgent production fixes |

Examples for reference only:

| Branch Name | Commit or PR Title |
| --- | --- |
| feature/KAN-XXX-grant-form | feat(KAN-XXX): add grant form |
| fix/KAN-XXX-validation | fix(KAN-XXX): fix validation |
| docs/KAN-XXX-contribution-guide | docs(KAN-XXX): add contribution guidelines |
| chore/KAN-XXX-dependencies | chore(KAN-XXX): update dependencies |

Always replace `KAN-XXX` with your actual Jira work item key.

Use uppercase letters for the Jira key and clear
descriptions in English.

Create a separate working branch for each work item.
Do not reuse completed branches for unrelated work.

## 3. Initial Repository Setup

This section describes the initial setup required
before starting development.

It normally needs to be completed only once.

### Step 1 - Required Tools

Make sure the following tools are installed:

- [Git](https://git-scm.com/downloads)
- [GitHub CLI](https://cli.github.com/)
- Your preferred IDE

Use your existing personal GitHub account and
your existing membership in the project organisation.

### Step 2 - Authenticate Your Local Git Environment

Being signed into GitHub in your browser does not
automatically authenticate Git commands running
on your computer.

Open your terminal and run:

```bash
gh auth login --hostname github.com --git-protocol https --web
```

Follow the instructions in the terminal and browser.
Sign in with your personal GitHub account and
authorise GitHub CLI.

Configure Git to use these credentials:

```bash
gh auth setup-git
```

Verify that you are authenticated:

```bash
gh auth status
```

Make sure the displayed GitHub username matches
your personal account.

Check your repository permissions:

```bash
gh repo view ATU-DevOps-Group2/group2-nausicaa-global-green-initiative --json viewerPermission
```

Your permission should be WRITE, MAINTAIN or ADMIN.

If you do not have sufficient permissions, contact
the repository administrator.

Contributors who already use SSH, Git Credential
Manager or IDE authentication may continue using
their existing authentication method.

Do not share your personal authentication credentials.

### Step 3 - Clone the Repository

Open a terminal in the directory where you want
to store the project.

Download the shared repository:

```bash
git clone https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative.git
```

Navigate into the project directory:

```bash
cd group2-nausicaa-global-green-initiative
```

The clone command automatically creates a local
Git repository, downloads its history and configures
the connection to the remote GitHub repository.

There is no need to run `git init` or create
a separate repository on GitHub.

### Step 4 - Verify the Remote Connection

Check which remote repository is connected
to your local repository:

```bash
git remote -v
```

The expected result is:

```text
origin https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative.git (fetch)

origin https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative.git (push)
```

If the correct repository is displayed, no additional
remote configuration is required.

If origin points to an incorrect repository, first
confirm that you are in the correct local project
directory, then update the remote URL:

```bash
git remote set-url origin https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative.git
```

If origin is missing from an existing local Git
repository, add it:

```bash
git remote add origin https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative.git
```

Verify the connection again:

```bash
git remote -v
git fetch origin
```

The fetch command retrieves the latest remote
repository information without modifying
your working files.

### Step 5 - Configure Your Git Identity

Check your existing Git identity:

```bash
git config user.name
git config user.email
```

If the information is missing or incorrect,
configure it for this repository:

```bash
git config user.name "YOUR FULL NAME"
git config user.email "YOUR GITHUB EMAIL"
```

Replace the placeholders with your own details.

Use an email associated with your GitHub account
or your GitHub-provided private email address.

This information identifies the author of your
commits. It is separate from authentication.

### Step 6 - Open the Project in Your IDE

Open the cloned project directory in your
preferred IDE.

Your IDE should automatically recognise
the existing Git repository.

You can now use the IDE's built-in Git tools
or the terminal to work with the repository.

No test commits, test branches or test pushes
are required.

## 4. Standard Development Workflow

Follow this process for each Jira work item.

### Step 1 - Start a Jira Work Item

- Review the requirements and acceptance criteria.
- Assign the work item to yourself as agreed.
- Move the work item to In Progress.

### Step 2 - Update Your Local Repository

Before starting new work, make sure your previous
changes have been saved and committed where necessary.

Switch to the development branch:

```bash
git switch develop
```

Download and integrate the latest changes:

```bash
git pull --ff-only origin develop
```

If the update fails, investigate the reason
before continuing.

### Step 3 - Create Your Working Branch

Create a new branch from the updated `develop`.

The following command is an example of the
required branch naming format:

```bash
git switch -c feature/KAN-XXX-your-branch-description
```

Before running the command, replace:

- `feature` with the appropriate branch type.
- `KAN-XXX` with your actual Jira work item key.
- `your-branch-description` with a description
  of your work.

Verify your current branch:

```bash
git branch --show-current
```

If you are continuing an existing work item,
switch to your existing working branch instead
of creating a new one:

```bash
git switch feature/KAN-XXX-your-branch-description
```

Always use your actual branch name.

Never develop directly on `main` or `develop`.

### Step 4 - Develop and Verify Your Changes

Implement the required changes in your IDE.

Before publishing your changes, verify that
they work as intended and do not break
existing functionality.

Follow the relevant project setup and testing
instructions where available.

Commit your changes using your IDE or terminal,
following the agreed commit message convention.

Do not include unrelated files, temporary files,
credentials or sensitive information.

### Step 5 - Synchronise Before Every Push

Other contributors may have updated the repository
while you were working.

Before every push, save and commit your work.

Retrieve the latest remote changes:

```bash
git fetch origin
```

While remaining on your working branch, integrate
the latest development changes:

```bash
git merge origin/develop
```

If your working branch already exists on GitHub,
also check whether its remote counterpart contains
changes that are missing locally.

Integrate any legitimate remote changes
before pushing.

If conflicts occur, follow the conflict
resolution guidelines in Section 5.

Verify that your changes still work after
integrating the latest updates.

### Step 6 - Push Your Working Branch

For the first push:

```bash
git push -u origin feature/KAN-XXX-your-branch-description
```

Replace the example branch name with your
actual working branch name.

This publishes your local working branch
to the shared GitHub repository and establishes
a tracking connection between the local
and remote working branches.

For subsequent pushes:

```bash
git push
```

If authentication is requested, complete it
using your personal GitHub account.

If you receive a permission error, verify
your authentication and repository access.

If Git rejects your push because the remote
branch contains newer changes, fetch and
investigate those changes before continuing.

Do not overwrite remote changes simply
to make a push succeed.

### Step 7 - Create a Pull Request

Open the project repository on GitHub.

1. Select the Pull requests tab.
2. Click New pull request.
3. Set the base branch to `develop`.
4. Set the compare branch to your working branch.
5. Review the proposed changes.
6. Click Create pull request.
7. Enter the title using the agreed naming convention.
8. Complete the pull request template.
9. Click Create pull request to submit it.

In the right-hand sidebar:

1. Find the Reviewers section.
2. Open the reviewer selection.
3. Select another project team member.

GitHub will send a review request to
the selected contributor.

Add the pull request link to the corresponding
Jira work item.

Move the work item to the appropriate
review status.

### Step 8 - Review and Address Feedback

If a reviewer requests changes, an automated
check fails or a conflict blocks the pull request:

1. Investigate the reason.
2. Return to your existing working branch.
3. Make the necessary changes in your IDE.
4. Verify and commit the changes.
5. Fetch and integrate the latest remote changes.
6. Push to the same working branch.

The existing pull request updates automatically.

Do not create a new branch or pull request
for review corrections.

Request another review when the changes are ready.

Resolve review conversations once the corresponding
issues have been addressed.

### Step 9 - Merge the Pull Request

Once the pull request has been approved,
all review conversations have been resolved
and all applicable checks have passed:

1. Open the existing pull request on GitHub.
2. Click Merge pull request.
3. Review the merge commit title and description.
4. Click Confirm merge.

Do not click Delete branch after merging.

If merging remains blocked, investigate the
outstanding requirements instead of bypassing
repository protection.

### Step 10 - Complete the Jira Work Item

After merging:

- Confirm that the pull request has been merged.
- Confirm that the pull request link is recorded in Jira.
- Attach relevant verification evidence if required.
- Confirm that the acceptance criteria are satisfied.
- Update the work item according to the agreed
  Definition of Done and Jira workflow.

Before starting the next work item, return
to the development branch and update it:

```bash
git switch develop
git pull --ff-only origin develop
```

## 5. Conflict Resolution

Merge conflicts are a normal part of teamwork.

If conflicts occur:

- Identify the affected files and contributors.
- Review both versions of the conflicting code.
- Contact the contributors responsible for the
  affected changes.
- Agree on how the changes should be combined.
- Resolve the conflicts and verify the result.

Do not blindly accept all current or incoming changes.

Do not delete or overwrite another contributor's
code simply to resolve a conflict.

If you are unsure, stop and ask for help.

To cancel an unfinished merge:

```bash
git merge --abort
```

To cancel an unfinished rebase:

```bash
git rebase --abort
```

## 6. Rebase and Force Push

Developers may use local rebase on their own
working branches as an alternative to merge.

If rebased commits have already been published,
a force push may be required.

Force push is permitted only on your own active
working branch, provided no other contributors
are working on it and no unexpected remote
changes are present.

Use:

```bash
git push --force-with-lease
```

Inspect the remote branch before rewriting
published commit history.

Force pushing to shared branches, `main`, `develop`
or completed and merged branches is prohibited.

## 7. Pull Request Review and Protection

Both `main` and `develop` are protected by
the repository ruleset.

| Rule | Configuration |
| --- | --- |
| Direct pushes | Prohibited |
| Force pushes | Prohibited |
| Permanent branch deletion | Prohibited |
| Pull requests | Required |
| Peer approvals | Minimum 1 |
| Approval after new changes | Required |
| Approval of latest reviewable push | Required |
| Review conversation resolution | Required |
| Merge Commit | Enabled |
| Squash Merge | Disabled |
| Rebase Merge | Disabled |
| Automatic merge | Disabled |
| Automatic branch deletion | Disabled |
| Bypass actors | None |

Reviewers should verify that the changes satisfy
the work item requirements, follow the project
architecture and do not introduce unintended problems.

Merge Commit preserves the individual commits
and development history included in the branch.

Disabling Rebase Merge in GitHub does not prevent
developers from performing local rebase operations
on their own working branches.

## 8. Production Releases and Hotfixes

Production releases are merged from `develop`
into `main` through a reviewed pull request.

Urgent production hotfixes are created from
the latest version of `main` and merged into
`main` through a reviewed pull request.

Production hotfixes must also be integrated back
into `develop` through a reviewed pull request.

## 9. Jira and CI/CD Integration

Jira is the primary project management system.

Always include the complete Jira work item key
in branch names, commit messages and pull request titles.

Jira–GitHub integration will provide automatic
development activity tracking once configured
and verified.

Automated CI/CD checks will be introduced incrementally
through GitHub Actions.

Planned deployment mapping:

| Branch | Environment |
| --- | --- |
| `develop` | Staging |
| `main` | Production |

Once mandatory automated checks are configured,
they must pass before the pull request can be merged.

## 10. Alternative Development Tools

Team members may use their preferred IDE,
Git terminal or GitHub CLI.

The same branching, naming, review and
repository protection rules apply regardless
of the tools used.

Pull requests must include the agreed
pull request template.

The GitHub web interface is the recommended
option for creating and reviewing pull requests.

## 11. Security Rules

- Never commit passwords, tokens or private keys.
- Never commit local `.env` files.
- Use `.env.example` for configuration examples.
- Never include real credentials in examples.
- Never publish personal or sensitive application data.
- Report accidentally exposed credentials immediately.
- Revoke and rotate exposed credentials.
- Do not bypass repository protection rules.

## 12. Project Resources

- [Jira](https://group2prototype.atlassian.net/)
- [GitHub Repository](https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative)
- [Project README](README.md)
- [Git Documentation](https://git-scm.com/docs)
- [GitHub CLI](https://cli.github.com/)
- [GitHub Authentication Guide](https://docs.github.com/en/github-cli/github-cli/authenticating-with-github-cli)
- [GitHub Pull Request Guide](https://docs.github.com/en/pull-requests/get-started/pull-request-quickstart)
