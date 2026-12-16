# Getting started

This guide takes you from an empty folder to a private layout you can preview on your own shop. If you already have a project, start with the CLI update, then [check your manifest](#3-check-the-project).

## 1. Install the CLI

Use a [Selldone account](https://selldone.com) with access to the shop. Check [Developer → Layouts](https://selldone.com/developer/layouts) first. If you already have a layout, copy its package ID to avoid creating a second one.

For the current [reference Storefront](https://github.com/selldone/storefront), install [Node.js](https://nodejs.org/en/download) 24.12.0 or later, npm and [Git](https://git-scm.com/downloads). The frontend can require a newer Node version than the CLI itself.

```sh
node --version
npm --version
npm install -g selldone-cli@latest
selldone --version
```

The npm package is `selldone-cli`. The installed command is `selldone`. The same install command updates an older CLI. If global installation is unavailable, install it in your project with `npm install --save-dev selldone-cli@latest` and run `npx selldone` or `npx selldone deploy` there.

## 2. Choose one way to start

### Create a project from the menu

Install [GitHub CLI](https://cli.github.com/) and run `gh auth login` if needed. This signs you in to GitHub so the starter can be cloned. Selldone sign-in happens separately.

1. Open a parent directory where a folder named `storefront` does not already exist.
2. Run `selldone` and choose **New project**. Pick npm or Yarn if prompted.
3. The CLI clones the starter, installs dependencies and runs setup. Supply a unique package ID and a layout name when asked. For example, a store called Linen Studio could use `linen-studio-store` if available.
4. The starter begins at `0.0.1`. In your own terminal, enter the new directory and start the development server.

```sh
cd storefront
npm run serve
```

Use the URL printed by the development server. Test a listing, a product page and your cart.

### Clone the template yourself

This route uses Git directly. Use a parent folder without an existing `storefront` directory.

```sh
git clone https://github.com/selldone/storefront.git
cd storefront
npm run setup
npm install --force
npm run serve
```

These are the [reference project's setup steps](https://github.com/selldone/storefront#readme). Use the installation instructions for your checked-out revision. The setup step needs a Git checkout to prepare its modules. With a manual clone, replace sample identifiers and review the [Vite output settings](https://github.com/selldone/cli/wiki/Packaging-Layouts#configure-vite).

### Use an existing project

Stay in its root directory. Install its dependencies with the project's package manager and follow its own preview instructions. Keep the existing package ID if this is an update. The deploy command leaves your build configuration alone.

## 3. Check the project

Before uploading, verify all three items.

- The project root has a valid [manifest.json](https://github.com/selldone/cli/wiki/Deployment-Workflow#manifestjson) and a `package.json` with a `build-production` script.
- Your production build emits a nonempty `dist/app/shop.js`. Use relative references for chunks, images and fonts. Run `npm run build-production` to check this locally.
- The package belongs to your account or is a new, available ID. Choose an unused version.

## 4. Deploy and preview

From the same directory, run the following command.

```sh
selldone deploy
```

[Sign in](https://github.com/selldone/cli/wiki/Authentication) if prompted. Read the three fields in **Check layout**. Type the full word `yes` to proceed. Any other answer cancels before the build.

![The CLI asks the user to confirm the package and version before the build starts](https://raw.githubusercontent.com/selldone/cli/master/_docs/images/confirm-layout.png)

After **Upload accepted**, open the printed link. When the version shows **Ready**, follow [Preview and rollback](https://github.com/selldone/cli/wiki/Preview-and-Rollback) to preview and save a selection. The dashboard guide includes [screenshots of each step](https://selldone.com/help/222-preview-and-apply-a-custom-storefront-layout).

**Next release** · Keep your package ID, update `version` and run `selldone deploy` again. [See the full workflow](https://github.com/selldone/cli/wiki/Deployment-Workflow).
