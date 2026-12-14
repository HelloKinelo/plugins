# Kinelo

Kinelo gives your AI assistant your organization's context: its meetings, documents, tickets and conversations, and the AI Coworkers who work alongside your team.

This plugin connects Claude, ChatGPT and Codex to Kinelo. Each person signs in with their own Kinelo account.

**Not on Kinelo yet?** [Talk to us at kinelo.com](https://www.kinelo.com).

## Install

- **Claude Code:** `claude plugin marketplace add HelloKinelo/plugins`, then `claude plugin install kinelo@kinelo`
- **Codex:** `codex plugin marketplace add HelloKinelo/plugins`, then `codex plugin add kinelo@kinelo`, then `codex mcp login kinelo`
- **Claude, for yourself:** on claude.ai, open Customize → Plugins → Add → Add marketplace, enter `HelloKinelo/plugins`, then add Kinelo. Connect it with your Kinelo account. Select **Check for updates** on the marketplace to get a new version. In a Team or Enterprise organization, an Owner first lets members add plugins and adds the Kinelo connector (`https://platform.kinelo.com/mcp`) in Organization settings → Connectors.
- **Claude organizations (Team, Enterprise):** Claude syncs only private or internal repositories into an organization, so an Owner uploads [kinelo.zip](https://github.com/HelloKinelo/plugins/releases/latest/download/kinelo.zip) in Organization settings → Plugins & skills, and uploads each later release with **Upload new version** on the plugin. The Owner also adds the Kinelo connector (`https://platform.kinelo.com/mcp`) in Organization settings → Connectors, so members can connect it.
- **ChatGPT workspaces:** an admin opens Plugins → Add → Import marketplace in the admin console and enters `https://github.com/HelloKinelo/plugins` as **Source**, with **Path** and **Branch** empty, then connects a GitHub account when asked; syncing keeps using that admin's GitHub connection. ChatGPT syncs it daily, and **Sync now** on the marketplace gets a new version straight away. A workspace that already uploaded Kinelo deletes that plugin first, because the import won't replace a plugin from another source, then sets the imported plugin's installation policy again. ChatGPT marks Kinelo **Desktop app only**, so members use it in the ChatGPT desktop app.

[Privacy](https://www.kinelo.com/privacy) · [Terms](https://www.kinelo.com/terms)
