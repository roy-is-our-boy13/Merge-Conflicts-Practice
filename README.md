# Git Merge Conflict Practice – `mergePage.html`

## Objective

Practice creating a Git merge conflict by changing the same line in the same HTML file on two separate branches, merging one branch into the other, and resolving the conflict using Cursor's Merge Editor.

The file used for this exercise is:

`mergePage.html`

The line being changed is the HTML `<title>` element.

---

## 1. Start on the Develop Branch

Open the terminal in Cursor and run:

```bash
git checkout develop
git pull origin develop
```

Create the first branch:

```bash
git checkout -b feature/merge-title-green
```

## 2. Make the First Change (Branch A)

Open `mergePage.html`.

Find the following line:

```html
<title>Fieldnotes — Ideas for a more inspired day</title>
```

Replace it with:

```html
<title>Fieldnotes — A Greener Way to Live</title>
```

Save the file and commit the change:

```bash
git add mergePage.html
git commit -m "Update page title to greener theme"
git push -u origin feature/merge-title-green
```

Branch A is now complete.

---

## 3. Create the Second Branch (Branch B)

Return to the develop branch:

```bash
git checkout develop
```

Create the second branch:

```bash
git checkout -b feature/merge-title-inspired
```

Open `mergePage.html` again.

Find the original title line:

```html
<title>Fieldnotes — Ideas for a more inspired day</title>
```

Replace it with:

```html
<title>Fieldnotes — Inspiration for Every Day</title>
```

Save and commit the change:

```bash
git add mergePage.html
git commit -m "Update page title with inspiration theme"
git push -u origin feature/merge-title-inspired
```

Branch B is now complete.

**Important:** Both branches must start from the same original version of `develop`. Do not merge Branch A into develop before creating Branch B.

---

## 4. Merge Branch A into Branch B

Make sure you are on Branch B:

```bash
git checkout feature/merge-title-inspired
```

Merge Branch A into Branch B:

```bash
git merge feature/merge-title-green
```

Git should report a merge conflict in:

`mergePage.html`

This is expected because both branches modified the same line differently.

---

## 5. Open the Merge Conflict in Cursor

1. Open the Source Control panel in Cursor.
2. Find `mergePage.html` under Merge Changes.
3. Click the file.
4. Select **Open in Merge Editor** if prompted.
5. Review the Current and Incoming changes.

### Screenshots

The conflict in the editor:

![Conflict markers in mergePage.html](<Screenshot 2026-12-03 at 4.51.49 PM.png>)

The same conflict in Cursor's Merge Editor:

![Current and incoming title changes in the Merge Editor](<Screenshot 2026-12-03 at 4.52.06 PM.png>)

### Understanding Git Conflict Markers

The conflict will look similar to this:

```text
<<<<<<< HEAD
<title>Fieldnotes — Inspiration for Every Day</title>
=======
<title>Fieldnotes — A Greener Way to Live</title>
>>>>>>> feature/merge-title-green
```

| Conflict Marker | Explanation |
|---|---|
| `<<<<<<< HEAD` | Marks the beginning of the current branch's version (Branch B). |
| `=======` | Separates the current version from the incoming version. |
| `>>>>>>> feature/merge-title-green` | Marks the end of the incoming branch's version (Branch A). |

These markers are temporary Git conflict markers. They must not remain in the final HTML file.

---

## 6. Resolve the Conflict in Cursor

For this exercise, combine both title changes into one final version.

### Final HTML

```html
<title>Fieldnotes — Inspiration for a Greener Way to Live</title>
```

In Cursor's Merge Editor:

1. Review both versions.
2. Understand what each branch changed.
3. Edit the result to combine both changes.
4. Save `mergePage.html`.
5. Confirm that all conflict markers have been removed.

The final file should contain only one `<title>` element.

---

## 7. Commit the Merge Resolution

After resolving the conflict, run:

```bash
git add mergePage.html
git commit -m "Resolve merge conflict in page title"
```

Push the updated branch:

```bash
git push origin feature/merge-title-inspired
```

---

## 8. Verify the Final Result

Check the Git status:

```bash
git status
```

Expected result:

```text
nothing to commit, working tree clean
```

Verify the HTML title:

```bash
grep "<title>" mergePage.html
```

Expected output:

```html
<title>Fieldnotes — Inspiration for a Greener Way to Live</title>
```

---

## 9. Explanation of the Merge Conflict

### What happened?

I created two separate Git branches from the develop branch. Both branches modified the same line in the same HTML file, `mergePage.html`.

### Why did Git report a conflict?

Git could not automatically determine which title should be kept because both branches changed the same original line differently.

### What do the conflict markers mean?

- `<<<<<<< HEAD` identifies the current branch's version (Branch B).
- `=======` separates the current and incoming versions.
- `>>>>>>> feature/merge-title-green` identifies the end of the incoming branch's version (Branch A).

### Why did I choose the final version?

I combined both changes into one title:

`Fieldnotes — Inspiration for a Greener Way to Live`

This preserved the inspiration theme from Branch B and the greener theme from Branch A.

### What did I learn?

I learned how to:

- Create two separate Git branches.
- Modify the same line in the same file on different branches.
- Commit and push changes to GitHub.
- Merge one branch into another.
- Identify and understand Git conflict markers.
- Use Cursor's Merge Editor to resolve conflicts.
- Combine competing changes into one final version.
- Commit and push a resolved merge conflict.
- Verify that the working tree is clean.

---

## 10. Complete Git Command Reference

All commands in the order they should be executed:

```bash
# Start from develop
git checkout develop
git pull origin develop

# Create Branch A
git checkout -b feature/merge-title-green

# Make the first change in mergePage.html
git add mergePage.html
git commit -m "Update page title to greener theme"
git push -u origin feature/merge-title-green

# Return to develop and create Branch B
git checkout develop
git checkout -b feature/merge-title-inspired

# Make the second change in mergePage.html
git add mergePage.html
git commit -m "Update page title with inspiration theme"
git push -u origin feature/merge-title-inspired

# Merge Branch A into Branch B
git checkout feature/merge-title-inspired
git merge feature/merge-title-green

# Resolve the conflict in Cursor's Merge Editor
# Save the resolved file

# Commit and push the resolution
git add mergePage.html
git commit -m "Resolve merge conflict in page title"
git push origin feature/merge-title-inspired

# Verify the result
git status
grep "<title>" mergePage.html
```

---

## Final Result

**Destination branch:** `feature/merge-title-inspired`

**Merged branch:** `feature/merge-title-green`

**File modified:** `mergePage.html`

**Final title:**

```html
<title>Fieldnotes — Inspiration for a Greener Way to Live</title>
```

**Exercise completed:** Successfully created, identified, and resolved a Git merge conflict using Cursor's Merge Editor.