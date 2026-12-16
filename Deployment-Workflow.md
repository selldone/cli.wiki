# Deployment workflow

A **layout** is a storefront app identified by its package. A **version** is one uploaded build of that layout. A **selection** tells a shop or address which ready layout to display. These are separate decisions.

## Check capacity before you start

Open [Developer → Layouts](https://selldone.com/developer/layouts) or run `selldone` and choose **Layouts** after signing in.

![Linen Studio uses one of one slots. Stable is 1.0.1 and Beta is 1.0.2.](https://raw.githubusercontent.com/selldone/cli/master/_docs/images/layout-versions.png)

In this example, **1 of 1 used** still allows another version of `linen-studio-store`. The **Stable** and **Beta** values describe the layout's releases. Check the shop's saved selection to find out which version its customers see.

### Free layout and account limits

Each account includes one private layout by default. You can upload new versions of that package and assign it to multiple eligible shops. A second package needs another slot. [Premium](https://selldone.com/shuttle/wallet/subscriptions) increases the default allowance to ten. Your dashboard shows the limit for your account.

## manifest.json

Keep this file beside `package.json`. Use an ID you own and an unused version.

```json
{
  "package": "linen-studio-store",
  "name": "Linen Studio",
  "version": "1.0.2",
  "description": null,
  "storefront": true,
  "backoffice": false
}
```

| Field | Rule for a storefront release |
| --- | --- |
| `package` | 12–64 characters. Use lowercase letters and digits, with single hyphens between groups. No dots, underscores or leading or trailing separators. Keep this identity across releases. |
| `name` | A descriptive name of 8–255 characters. |
| `version` | 1–64 characters. Use lowercase letters and digits with single dots or hyphens between groups, such as `1.0.3-beta.1`. Each version must be unused for this package. |
| `description` | A string or `null`. Optional for the CLI. Use `null` when empty for compatibility with the offline validator. |
| `storefront` | Boolean. Set to `true` for the storefront. |
| `backoffice` | Boolean. Set to `false` for a storefront-only layout. Both flags must be present and at least one must be true. |

The CLI sends release fields separately from the ZIP. Keep any build settings your project needs in place. Local settings such as `deploy_server` and `deploy_path` are omitted from the release metadata.

## Run the four steps

```sh
selldone deploy
```

### 1. Check layout

The CLI verifies your sign-in, validates the manifest and asks Selldone whether the version is available. Review the displayed fields. Type `yes` to continue. Typing `y`, `no` or just pressing Enter cancels. Passing the version check does not reserve a package or guarantee capacity.

![Linen Studio package and version at the upload confirmation prompt](https://raw.githubusercontent.com/selldone/cli/master/_docs/images/confirm-layout.png)

### 2. Build storefront

The CLI runs `npm run build-production` or `yarn run build-production`. Fix any build errors in the project before retrying. For local testing, use the starter's `serve` script separately.

### 3. Package files

The CLI packages `dist/app/` as `app/` in `dist.zip`. It checks for a nonempty `app/shop.js` and adds an empty `app/shop.css` when needed. [Review the archive requirements](https://github.com/selldone/cli/wiki/Packaging-Layouts) before troubleshooting a failed build.

### 4. Upload to Selldone

![The progress bar reaches 100 percent, then the server accepts the sample upload](https://raw.githubusercontent.com/selldone/cli/master/_docs/images/success-deploy-message.png)

| Signal | Meaning | Next action |
| --- | --- | --- |
| `100%` | The CLI has read the ZIP for transfer. | Wait for the response. |
| **Upload accepted** | Selldone accepted the submission. | Open the printed link and check the version. |
| **Ready** | That release is available to select. | [Preview it on your shop](https://github.com/selldone/cli/wiki/Preview-and-Rollback). |
| Saved shop or domain selection | That scope now uses the selected layout. | Check its public address in a private window. |

If the connection drops, look up the version in the dashboard before retrying. When the version already exists, use a fresh version for a different build.

## Release the next version

Suppose `1.0.2` is running on your shop. Keep `package` as `linen-studio-store`, update `version` in `manifest.json` to `1.0.3` and deploy again. Preview the new version on a test shop. Your other shops can stay on their previous selections until you choose to update them.

[Illustrated guide](https://selldone.com/help/220-build-and-deploy-a-private-custom-layout) · [API reference](https://github.com/selldone/cli/wiki/Layout-Deployment-API) · [Rollback instructions](https://github.com/selldone/cli/wiki/Preview-and-Rollback)
