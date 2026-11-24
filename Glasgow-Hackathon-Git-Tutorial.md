# Git tutorial for the hackathon workflow

← back to the [[Glasgow Hackathon FAQ|Glasgow-Hackathon-FAQ]]

This page walks you through the three things you will do during the hackathon:

1. [Pitch an idea as an issue in the GitHub project](#1-pitch-an-idea-as-an-issue)
2. [Add your group's work as a folder, via a pull request](#2-add-a-project-folder-via-a-pull-request)
3. [Alternatively: link your own repository as a git submodule, via a pull request](#3-alternative-add-your-own-repository-as-a-submodule)

Every change to the main repository goes through a **pull request (PR)**. Nobody pushes directly to `main`.

Each step is shown two ways: on the **command line** (`git` + the GitHub CLI `gh`) and in the **GitHub web interface**. Pick whichever you prefer.

---

## 0. One-time setup

### Command line

Install [git](https://git-scm.com/downloads) and the [GitHub CLI](https://cli.github.com/), then:

```bash
git config --global user.name  "Your Name"
git config --global user.email "you@example.org"   # the email of your GitHub account

gh auth login            # choose GitHub.com → HTTPS → login with a web browser
```

Get a copy of the repository:

```bash
# if you were added as a collaborator (you have write access):
gh repo clone juliandehne/rse_learning_environment

# if you do NOT have write access: fork it and clone your fork
gh repo fork juliandehne/rse_learning_environment --clone

cd rse_learning_environment
```

### Web interface

Nothing to install. Log in at <https://github.com>. If you do not have write access, click **Fork** on the [repository page](https://github.com/juliandehne/rse_learning_environment) first; GitHub then offers to open PRs from your fork automatically.

---

## 1. Pitch an idea as an issue

An artefact pitch is a GitHub issue that is also added to the hackathon project board. See the FAQ for what a good pitch contains (named leader, one sentence, shape of the outcome).

### Web interface

1. Open the [Issues tab](https://github.com/juliandehne/rse_learning_environment/issues) → **New issue**.
2. Title: a short name for your artefact. Body, for example:

   ```markdown
   **Leader:** @your-github-handle
   **Idea:** One sentence describing the artefact.
   **Outcome shape:** requirements document | UML model | software artefact | ...
   ```

3. In the right sidebar under **Projects**, select the hackathon project.
4. **Submit new issue**. Note the issue number (e.g. `#7`); you will reference it in your PR.

### Command line

```bash
gh issue create \
  --repo juliandehne/rse_learning_environment \
  --title "My artefact idea" \
  --body  "**Leader:** @your-github-handle
**Idea:** One sentence describing the artefact.
**Outcome shape:** software artefact" \
  --project "<name of the hackathon project>"
```

`--project` needs the project scope; if `gh` complains, run `gh auth refresh -s project` once.

---

## 2. Add a project folder via a pull request

Your group's work lives in `modules/<your-project-name>/`.

### Command line

```bash
git switch main
git pull                                   # start from the latest main

git switch -c my-project                   # 1. create a branch for your work

mkdir -p modules/my-project                # 2. create your folder
echo "# My project" > modules/my-project/README.md

git add modules/my-project                 # 3. stage ...
git commit -m "Add my-project module (closes #7)"   # ... and commit

git push -u origin my-project              # 4. push the branch to GitHub

gh pr create --fill --base main            # 5. open the pull request
```

Notes:

- Git does not track empty folders. Put at least one file (e.g. a `README.md`) in it.
- Writing `closes #7` in the commit message or PR description links the PR to your pitch issue and closes the issue when the PR is merged.
- To keep working: edit files, then `git add`, `git commit`, `git push` again. New commits on the same branch appear in the open PR automatically.
- If you work from a fork, `gh pr create` opens the PR against the original repository for you.

### Web interface

1. On the repository page, click **Add file → Create new file**.
2. Type `modules/my-project/README.md` as the file name. Typing `/` creates the folders.
3. Write some content, then at the bottom choose **Create a new branch for this commit and start a pull request**, name the branch (e.g. `my-project`), and click **Propose new file**.
4. On the next screen, write a description (`closes #7`) and click **Create pull request**.

To upload existing files instead: **Add file → Upload files**, and drag your files in. Folder paths are kept.

---

## 3. Alternative: add your own repository as a submodule

If your group prefers to work in its own repository, you link that repository into `modules/` as a **git submodule**. The main repository then stores only a pointer to a specific commit of your repo.

This only works on the command line.

```bash
git switch main
git pull
git switch -c my-project-submodule

# use the HTTPS url so that everybody can clone it without SSH keys
git submodule add https://github.com/<your-account>/<your-repo>.git modules/my-project

git commit -m "Add my-project as submodule (closes #7)"   # commits .gitmodules + the pointer
git push -u origin my-project-submodule
gh pr create --fill --base main
```

Working with submodules later:

```bash
# clone the main repository including all submodules
git clone --recurse-submodules https://github.com/juliandehne/rse_learning_environment.git

# already cloned without them?
git submodule update --init --recursive

# point the main repo to the newest commit of your repo (needs a new PR)
git switch -c update-my-project
git submodule update --remote modules/my-project
git commit -am "Update my-project submodule"
git push -u origin update-my-project
gh pr create --fill --base main
```

Remember: commits you make in your own repository do **not** show up in the main repository until somebody updates the submodule pointer as shown above.

---

## 4. Reviewing and merging a pull request

- See open PRs: `gh pr list`, or the **Pull requests** tab.
- Check out somebody's PR locally to try it: `gh pr checkout <number>`.
- Comment or approve: `gh pr review <number> --approve`, or **Files changed → Review changes** on the web.
- After your PR is merged, clean up:

  ```bash
  git switch main
  git pull
  git branch -d my-project
  ```

---

## Cheat sheet

| What                          | Command                                      |
|-------------------------------|----------------------------------------------|
| What changed?                 | `git status`                                 |
| See the diff                  | `git diff`                                   |
| New branch                    | `git switch -c <branch>`                     |
| Stage + commit                | `git add <files>` then `git commit -m "..."` |
| Push a new branch             | `git push -u origin <branch>`                |
| Get the latest `main`         | `git switch main && git pull`                |
| Open a pull request           | `gh pr create --fill`                        |
| Create an issue               | `gh issue create`                            |
| History                       | `git log --oneline --graph`                  |

**Merge conflict?** Run `git pull origin main` on your branch, open the files Git lists, keep the right lines, remove the `<<<<<<<`, `=======`, `>>>>>>>` markers, then `git add` and `git commit`. If you are stuck, ask in the [discussions tab](https://github.com/juliandehne/rse_learning_environment/discussions) or in the Zoom chat.
