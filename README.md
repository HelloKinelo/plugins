# Kinelo

Kinelo gives your AI assistant your organization's context: its meetings, documents, tickets and conversations, and the AI Coworkers who work alongside your team.

This plugin connects Claude, ChatGPT and Codex to Kinelo. Each person signs in with their own Kinelo account.

**Not on Kinelo yet?** [Talk to us at kinelo.com](https://www.kinelo.com).

## Install

- **Claude Code:** `claude plugin marketplace add HelloKinelo/plugins`, then `claude plugin install kinelo@kinelo`
- **Codex:** `codex plugin marketplace add HelloKinelo/plugins`, then `codex plugin add kinelo@kinelo`, then `codex mcp login kinelo`
- **Claude, for yourself:** on claude.ai, open Customize → Plugins → Add → Add marketplace, enter `HelloKinelo/plugins`, then add Kinelo. Connect it with your Kinelo account. Select **Check for updates** on the marketplace to get a new version. In a Team or Enterprise organization, an Owner first lets members add plugins and adds the Kinelo connector (`https://platform.kinelo.com/mcp`) in Organization settings → Connectors.
- **Claude organizations (Team, Enterprise):** Claude syncs only private or internal repositories into an organization, so keep a private copy that follows Kinelo's releases: see [Keep a Claude organization in sync](#keep-a-claude-organization-in-sync). Without GitHub, an Owner uploads [kinelo.zip](https://github.com/HelloKinelo/plugins/releases/latest/download/kinelo.zip) in Organization settings → Plugins & skills, and uploads each later release with **Upload new version** on the plugin. Either way, the Owner adds the Kinelo connector (`https://platform.kinelo.com/mcp`) in Organization settings → Connectors, so members can connect it.
- **ChatGPT workspaces:** an admin opens Plugins → Add → Import marketplace in the admin console and enters `https://github.com/HelloKinelo/plugins` as **Source**, with **Path** and **Branch** empty, then connects a GitHub account when asked; syncing keeps using that admin's GitHub connection. ChatGPT syncs it daily, and **Sync now** on the marketplace gets a new version straight away. A workspace that already uploaded Kinelo deletes that plugin first, because the import won't replace a plugin from another source, then sets the imported plugin's installation policy again. ChatGPT marks Kinelo **Desktop app only**, so members use it in the ChatGPT desktop app.

## Keep a Claude organization in sync

1. Make a **private** (or internal) copy that keeps this repository's history, so later releases merge into it. Create an empty private repository in your GitHub organization, then run:

   ```sh
   git clone --bare https://github.com/HelloKinelo/plugins.git kinelo-copy
   git -C kinelo-copy push --mirror https://github.com/YOUR-ORG/YOUR-COPY.git
   ```

2. Add this workflow to the copy's default branch as `.github/workflows/sync-kinelo.yml`. Every day it merges Kinelo's latest release and pushes it; **Run workflow** syncs straight away. If your own edits conflict with a release, the run fails and pushes nothing. GitHub emails a failed scheduled run to whoever last changed the workflow's schedule.

   ```yaml
   name: Sync Kinelo plugin
   on:
     schedule:
       - cron: "23 7 * * *"
     workflow_dispatch:
   permissions:
     contents: write
   concurrency: sync-kinelo
   jobs:
     sync:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
           with:
             fetch-depth: 0
         - name: Merge Kinelo's latest release
           env:
             GH_TOKEN: ${{ github.token }}
             UPSTREAM: HelloKinelo/plugins
           run: |
             set -euo pipefail
             tag="$(gh release view --repo "$UPSTREAM" --json tagName --jq .tagName)"
             [[ "$tag" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]] || { echo "Unexpected release tag: $tag" >&2; exit 1; }
             git fetch --no-tags "https://github.com/$UPSTREAM.git" "refs/tags/$tag"
             if git merge-base --is-ancestor FETCH_HEAD HEAD; then
               echo "Already has Kinelo $tag"
               exit 0
             fi
             git config user.name "github-actions[bot]"
             git config user.email "41898283+github-actions[bot]@users.noreply.github.com"
             git merge --no-edit -m "Sync Kinelo $tag" FETCH_HEAD
             git push origin "HEAD:refs/heads/$GITHUB_REF_NAME"
   ```

   The copy needs GitHub Actions turned on, your Actions policy allowing `actions/checkout`, and its default branch accepting pushes from GitHub Actions: a rule that requires pull requests blocks the sync unless GitHub Actions may bypass it.

3. In claude.ai, an Owner opens Organization settings → Plugins & skills → Add → Sync from GitHub, picks the copy (installing the Claude GitHub App on it if asked) and keeps **Sync automatically** on, so Claude syncs each push. If the marketplace shows **No webhook yet**, select **Configure webhook**, then **Enable webhook**.
4. The Owner adds the Kinelo connector (`https://platform.kinelo.com/mcp`) in Organization settings → Connectors and sets the plugin's availability.
5. After Kinelo's next release, check that the plugin's version and the marketplace's **Last synced** changed in Organization settings.

[Privacy](https://www.kinelo.com/privacy) · [Terms](https://www.kinelo.com/terms)
