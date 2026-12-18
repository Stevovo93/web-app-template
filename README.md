# Web App Template

My starting point for every new web app. It comes with **CI/CD already set up**:
every push is checked for mistakes, and the site is only published if the check passes.

## New project checklist

1. On this repo's GitHub page, click **Use this template → Create a new repository**.
2. Give the new repo a name, set it to **Public**, and click **Create**.
3. In the NEW repo: **Settings → Pages → Source → GitHub Actions** (settings are not copied from the template, so do this every time).
4. Open the new repo in VS Code and change the title in index.html.
5. Commit and sync, then check the **Actions** tab: **check → deploy** should both go green.
6. The app is live at https://stevovo93.github.io/REPO-NAME/

## Words to remember

- **Workflow**: the whole ci.yml file
- **Job**: a group of steps (check, deploy)
- **Step**: one task inside a job
- **Action**: a ready-made step, used with `uses:`
- **Runner**: the computer GitHub lends us to run the jobs
