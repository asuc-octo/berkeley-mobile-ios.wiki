### Pull Requests
Once you've written some 🔥 code, you'll want it pushed (duh)

1. Divide pull requests into small tasks
    - other people need to read your code and approve it, so lessen the burden!
2. Push to your fork's relevant branch 
3. Submit a pull request into the this main repo's relevant branch
    - please include a **Markdown formatted** description of what you've changed
    - assign reviewers for approval

### Review and Approval
As a reviewer, you have a responsibility to thoroughly check pull requests.  
Preventing is easier than tracking down bugs and fixing.

1. Fetch the pull request
    - actually run the code locally
    - this [useful guide](https://github.com/TeamPorcupine/ProjectPorcupine/wiki/How-to-Test-a-Pull-Request) has some `git aliases` to make this process easier (included below)
2. Read through every line of code
    - does it follow the style guide?
    - do class and variable names make sense?

---

### Useful Aliases

Here are some git aliases you may find useful. Thanks to [this guide](https://github.com/TeamPorcupine/ProjectPorcupine/wiki/How-to-Test-a-Pull-Request) by Project Porcupine!  
You can just copy paste these into the terminal.

#### pr
Use `git pr <pr#>` (e.g. `git pr 100`) to create a local branch named `pr/#` and test it.
```bash
git config --global --add alias.pr '!f() { git fetch -fu ${2:-upstream} refs/pull/$1/head:pr/$1 && git checkout pr/$1; }; f'
```

#### pr-clean
Use `git pr-clean` to wipe all `pr/#` branches and checkout to `master`.
```bash
git config --global --add alias.pr-clean '!git checkout master ; git for-each-ref refs/heads/pr/* --format="%(refname)" | while read ref ; do branch=${ref#refs/heads/} ; git branch -D $branch ; done'
```