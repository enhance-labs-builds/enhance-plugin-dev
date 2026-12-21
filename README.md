# Enhance for agents

Enhance gives Claude Code, Codex, Cursor and agents run through Conductor a shared visual canvas for product design, feedback and interactive prototypes.

This repository is the **development** channel. Its catalogue name is `enhance-dev` and its exact plugin version is `1.0.39-dev.sha-207f3d34c64c.7edb78b702dc`.

Install **Enhance** from your agent's plugin marketplace for your user account. The plugin starts its pinned MCP runtime. After restarting, ask your agent to sign you in; the agent calls `connection_connect` to open the browser, then checks `connection_status` and a read such as `canvas_find`. You do not need a token, project file, separate CLI install, or terminal setup. If a marketplace listing is not yet available, copy the setup prompt from [Enhance](https://enhance3.karunalabs.ai/docs) and let the host configure its supported user-level MCP connection.

If a legacy development entry shares production credentials, replace it with **Enhance Development / enhance-dev**, whose bundled runtime is `enhance-dev-mcp` and whose store is `~/.config/enhance-development`. The standalone package is `@enhance-eng/enhance-dev`; renaming a production executable does not isolate it. Preserve the working credential and relevant host configuration locally. Preserve and validate any occupied destination first; transfer only a verified development credential into an empty destination, otherwise use ordinary browser sign-in with consent. Disable the old shared-store entry and reload the host before reconnecting production. Verify both actual MCP connections with `connection_status` and an authorized read; `doctor` alone does not prove authentication. Record actual replacement versions and reload results without secrets. Rollback must preserve credentials and unrelated settings and leave the unsafe entry disabled. A new release cannot patch an old cached process. If the repair does not complete, contact Enhance through [Support and recovery](https://enhance3.karunalabs.ai/docs/support) and include the recorded versions and connection results, never credentials.

For a direct catalogue install, Claude Code uses `claude plugin install enhance-dev@enhance-dev --scope user`; Codex uses `codex plugin add enhance-dev@enhance-dev`. Update through the host's own plugin surface, as "Keeping Enhance current" below describes. Uninstall through that same native plugin surface. If cached bytes are missing or corrupt, uninstall and reinstall the same version; browser credentials are owned by the MCP runtime and remain separate.

## Keeping Enhance current

Enhance releases often. Most changes reach you without an update, because the plugin takes its tool list from Enhance's hosted server once you are signed in. Updating still brings the plugin's own fixes, skills and instructions, and when your plugin is out of date the agent tells you the exact command.

- **Claude Code** does not update plugins from this marketplace unless you ask it to. Turn on automatic updates once: run `/plugin`, open **Marketplaces**, select **enhance-dev** and turn on auto-update. To update now, run `claude plugin update enhance-dev@enhance-dev`, then `/reload-plugins`. A team can turn on automatic updates for everyone by setting `autoUpdate` to `true` on the **enhance-dev** entry of `extraKnownMarketplaces` in its shared Claude Code settings.
- **Codex** has no automatic plugin update. Run `codex plugin marketplace upgrade enhance-dev`, then start a new Codex session.
- **Cursor**: update Enhance from Cursor's plugin settings, then restart Cursor.

To compare versions, the helper reads this repository's public catalogue file (`.claude-plugin/marketplace.json`) once per session. It fetches nothing else and never changes its own files; only your agent app installs updates.

For Claude Desktop, download [the extension bundle](https://github.com/enhance-labs-builds/enhance-plugin-dev/releases/download/plugin-v1.0.39-dev.sha-207f3d34c64c.7edb78b702dc/enhance.mcpb) and [its SHA-256 checksum](https://github.com/enhance-labs-builds/enhance-plugin-dev/releases/download/plugin-v1.0.39-dev.sha-207f3d34c64c.7edb78b702dc/enhance.mcpb.sha256) from this exact release. Open the bundle in Claude Desktop and complete the native installation. It includes the same runtime and four workflows. Ask Claude to connect Enhance, complete browser sign-in, and verify a canvas read. Manage updates and removal in Claude's extension settings. The development and stable bundles have separate identities and credentials.

After connecting, try one of these:

- Design a product screen on my Enhance canvas.
- Publish and visually verify this prototype.
- Apply the actionable feedback on my canvas.
- Reconcile this canvas design into my prototype source.

Conductor uses the plugin and MCP support of the Claude Code or Codex agent selected for the workspace. Provider setup, recovery and update instructions are maintained at [https://enhance3.karunalabs.ai/docs](https://enhance3.karunalabs.ai/docs).

## Trust and support

The generated plugin contains provider manifests, five workflow skills, launch configuration, brand assets and a small compiled helper for each supported computer (Apple Silicon and Intel Macs, and Linux on Intel and Arm), so nothing else needs installing. The helper signs you in through your browser, zips and uploads a build folder or image you ask the agent to publish, and forwards other tools to Enhance's hosted server. For a page capture, it uses the installed loader and verifies the script against the plugin's fingerprint. Its source is `apps/plugin-helper` in the Enhance repository. The plugin stores no credential. Enhance authentication happens in the browser and the helper keeps your login in your own user folder.

- [Documentation](https://enhance3.karunalabs.ai/docs)
- [Privacy](https://enhance3.karunalabs.ai/privacy-policy)
- [Terms](https://enhance3.karunalabs.ai/docs/terms)
- [Support](https://enhance3.karunalabs.ai/docs/support)
