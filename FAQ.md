# FAQ and troubleshooting

Start with the message above the error. **Check layout** covers account and version issues, **Build storefront** runs your project, **Package files** inspects its output, and **Upload to Selldone** sends the archive.

## My first layout asks for Premium

One private package is free per account by default. Update the CLI first. Version 1.0.17 fixed an incorrect Premium prompt in older releases.

```sh
npm install -g selldone-cli@latest
selldone --version
npm ls -g selldone-cli --depth=0
```

Run these in the same terminal you use to deploy. Open [Developer → Layouts](https://selldone.com/developer/layouts) under the account shown during deployment.

- **No layouts yet.** Confirm the account has room for a new package. If the current CLI still refuses it, note the exact error and CLI version for support.
- **1 of 1 used.** Copy the existing package ID to `manifest.json` and choose a new version. You can apply that package across multiple shops. Another package needs more capacity. [Compare your subscription options](https://selldone.com/shuttle/wallet/subscriptions).
- **An unexpected package.** Verify the account before changing any files. [Switch accounts](https://github.com/selldone/cli/wiki/Authentication) if needed.

## The command is missing or still shows the old version

Restart the terminal after installation. Check which executable it finds.

| Terminal | Check |
| --- | --- |
| Bash or zsh | `type -a selldone` |
| PowerShell | `Get-Command selldone -All` |

Check `npm prefix -g` and confirm the executable directory for that Node installation is on your `PATH`. On Windows, try `selldone.cmd --version`. If a coding assistant uses a different terminal, check the version there too. For a project-local install, run `npm ls selldone-cli --depth=0` and `npx selldone --version` in the project.

## How do I sign in or list layouts?

Run `selldone` in an interactive terminal. Choose **Sign in**, then **Layouts**. If the browser completes but the terminal waits, check for a six-digit verification prompt and confirm the browser can return to the same machine on port `3777`. [Sign-in troubleshooting](https://github.com/selldone/cli/wiki/Authentication#if-sign-in-stalls)

## Why did the deployment stop before the build?

- Run `selldone deploy` in the directory containing both `manifest.json` and `package.json`.
- Replace a dotted package name with a valid ID for a **new** layout. When updating a layout, keep its assigned ID exactly. [Review the manifest rules](https://github.com/selldone/cli/wiki/Deployment-Workflow#manifestjson).
- If the version is taken, check for an earlier successful upload. Choose a new version for a different build.
- Type `yes` at the confirmation prompt. Enter alone or `y` cancels.

## New project stopped during setup

If the clone failed, check `gh auth status`, Git and the destination folder. If `storefront/` already contains a checkout, open it and inspect the first installation or setup error. Check `node --version` against the [starter requirements](https://github.com/selldone/cli/wiki/Getting-Started). For a successful clone interrupted before setup, run `npm run setup` or `yarn run setup` in the checkout and follow the project's installation instructions. Finish the [manifest](https://github.com/selldone/cli/wiki/Deployment-Workflow#manifestjson) and [Vite settings](https://github.com/selldone/cli/wiki/Packaging-Layouts#configure-vite) manually if the CLI stopped before those steps.

## The build failed or started the wrong package manager

Run `npm run build-production` or `yarn run build-production` directly and fix the first error. Check that the selected package manager is installed and matches the project. If the CLI prompts for a package manager, **Yarn** starts selected. Choose **npm** for an npm project.

## The entry is missing, or preview shows a blank page

Check that the build emits `dist/app/shop.js` with content. If you see `dist/1.0.2/shop.js`, [adjust Vite](https://github.com/selldone/cli/wiki/Packaging-Layouts#configure-vite). If the upload succeeds but chunks or fonts fail in preview, check browser network errors for missing files, incorrect capitalization or paths beginning at the domain root. [Check the archive](https://github.com/selldone/cli/wiki/Packaging-Layouts#validate-before-you-deploy).

## The upload failed or timed out

| Signal | What to check |
| --- | --- |
| HTTP 401 or 403 | Confirm the owner and sign in again. For an API integration, verify the token scopes. |
| HTTP 422 | Read the field errors. Check manifest types, version and ZIP size. |
| HTTP 200 with `error: true` | Read `error_msg`. The application rejected the request. |
| Progress reached 100% but no confirmation | Check the version list before retrying. The progress bar alone cannot confirm acceptance. |

[API request and response examples](https://github.com/selldone/cli/wiki/Layout-Deployment-API)

## The upload succeeded but my shop still looks the same

Wait until the version shows **Ready**. Open the intended shop, preview the exact version and save your selection. A domain can override the shop default. An externally hosted site has its own deployment process. To switch back, choose the earlier ready version or the standard storefront at the same scope. [Preview and rollback](https://github.com/selldone/cli/wiki/Preview-and-Rollback)

## Can my AI assistant upload a layout through MCP?

Check the tools and permissions exposed for the connected shop. An assistant with local terminal access can run the CLI with you. An MCP metadata update alone does not transfer the ZIP. [See the example prompts and upload options](https://github.com/selldone/cli/wiki/AI-and-MCP).

## Still stuck?

For account or capacity questions, use [Selldone Help](https://selldone.com/help). For a reproducible CLI bug, [open an issue](https://github.com/selldone/cli/issues) with your OS, Node and CLI versions, failing step and a minimal example. Remove tokens, verification codes, callback links and customer data. Follow the [security policy](https://github.com/selldone/.github/blob/main/SECURITY.md) for private vulnerability reports.
