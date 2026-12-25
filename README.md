# Git Practice

**A scratch repository for trying Git commands on a single text file.**

Start with [hello.txt](hello.txt). Change one line, inspect the diff, and stage the change.

```sh
git status --short
git diff -- hello.txt
git add -- hello.txt
git diff --cached -- hello.txt
```

The first diff shows unstaged edits. The second shows what has been staged for the next commit.

[MIT license](LICENSE)
