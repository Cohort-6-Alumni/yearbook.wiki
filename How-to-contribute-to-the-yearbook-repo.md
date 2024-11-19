# Welcome to the Yearbook Repo!
Follow these guidelines to contribute effectively and ensure smooth collaboration with the team 😎 .

## 💻 Step 1: Clone the Repository
To start, you need to clone the repository to your local machine. You can do this using either `SSH` or `HTTPS`.
Navigate to the parent folder that you want to clone the repo into on the command line.

Using SSH:
```bash
git clone git@github.com:Cohort-6-Alumni/yearbook.git
```
Using HTTPS:
```bash
git clone https://github.com/Cohort-6-Alumni/yearbook.git
```

## 🌴 Step 2: Create a Branch
Always, always, always create a new branch for your work. This keeps the main branch clean and allows for better collaboration.

1. Navigate to the project directory:
```bash
cd yearbook
```
2. Create and switch to a new branch:
```bash
git checkout -b your-feature-branch
```
Replace `your-feature-branch` with a descriptive name for your work, e.g. `add-photo-gallery` or `fix-header-styles`.

## ✏️ Step 3: Make Your Changes
Make the necessary changes to the codebase on your branch. Once you're done, it's time to stage, commit and push your changes.

1. Stage your changes:
```bash
git add .
```

2. Commit your changes:
```bash
git commit -m "Descriptive message about your changes"
```
Alternatively, you can add additional messages if you want to add more descriptive information about changes made.
```bash
git commit -m "Descriptive message about your changes" -m "Additional information for more context about the changes you made that might be too long to add to the 72-character limit commit message"
```
Consider using keywords in the commit message to automatically makes reference/close a specific issue/pull request.
```bash
git commit -m "Descriptive message about your changes" -m "Refs #2"
```

More information about keywords such as `Refs`, `Fixes`, `Closes`, etc. in pull requests or issues can be found [here](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/using-keywords-in-issues-and-pull-requests) and [here](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue).

## 🚀 Step 4: Push Your Changes
Push your branch to the remote repository:
```bash
git push origin your-feature-branch
```

## 🔀 Step 5: Open a Pull Request (PR)
1. Go to the Yearbook Repository on GitHub.
1. Click on the `Pull Requests` tab.
1. Click `New Pull Request`.
1. Select your branch and compare it with the main branch.
1. Add a title and a description explaining your changes (PR Template coming soon...).
1. Submit the pull request.

## 🚢 Step 7: Review and Approval
⚠️ Your pull request requires approval from **_at least one_** other team member before it can be merged!

Notify the team by tagging **@Contributers** in the PR comments. You may also assign individual reviewers on the right hand side bar. Address any feedback or requested changes. Once approved, ship it and merge it into the main branch!

**\* 📝 Additional Notes**  
Ensure your branch is always up to date with main by pulling changes regularly:
```bash
git checkout main
```
```bash
git pull origin main
```

### Happy coding and thank you for contributing! 🎉