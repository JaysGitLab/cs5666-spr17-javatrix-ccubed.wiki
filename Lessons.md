Lessons learned:

- Use `git mv` and `git rm` to move and delete files while preserving git's understanding of their history.
- Don't use the word `master` within the name of a branch. It gets difficult to talk about branches if you do.
- If you move a file, make sure to update the makefile targets that rely on it.