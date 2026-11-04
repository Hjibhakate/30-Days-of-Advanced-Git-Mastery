
# Day 01: Git Internals — How Git Stores Data

![Day 1 - Git Internals](./day1.png)

##  Introduction

Git is a distributed version control system that tracks changes in your code. But have you ever wondered what happens internally when you run `git add` or `git commit`?

Git stores project information in a structured database inside the `.git` directory. Understanding this structure helps you debug repository problems, recover lost commits, and work confidently with advanced Git commands.

##  1. Understanding the `.git` Directory

When you initialize a Git repository, Git creates a hidden `.git` directory.

```bash
git init
ls -la .git
```

This directory contains the information Git needs to track your project's history.

Important components include:

- **`objects/`** — stores Git objects such as blobs, trees, commits, and tags.
- **`refs/`** — stores references to commits, including branches and tags.
- **`HEAD`** — identifies the current branch or directly identifies a commit in detached HEAD mode.
- **`config`** — stores repository-specific configuration.

Git may also use other files and directories, such as `index`, `logs/`, and `packed-refs`.

## 2. Git Objects: The Foundation of Git

Git stores data using four primary object types.

### A. Blob — File Content

A blob stores the content of a file, not its filename or directory location.

For example, two files containing exactly the same text can reference the same blob object.

```bash
echo "Hello Git" > file1.txt
cp file1.txt file2.txt

git add file1.txt file2.txt
git ls-files -s
```

Check the object IDs displayed in the output. If both files have identical content, they will normally have the same blob object ID.

**Key point:** A blob represents content, while filenames are recorded in tree objects.

### B. Tree — Directory Structure

A tree object represents a directory snapshot. It records filenames, file modes, object IDs, and references to blobs or other trees.

Think of a tree as a directory listing that connects filenames to their corresponding Git objects.

```bash
git write-tree
git ls-tree HEAD
```

The first command writes the current index as a tree object. The second displays the contents of the tree referenced by the latest commit.

### C. Commit — A Snapshot in History

A commit identifies a project snapshot through its root tree and stores metadata such as:

- Author and committer information
- Commit message
- Parent commit reference or references

A normal commit usually has one parent. A root commit has none, while a merge commit commonly has two or more.

```bash
git log --oneline --graph --all
git cat-file -p HEAD
```

These commands help you inspect commit history and the metadata of the current commit.

### D. Tag — A Named Release

An annotated tag is a Git object that can contain a tagger, a message, and a reference to the tagged object. Lightweight tags are simply references and do not create tag objects.

```bash
git tag -a v1.0 -m "First release"
git cat-file -p v1.0
```

This creates an annotated tag and displays the tag object's contents.

##  3. References: How Branches Point to Commits

A branch is not a separate copy of your project. A branch name typically points to a commit, and new commits advance that reference.

For example:

```text
A --- B --- C
          ^
          main
```

Here, `main` points to commit C.

When you create another commit on `main`, the branch reference advances to the new commit.

```bash
git branch
git show-ref
```

References can be stored as individual files or packed together, depending on the repository.

##  4. Understanding HEAD

`HEAD` usually identifies the branch you currently have checked out.

For example, `.git/HEAD` might contain:

```text
ref: refs/heads/main
```

This means HEAD refers to the `main` branch.

To inspect it:

```bash
cat .git/HEAD
git symbolic-ref HEAD
git rev-parse HEAD
```

- `cat .git/HEAD` displays the HEAD file.
- `git symbolic-ref HEAD` shows the symbolic reference when HEAD is attached to a branch.
- `git rev-parse HEAD` prints the current commit ID.

In detached HEAD mode, HEAD identifies a commit directly rather than referring to a branch.

##  5. Pro Trick: Content-Addressable Storage

Git calculates an object ID using a hash of the object's type, size, and content.

For example, conceptually, a blob's hash is calculated from data structured like this:

```text
blob <content-size>\0<file-content>
```

The hash is not calculated from the filename.

This gives Git an important property: identical object content under the same hash format produces the same object ID.

Traditional Git repositories use SHA-1 object IDs, which are 40 hexadecimal characters. Git also supports SHA-256 repositories, whose object IDs have a different length.

**Why is this useful?**

- Git can reuse identical objects.
- Object IDs help Git identify and verify stored data.
- Changes to content produce different object IDs in normal cases.
- Git can detect many forms of accidental corruption.

**Security note:** SHA-1 has known collision weaknesses. Do not treat a Git object ID as a modern security guarantee or proof of authenticity.

##  6. Hands-On Lab: Inspect Git Internals

Run these commands in a test repository:

```bash
# Initialize a repository
git init git-internals-lab
cd git-internals-lab

# Configure identity for this test repository
git config user.name "Git Learner"
git config user.email "learner@example.com"

# Create and commit a file
echo "Learning Git internals" > hello.txt
git add hello.txt
git commit -m "Day 1: Learn Git internals"

# Inspect the current commit
git cat-file -p HEAD

# Find the root tree object
git rev-parse HEAD^{tree}

# Display files in the current commit
git ls-tree -r HEAD

# Inspect repository storage statistics
git count-objects -v
```

**What to observe:**

1. The commit references a tree object.
2. The tree references a blob containing the file's content.
3. The branch reference identifies the latest commit.
4. Git stores these objects in its internal object database, potentially using packfiles for storage efficiency.

## 7. The Complete Git Data Flow

```text
Your Working Directory
          |
          | git add
          v
        Blob
   (file content)
          |
          v
        Tree
 (directory snapshot)
          |
          | git commit
          v
       Commit
 (tree + metadata + parents)
          |
          v
    Branch Reference
          |
          v
         HEAD
```

This is a conceptual flow, not a literal sequence of files being moved. `git add` writes or reuses blob objects and updates the index. A commit records a tree based on the index and links it to its parent commit or commits.

##  8. Key Takeaways

- Git stores content in objects rather than simply saving a full independent copy for every commit.
- Blobs contain file content; trees describe directory structure.
- Commits connect snapshots into a history graph.
- Branches are movable references to commits.
- HEAD identifies the current branch or commit.
- Git object IDs depend on object content and the repository's hash format.

##  Day 1 Challenge

Create two files with identical content and stage them:

```bash
echo "Same content" > first.txt
echo "Same content" > second.txt
git add first.txt second.txt
git ls-files -s
```

**Question:** Why can two different filenames have the same blob object ID?

**Answer:** Because the blob hash is based on the object's type, size, and content—not the filename. The tree object records the filenames and links them to the blob.

---

**Code Smarter • Debug Deeper • Master Git**

#30DaysOfGitMastery #GitInternals #Git #DevOps #SoftwareEngineering
