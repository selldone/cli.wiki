![Selldone CLI for custom storefront layouts](https://raw.githubusercontent.com/selldone/cli/master/_docs/images/banner-cli.jpg)

# Selldone CLI

Use [Selldone CLI](https://github.com/selldone/cli) to turn your local storefront into a version you can preview on a [Selldone](https://selldone.com) shop. The CLI handles sign-in, checks your manifest, builds the storefront and uploads the ZIP. You choose which eligible shops and addresses use the result.

**One private layout is free per account by default.** Each new version of that package uses the same slot. An upload does not switch the live storefront.

## Pick your starting point

| I want to… | Start here |
| --- | --- |
| Make a layout from scratch | [Install the CLI and create a project](https://github.com/selldone/cli/wiki/Getting-Started) |
| Customize checkout using a prompt | [Build with AI and MCP](https://github.com/selldone/cli/wiki/AI-and-MCP) |
| Update an existing layout | [Keep the package and change the version](https://github.com/selldone/cli/wiki/Deployment-Workflow) |
| Use an official layout without building | [Explore the catalog](https://selldone.com/custom-layouts) and [apply a layout](https://selldone.com/help/222-preview-and-apply-a-custom-storefront-layout) |
| Get a failed upload working | [Troubleshoot by symptom](https://github.com/selldone/cli/wiki/FAQ) |

## From terminal to shop

```sh
npm install -g selldone-cli@latest
selldone --version
selldone
```

![Interactive menu in Selldone CLI 1.0.18 with Deploy selected](https://raw.githubusercontent.com/selldone/cli/master/_docs/images/run-selldone-cli.png)

1. Choose **New project** to get the [open-source Storefront](https://github.com/selldone/storefront), then run `cd storefront`. If you already have a project, open its root folder instead.
2. Run `selldone deploy`. Verify the package and version before typing `yes`.
3. Open [Developer → Layouts](https://selldone.com/developer/layouts). Wait for **Ready**, then preview the release with your shop data.
4. Save the selection for the intended shop or address. Check the public storefront in a private browser window.

[Follow the illustrated build guide](https://selldone.com/help/220-build-and-deploy-a-private-custom-layout) · [See the dashboard walkthrough](https://selldone.com/help/222-preview-and-apply-a-custom-storefront-layout)

## Reference

- [Commands and terminal behavior](https://github.com/selldone/cli/wiki/Commands) covers menu options, direct commands and display settings.
- [Authentication](https://github.com/selldone/cli/wiki/Authentication) explains browser sign-in, two-factor verification and switching accounts.
- [Packaging layouts](https://github.com/selldone/cli/wiki/Packaging-Layouts) covers Vite, asset paths, ZIP structure and offline checks.
- [Layout deployment API](https://github.com/selldone/cli/wiki/Layout-Deployment-API) shows how a separate client can check and submit a version.
- [Preview and rollback](https://github.com/selldone/cli/wiki/Preview-and-Rollback) covers shop defaults, overrides and restoring an earlier release.

The examples use a sample layout called **Linen Studio**. Replace the sample package and version with your own. The terminal illustrations show version 1.0.18.
