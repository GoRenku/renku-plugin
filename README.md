# Renku plugin

> **Generated. Do not edit.** The Renku Skills release makes this repository from
> [GoRenku/studio-skills](https://github.com/GoRenku/studio-skills)
> v0.6.0 (commit `8c466644c628ca445ce16ef5d81c676f49b08323`). Every release replaces its contents,
> and GitHub refuses changes from anything but the release. Make skill changes in
> GoRenku/studio-skills.

Renku's filmmaking skills for Claude and Codex. One plugin works with Renku on
your computer, with Renku Cloud at https://app.gorenku.com, or with both: the
agent works wherever the film you pick lives. Renku Cloud is invite only: sign
in with the email address your invitation was sent to.

## Install

**Renku on your computer:** install Renku from https://gorenku.com. Its setup
adds this plugin to Claude and Codex for you. To add Renku Cloud later, run
`renku cloud sign-in`.

**Claude:** on the Plugins page of claude.ai or the Claude desktop app, select
**Add** → **Add marketplace** and enter `GoRenku/renku-plugin`. Then
search `renku`, open **Renku**, and select **Add**. For Renku Cloud, open its
**Connectors** tab, select **Connect** for `renku-cloud` and sign in. Start a
new session.

**ChatGPT (Codex):** use the ChatGPT desktop app; ChatGPT on the web can't add
a marketplace. Settings → Manage plugins, skills, and MCPs → Add → Add a
marketplace, with Source `GoRenku/renku-plugin` and the Git ref left
empty. Install Renku and sign in to Renku Cloud when the app asks. Start a new
chat.

**Terminal** (the last line of each is for Renku Cloud):

```bash
claude plugin marketplace add GoRenku/renku-plugin
claude plugin install renku@renku
claude mcp login plugin:renku:renku-cloud
```

```bash
codex plugin marketplace add GoRenku/renku-plugin
codex plugin add renku@renku
codex mcp login renku-cloud
```

## Update

With Renku on your computer, run `renku update skills`. Otherwise your app
keeps its own copy of this repository and shows a new version after it
refreshes that copy. Your agent tells you when a newer version is out, and says
so plainly when Renku Cloud needs a newer one to work correctly.

**Claude:** on the Plugins page, **Add** → **Manage marketplaces** → **⋯** on
`renku-plugin` → **Check for updates**. The desktop app can take up to about
an hour and a half to download it; then start a new session.

**ChatGPT (Codex):** Codex looks for a new version when it starts, and the
ChatGPT app keeps it running while the app is open, often for days. Quit the
ChatGPT app completely (closing its window isn't enough) and open it again,
then start a new chat. With `codex` in your terminal,
`codex plugin marketplace upgrade renku` does the same.

More: https://gorenku.com/renku-plugins/
