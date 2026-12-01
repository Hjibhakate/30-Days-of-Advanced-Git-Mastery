
# Day 04: Recover Lost Commit History – Git Reflog
![Day 4 ](./Day4.png)

## 1. What is Git Reflog?

Git Reflog (Reference Logs) is a Git feature that records changes to the positions of HEAD and branch references in your local repository.

It helps you find previous commit references when you accidentally:
- Delete a branch.
- Reset a branch to an older commit.
- Perform an incorrect rebase.
- Move HEAD to the wrong commit.
- Lose track of a commit after changing branch history.

**In simple words:** Git Reflog works like a local history of where your Git references have been. It can help you recover commits that are no longer reachable through your current branch history.

## 2. How Does Git Reflog Work?

Whenever HEAD or a branch reference moves, Git generally records that update in the reflog.

For example:

    Commit A → Commit B → Commit C → Commit D

Suppose you accidentally execute:

```bash
git reset --hard HEAD~2
```

Your branch moves back to Commit B.

The current branch history now looks like:

    Commit A → Commit B

But commits C and D may still be recoverable through the reflog.

This is where Git Reflog becomes useful.

## 3. Important Git Reflog Commands

### Command 1: View Reflog History

```bash
git reflog
```

Displays recent HEAD movements.

To inspect all available reference logs:

```bash
git reflog --all
```

To display timestamps:

```bash
git reflog --date=local
```

### Command 2: Find the Lost Commit

Example output:

```text
abc1234 HEAD@{0}: reset: moving to HEAD~2
def5678 HEAD@{1}: commit: Update login functionality
ghi9012 HEAD@{2}: commit: Fix authentication bug
```

Here:
- `HEAD@{0}` represents the latest recorded HEAD position.
- `HEAD@{1}` represents the previous HEAD position.
- `HEAD@{2}` represents an older HEAD position.

Find the commit hash associated with the commit you want to recover.

**Important:** HEAD@{n} positions can change as new reflog entries are created. Copy the actual commit hash for reliable recovery.

### Command 3: Create a Rescue Branch

After finding the lost commit hash, execute:

```bash
git branch rescue <commit-hash>
```

Example:

```bash
git branch rescue ghi9012
```

This creates a new branch named `rescue` pointing to the recovered commit.

It does not delete or overwrite your existing branch.

### Command 4: Verify the Recovered Commit

```bash
git log --oneline rescue
```

This displays the commit history of the rescue branch.

### Command 5: Switch to the Rescue Branch

```bash
git switch rescue
```

Now you can inspect the recovered code and decide how to restore it to your main branch.

## 4. Real-World Example

Imagine you are working on an authentication feature.

Your commit history:

```text
A → B → C → D
```

You accidentally execute:

```bash
git reset --hard HEAD~2
```

Your branch now points to:

```text
A → B
```

You realize that commits C and D contained important code.

**Recovery process:**

Step 1: Inspect reflog.

```bash
git reflog --all
```

Step 2: Find the commit hash of D.

Step 3: Create a rescue branch.

```bash
git branch rescue <commit-hash-of-D>
```

Step 4: Verify the recovered history.

```bash
git log --oneline rescue
```

Step 5: Inspect the recovered code.

```bash
git switch rescue
```

Your recovered commit history is now accessible through the rescue branch.

## 5. Pro Tip: Copy the Commit Hash

Instead of depending on:

```bash
HEAD@{2}
```

Prefer copying the actual commit hash:

```bash
git branch rescue abc1234
```

**Why?**

HEAD@{2} is a relative reflog position. Its meaning can change when new HEAD updates occur.

A commit hash identifies a specific commit, making it a safer reference for recovery.

## 6. Important Things to Remember

- Reflog is maintained locally, not automatically shared with remote repositories.
- Reflog entries can expire according to Git configuration and maintenance.
- A commit that has been garbage-collected may no longer be recoverable through reflog.
- Avoid running cleanup or garbage-collection commands before checking whether a lost commit can be recovered.
- `git reset --hard` can also discard uncommitted working-tree changes. Reflog does not guarantee recovery of those changes.
- Always inspect your recovered branch before merging or replacing your main branch.

## 7. Practice Task

Try this experiment in a disposable test repository.

**Step 1: Create a repository.**

```bash
mkdir git-reflog-practice
cd git-reflog-practice
git init
```

**Step 2: Create and commit a file.**

```bash
echo "Version 1" > demo.txt
git add demo.txt
git commit -m "Initial commit"
```

**Step 3: Create another commit.**

```bash
echo "Version 2" >> demo.txt
git add demo.txt
git commit -m "Add version 2"
```

**Step 4: Reset to the previous commit.**

```bash
git reset --hard HEAD~1
```

**Step 5: Find the lost commit.**

```bash
git reflog
```

**Step 6: Recover it.**

Copy the hash of the second commit and execute:

```bash
git branch rescue <commit-hash>
```

**Step 7: Verify your recovery.**

```bash
git log --oneline rescue
git switch rescue
```

You should now be able to access Version 2 again.

## 8. Key Takeaways

| Concept | Purpose |
|---|---|
| Git Reflog | Tracks local reference movements |
| `git reflog` | Displays HEAD history |
| `git reflog --all` | Inspects reflogs for available references |
| Commit Hash | Identifies a specific commit |
| `git branch rescue` | Creates a recovery branch |
| `git log --oneline` | Verifies commit history |

## Final Thought

Git Reflog is one of the most useful recovery features in Git.

Even when a commit disappears from your normal branch history, its commit object may still exist and be recoverable.

**Remember: Don't panic when you lose a commit. Check your reflog first!**

---

**30 Days of Advanced Git Mastery**

Day 04 Complete!

Code Smarter • Debug Deeper • Master Git
