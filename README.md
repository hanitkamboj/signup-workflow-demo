# GitHub Actions Project

This repository contains a GitHub Actions workflow that runs on manual dispatch.

## Files
- `.github/workflows/signup.yml` – the workflow definition.
- `README.md` – this file.

## Usage
1. Initialize a Git repository in this folder.
2. Add these files, commit, and push to GitHub.
3. In the GitHub UI, go to **Actions**, select the workflow, and click **Run workflow**.

The workflow installs `curl` and performs a signup request as defined in the YAML.
