# Creating and Synchronizing a GitHub Enterprise Fork from GitHub.com

## Objective

GitHub Enterprise (github.ibm.com) does not support directly forking repositories from GitHub.com. To maintain an internal copy, we create a repository in GitHub Enterprise and periodically synchronize selected branches from the upstream GitHub.com repository.

This document demonstrates the workflow using the following repositories:

### Source Repository (GitHub.com)

```text
https://github.com/pjsharath28/sync-demo
```

### Target Repository (GitHub Enterprise)

```text
git@github.ibm.com:sharath-pj/sync-demo.git
```

Only selected branches are synchronized.

---

# Part 1 - Initial Setup

## Step 1: Create the Repository on GitHub.com

Create a repository named:

```text
sync-demo
```

Clone and initialize it locally:

```bash
mkdir sync-demo
cd sync-demo

echo "# sync-demo" > README.md

git init
git add README.md
git commit -m "Initial commit"

git branch -M main

git remote add origin https://github.com/pjsharath28/sync-demo.git
git push -u origin main
```

---

## Step 2: Create Additional Branches

Example:

```bash
git checkout -b release-1.0

echo "Release branch" > app.txt

git add app.txt
git commit -m "Create release branch"

git push origin release-1.0
```

At this point GitHub.com contains:

```text
main
release-1.0
```

---

## Step 3: Create an Empty Repository in GitHub Enterprise

Create a repository named:

```text
sync-demo
```

Repository URL:

```text
git@github.ibm.com:sharath-pj/sync-demo.git
```

Important:

* Create an empty repository.
* Do not initialize with a README.
* Do not create branches manually.

---

## Step 4: Add GitHub Enterprise as a Remote

From the local repository:

```bash
git remote add ibm git@github.ibm.com:sharath-pj/sync-demo.git
```

Verify:

```bash
git remote -v
```

Expected output:

```text
origin  https://github.com/pjsharath28/sync-demo.git
ibm     git@github.ibm.com:sharath-pj/sync-demo.git
```

---

## Step 5: Push Required Branches to GitHub Enterprise

Push only the branches that need to be maintained internally.

Example:

```bash
git push ibm main
git push ibm release-1.0
```

GitHub Enterprise now contains:

```text
main
release-1.0
```

---

## Step 6: Rename the Source Remote

Rename the GitHub.com remote from `origin` to `upstream`.

```bash
git remote rename origin upstream
```

Verify:

```bash
git remote -v
```

Expected output:

```text
upstream https://github.com/pjsharath28/sync-demo.git
ibm      git@github.ibm.com:sharath-pj/sync-demo.git
```

This establishes the following convention:

```text
upstream = GitHub.com repository
ibm      = GitHub Enterprise repository
```

---

# Part 2 - Synchronizing Changes

## Repository Flow

```text
GitHub.com (upstream)
        |
        | git fetch
        v
Local Repository
        |
        | git push
        v
GitHub Enterprise (ibm)
```

---

## Step 1: Fetch Latest Changes from GitHub.com

Whenever new commits are added to GitHub.com:

```bash
git fetch upstream
```

This updates local tracking references such as:

```text
upstream/main
upstream/release-1.0
```

---

## Step 2: Synchronize a Single Branch

To synchronize the latest `main` branch:

```bash
git push ibm upstream/main:main
```

Meaning:

```text
Source      : upstream/main
Destination : ibm/main
```

This updates the `main` branch in GitHub Enterprise to match the latest state of GitHub.com.

---

## Step 3: Synchronize Multiple Branches

Example:

```bash
git fetch upstream

git push ibm upstream/main:main
git push ibm upstream/release-1.0:release-1.0
```

This updates:

```text
upstream/main         -> ibm/main
upstream/release-1.0  -> ibm/release-1.0
```

---

## Example

Assume a new commit is merged into GitHub.com:

Before sync:

```text
GitHub.com (upstream/main)

A --- B --- C

GitHub Enterprise (main)

A --- B
```

Run:

```bash
git fetch upstream
git push ibm upstream/main:main
```

After sync:

```text
GitHub.com (upstream/main)

A --- B --- C

GitHub Enterprise (main)

A --- B --- C
```

Both repositories are now aligned.

---

## Optional Jenkins Automation

Synchronization can be automated through Jenkins.

Example:

```bash
#!/bin/bash
set -e

git fetch upstream

git push ibm upstream/main:main
git push ibm upstream/release-1.0:release-1.0
```

This job can be scheduled or triggered manually whenever updates are required.

---

# Summary

One-time setup:

```bash
git remote add ibm git@github.ibm.com:sharath-pj/sync-demo.git

git push ibm main
git push ibm release-1.0

git remote rename origin upstream
```

Ongoing synchronization:

```bash
git fetch upstream

git push ibm upstream/main:main
git push ibm upstream/release-1.0:release-1.0
```

This approach provides a lightweight GitHub Enterprise fork that tracks only the required branches from GitHub.com without mirroring the entire repository.

