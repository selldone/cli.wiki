# Build with AI and Selldone MCP

A coding assistant such as Codex can work on your local [Storefront](https://github.com/selldone/storefront) source and use a [Selldone MCP connection](https://selldone.com/mcp) to inspect the connected shop. The CLI handles the local build and upload. You can also use the [Developer API](https://github.com/selldone/cli/wiki/Layout-Deployment-API) for that upload.

## Choose a checkout example

Open an [official layout](https://selldone.com/custom-layouts) and use **Copy prompt** on its detail page. Start with the parts of the flow that matter for your shop.

| Example | What to explore |
| --- | --- |
| [Walio Market](https://selldone.com/custom-layouts/walio-market) | A numbered checkout for grocery orders |
| [Tario Market](https://selldone.com/custom-layouts/tario-market) | Guest checkout with a map pin, shipping or pickup |
| [Domino Cocoa Patisserie](https://selldone.com/custom-layouts/domino-cocoa-patisserie) | Choosing among pickup, local delivery and shipping |

Describe the information you need at each step. The storefront can change the page order and interactions. Available delivery methods, payment options, eligibility and order totals still depend on your shop configuration and supported APIs.

## Connect the right shop

1. Follow [Selldone MCP setup](https://selldone.com/mcp) for your assistant. Check [Manage AI connections](https://selldone.com/mcp/connections) and verify the shop and permissions.
2. Open the storefront project on your computer. An assistant needs local file and terminal access to build it. [Create a starter](https://github.com/selldone/cli/wiki/Getting-Started) if you do not have one yet.
3. In [Developer → Layouts](https://selldone.com/developer/layouts), check whether your account already has a package. Copy its exact ID for an update. **Build with AI** can also provide a starting prompt.
4. Run `selldone --version`. If the CLI shows 1.0.16 or earlier, update it with `npm install -g selldone-cli@latest`.

## Prompt for a first design

Paste this into your coding assistant and replace the shopping requirements with your own.

```text
Work in my local Selldone Storefront project. Confirm the connected
shop and check whether I already own a private layout. Reuse its
package if it exists. If it does not, propose a unique ID first.

Build a mobile-first checkout. Let customers choose pickup or
delivery before showing address fields. Show only methods available
for this shop. Keep the order summary visible and use the shop's
prices, taxes and payment methods. Preserve the existing cart.

Run a local preview. Test both paths and a missing delivery option.
Show me the changes, the package and the proposed version. Stop
before uploading or changing a live shop.
```

## Prompt for an existing layout

```text
Update my existing package linen-studio-store. Check the current
versions and choose a new unused version. Keep the package ID.
Run build-production and verify dist/app/shop.js, styles and chunks.

Show me the result and ask before running selldone deploy. I will
complete browser sign-in and confirm the version in the terminal.
After the upload, check readiness and the shop's current selection
through MCP if available. Leave live assignments unchanged.
```

## What each tool can do

| Task | Where it happens |
| --- | --- |
| Edit Vue files, build and test | Coding assistant with access to the project, or your terminal |
| Check package details and releases | Developer dashboard or an MCP connection with matching permissions |
| Register layout metadata | The dashboard or a permitted connection exposing `selldone_developer_layout_metadata` |
| Send the actual ZIP | `selldone deploy` or the Developer API |
| Select a ready version | Shop dashboard or an authorized shop connection with the matching action |

A metadata update alone does not upload a ZIP. If your assistant lacks a tool or access, use the dashboard for that step. Keep passwords, verification codes and API tokens out of prompts and source files.

[Build a custom layout with AI](https://selldone.com/genesis) · [Illustrated guide](https://selldone.com/help/220-build-and-deploy-a-private-custom-layout) · [Preview a ready version](https://github.com/selldone/cli/wiki/Preview-and-Rollback)
