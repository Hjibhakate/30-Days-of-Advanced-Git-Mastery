
# Day 02: Git Object Model
## Blobs, Trees, Commits & Tags

![Day 2 ](./day2.png)

### 1. What is the Git Object Model?

Git stores project information using four main types of objects:

1. Blob
2. Tree
3. Commit
4. Tag

These objects form the internal storage system that allows Git to track files, directories, snapshots, and version history.

Git objects are content-addressed. Git calculates a hash (traditionally SHA-1 in standard repositories) to identify each object.

---

### 2. Blob Object

**What is a Blob?**

A Blob (Binary Large Object) stores the actual content of a file.

Important points:
- Stores file content.
- Does not store the filename.
- Does not store directory information.
- Identical content can reuse the same blob object.

**Example:**

```bash
echo "Hello Git" > hello.txt

git add hello.txt

git cat-file -t <blob-hash>
```

Expected output:

```text
blob
```

To see the content:

```bash
git cat-file -p <blob-hash>
```

Output:

```text
Hello Git
```

**Remember:** Blob = File Content.

---

### 3. Tree Object

**What is a Tree?**

A Tree object stores the structure of a directory.

It connects filenames and file permissions to their corresponding Blob objects. It can also reference other Tree objects (subdirectories).

Important points:
- Stores filenames.
- Stores file modes.
- References Blob objects.
- References other Tree objects.
- Represents directory structure.

**Example:**

```bash
mkdir project
echo "Git Learning" > project/notes.txt

git add project/

git write-tree
```

To inspect a tree:

```bash
git cat-file -p <tree-hash>
```

Example output:

```text
100644 blob abc123... notes.txt
```

**Remember:** Tree = Directory Structure.

---

### 4. Commit Object

**What is a Commit?**

A Commit object represents a snapshot of your project at a particular point in time.

It contains references to:
- Root Tree object.
- Parent commit(s), if present.
- Author information.
- Committer information.
- Commit message.

Important points:
- Records project snapshots.
- Connects commits into history.
- Can have multiple parents after a merge.
- The first commit has no parent.

**Example:**

```bash
git add .

git commit -m "Day 02: Learning Git Objects"
```

Find the commit hash:

```bash
git rev-parse HEAD
```

Inspect the commit:

```bash
git cat-file -p HEAD
```

Example output:

```text
tree abc123...
parent def456...
author Developer <dev@example.com>
committer Developer <dev@example.com>

Day 02: Learning Git Objects
```

**Remember:** Commit = Snapshot + History.

---

### 5. Tag Object

**What is a Tag?**

A Git tag provides a named reference to a particular point in repository history.

There are two main types:

**1. Lightweight Tag**
- A simple reference to a commit.
- Does not create a separate Git tag object.

Example:

```bash
git tag v1.0
```

**2. Annotated Tag**
- Creates a separate tag object.
- Contains tagger information, date, message and target object.

Example:

```bash
git tag -a v2.0 -m "Version 2.0 Release"
```

Inspect an annotated tag:

```bash
git cat-file -t v2.0
```

Output:

```text
tag
```

**Remember:** Tag = Named Reference to a Version.

---

### 6. How These Four Objects Work Together

Consider this project:

```text
my-project/
│
├── index.html
├── style.css
│
└── images/
    └── logo.png
```

Git internally represents it like this:

```text
          COMMIT
             |
             v
          ROOT TREE
          /       \
         /         \
      BLOB        TREE
   index.html      |
   style.css       v
                BLOB
               logo.png
```

Explanation:

1. Blob stores the contents of each file.
2. Tree organizes files and subdirectories.
3. Commit points to the root Tree and records project history.
4. Tag provides a named reference to a specific version.

---

### 7. Important Git Commands

| Command | Purpose |
|---------|---------|
| git cat-file -t HASH | Shows object type |
| git cat-file -p HASH | Displays object content |
| git hash-object FILE | Calculates object hash |
| git ls-tree HEAD | Lists tree contents |
| git rev-parse HEAD | Displays current commit hash |
| git log --oneline | Displays commit history |
| git tag | Lists tags |
| git show v1.0 | Shows tag or commit details |

---

### 8. Unique Debugging Trick: Trace the Git Object Chain

When debugging a repository, you can trace a file backward through Git's object model.

**Step 1: Find the commit hash**

```bash
git rev-parse HEAD
```

**Step 2: Inspect the commit**

```bash
git cat-file -p HEAD
```

Find the root tree hash.

**Step 3: Inspect the tree**

```bash
git ls-tree HEAD
```

Find the blob hash associated with your file.

**Step 4: Inspect the blob**

```bash
git cat-file -p <blob-hash>
```

Now you can inspect the exact content stored in Git.

**Pro Tip:**

Instead of immediately blaming Git when a file appears incorrect, trace:

```text
COMMIT → TREE → BLOB → FILE CONTENT
```

This helps identify whether the issue is related to the committed snapshot, directory structure, or stored file content.

---

### 9. Practical Hands-On Challenge

Create a small Git repository and inspect its objects.

**Step 1: Create a repository**

```bash
mkdir git-object-lab
cd git-object-lab

git init
```

**Step 2: Create files**

```bash
echo "Learning Git Internals" > notes.txt

mkdir src

echo "print('Hello Git')" > src/app.py
```

**Step 3: Add files**

```bash
git add .
```

**Step 4: Create a commit**

```bash
git commit -m "Initial Git Object Lab"
```

**Step 5: Inspect the objects**

```bash
git cat-file -p HEAD

git ls-tree HEAD

git log --oneline
```

**Step 6: Create an annotated tag**

```bash
git tag -a v1.0 -m "First Lab Release"

git show v1.0
```

---

### 10. Day 02 Final Revision

| Object | Stores |
|--------|--------|
| Blob | File Content |
| Tree | Directory Structure |
| Commit | Snapshot and History |
| Tag | Named Reference |

**Important Interview Questions:**

1. What is the difference between Blob and Tree?
2. Does a Blob store a filename?
3. Can a Tree contain another Tree?
4. What information does a Commit store?
5. What is the difference between lightweight and annotated tags?
6. How does Git identify objects?
7. How can you inspect an object's internal content?

---

### What I Learned Today

- Understood how Git stores project data internally.
- Learned the difference between Blob, Tree, Commit and Tag.
- Practiced inspecting Git objects using `git cat-file`.
- Learned how commits connect to trees and blobs.
- Explored Git's internal debugging approach.

**Day 02 Completed!**

Next Topic: Day 03 – HEAD, Refs & Detached HEAD.

#Git #GitInternals #GitMastery #VersionControl #DevOps #SoftwareEngineering
