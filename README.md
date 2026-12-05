# merendamattia/devops-automation-hub

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Latest Release](https://img.shields.io/github/v/release/merendamattia/devops-automation-hub?label=release)](https://github.com/merendamattia/devops-automation-hub/releases)
[![Actions Status](https://github.com/merendamattia/devops-automation-hub/actions/workflows/check-docker-image.yaml/badge.svg)](https://github.com/merendamattia/devops-automation-hub/actions)
[![Actions Status](https://github.com/merendamattia/devops-automation-hub/actions/workflows/check-latex-document.yaml/badge.svg)](https://github.com/merendamattia/devops-automation-hub/actions)
[![Actions Status](https://github.com/merendamattia/devops-automation-hub/actions/workflows/conventional-commits-check.yaml/badge.svg)](https://github.com/merendamattia/devops-automation-hub/actions)
[![Actions Status](https://github.com/merendamattia/devops-automation-hub/actions/workflows/semantic-release.yaml/badge.svg)](https://github.com/merendamattia/devops-automation-hub/actions)
[![Actions Status](https://github.com/merendamattia/devops-automation-hub/actions/workflows/docker-release.yaml/badge.svg)](https://github.com/merendamattia/devops-automation-hub/actions)
[![Actions Status](https://github.com/merendamattia/devops-automation-hub/actions/workflows/telegram-message.yaml/badge.svg)](https://github.com/merendamattia/devops-automation-hub/actions)

A customizable GitHub Actions setup to streamline and automate development workflows.

Full environment setup:
```bash
pip install -r requirements.txt
```

## Actions supported
1. Git Conventional Commits check using [pre-commit](https://pre-commit.com/).
2. [Git Semantic Release](https://dev.to/sahanonp/how-to-setup-semantic-release-with-github-actions-31f3) using [action-for-semantic-release](https://github.com/marketplace/actions/action-for-semantic-release).
3. Auto Assign Pull Request: assigns PRs to `main` to the repository owner and requests their review, natively via the GitHub REST API (`gh`).
4. Check Docker Image building.
5. Check LaTeX document building by [xu-cheng/latex-action](https://github.com/xu-cheng/latex-action/tree/v3/).
6. Build and push docker image to Docker Hub.
7. Telegram notifications for push events using [appleboy/telegram-action](https://github.com/appleboy/telegram-action).

## Conventional Commits Hooks setup

This project follows the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification. Please install the Git commit hooks before making commits:

```bash
pre-commit install
pre-commit install --hook-type commit-msg
```

## Auto Assign Pull Request setup

Follow these two steps to enable automatic assignment and allow Actions to create and approve pull requests.

1) Create a new ruleset in your repository: `Settings > Rules > Rulesets` and import the JSON below (do not modify the JSON). To make the file easier to read, the JSON is collapsed by default — click to expand:

<details>
<summary>Show JSON ruleset (click to expand)</summary>

```json
{
  "id": 5813723,
  "name": "Protect Main",
  "target": "branch",
  "source_type": "Repository",
  "source": "merendamattia/devops-automation-hub",
  "enforcement": "active",
  "conditions": {
    "ref_name": {
      "exclude": [],
      "include": [
        "~DEFAULT_BRANCH"
      ]
    }
  },
  "rules": [
    {
      "type": "deletion"
    },
    {
      "type": "non_fast_forward"
    },
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 1,
        "dismiss_stale_reviews_on_push": false,
        "require_code_owner_review": true,
        "require_last_push_approval": false,
        "required_review_thread_resolution": true,
        "automatic_copilot_code_review_enabled": true,
        "allowed_merge_methods": [
          "merge",
          "rebase"
        ]
      }
    },
    {
      "type": "copilot_code_review",
      "parameters": {
        "review_on_push": true,
        "review_draft_pull_requests": false
      }
    }
  ],
  "bypass_actors": [
    {
      "actor_id": 5,
      "actor_type": "RepositoryRole",
      "bypass_mode": "always"
    }
  ]
}
```

</details>

2) Grant workflows permission to create and approve PRs: go to `Settings > Actions > General > Workflow permissions`, set *"Read and write permissions"*, and enable *"Allow GitHub Actions to create and approve pull requests"*.

## Semantic Release setup
To authenticate Semantic Release, create a personal access token (PAT) and save it as the `GH_TOKEN` repository secret.

1. In GitHub, open your account settings and go to `Settings > Developer settings > Personal access tokens`.
2. Create a **fine-grained personal access token** (recommended):
   - Select the repository owner.
   - Under **Repository access**, select **Only select repositories** and choose the repository that will run Semantic Release.
   - Under **Repository permissions**, grant these permissions:
     - `Contents`: **Read and write**
     - `Issues`: **Read and write**
     - `Pull requests`: **Read and write**
   - Generate the token and copy it immediately. GitHub displays the token only once.
3. If you prefer a **classic personal access token**, select the minimum semantic-release GitHub plugin scope for the repository visibility: `public_repo` for a public repository or `repo` for a private repository.
4. In the target repository, go to `Settings > Secrets and variables > Actions > New repository secret`.
5. Enter `GH_TOKEN` as the secret name, paste the generated token as the value, and save it.

Never commit or paste the token into repository files, logs, examples, or workflow YAML. If a release reports `Resource not accessible by integration`, verify that the token is stored under the exact `GH_TOKEN` name, is limited to the correct repository, and has the permissions or scope listed above.

For more information, see GitHub's [personal access token documentation](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens), the [fine-grained PAT permissions reference](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens), and the `@semantic-release/github` [authentication documentation](https://github.com/semantic-release/github#github-authentication).

## Docker Release setup
To auto-build and push the Docker image after Semantic Release, add repository secrets:
- `DOCKERHUB_USERNAME`: your docker username;
- `DOCKERHUB_TOKEN`: your personal access token (PAT);
- `DOCKERHUB_REPO`: the Docker Hub repository (format: username/repo).

## Telegram Notifications setup
To receive Telegram notifications on push events, add repository secrets:
- `TELEGRAM_TOKEN`: your Telegram bot token (create a bot with [@BotFather](https://t.me/BotFather)).
- `TELEGRAM_TO`: your Telegram chat ID.

### Getting your Telegram chat ID

1. Send a message to your bot (or to a group where the bot is added).
2. Run this command (replace `<your-bot-token>` with your actual token):
   ```bash
   curl https://api.telegram.org/bot\<your-bot-token>/getUpdates
   ```
3. Look for the `"id"` field under `"chat"` in the JSON response. This is your chat ID (e.g., `"id": 65382999`)
4. Add this ID as the `TELEGRAM_TO` secret in your repository.

The workflow sends formatted notifications with author, repository, branch, and commit message details.


## Contributors
<a href="https://github.com/merendamattia/devops-automation-hub/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=merendamattia/devops-automation-hub" />
</a>
