# Preview and rollback

Use this page after the CLI prints **Upload accepted**. Open [Developer → Layouts](https://selldone.com/developer/layouts), select the package and wait for the intended version to show **Ready**. Record the current selection before changing anything.

## Decide which storefront to change

| Goal | Start in the shop dashboard | Save with |
| --- | --- | --- |
| Change all addresses following the shop default | **Settings → Domain → Storefront → Default layout** | **Save default layout** |
| Change only one hosted address | **Domains → select the address → Storefront** | **Save domain layout** |
| Remove an address override | Open that address's **Storefront** and select **Use shop default** | **Save domain layout** |

An address with its own selection keeps it when the shop default changes. For an externally hosted storefront, deploy the design at its host.

## Preview with real shop data

1. Open **Change layout** at the scope you chose.
2. Choose **My layouts** for your private package, or **Official layouts** for a [catalog design](https://selldone.com/custom-layouts). If another owner gave you access, use **Use a share code** in **My layouts**.
3. Choose the package and the exact ready version. Click **Select**, then **Preview**.
4. Open a collection, choose a product variant and add it to the cart. Review quantities, totals, delivery options and the path to checkout. Repeat on a narrow screen. There is no need to place a real order.
5. Save at the intended scope. Reopen the settings and verify the saved version, then visit the public address in a private browser window.

[Follow the visual walkthrough on Selldone](https://selldone.com/help/222-preview-and-apply-a-custom-storefront-layout)

## Reuse a layout across shops

Suppose your account owns `linen-studio-store`. Shop A can keep `1.0.1` while you test `1.0.2` on Shop B. Both use the same package and a single layout slot.

![One layout slot with two release versions in the CLI](https://raw.githubusercontent.com/selldone/cli/master/_docs/images/layout-versions.png)

Open each eligible shop separately and choose the ready version you want. Check branding, languages, pricing and checkout rules in each shop. Never hard-code one shop's address, credentials or customer data in a reusable bundle.

## Roll back safely

- **An earlier release is available.** Select the previous ready version, preview it and save at the same scope.
- **An address should follow its shop again.** Select **Use shop default** on that address and save.
- **You need the built-in storefront.** Choose **Standard storefront** and save the selection.
- **The earlier build is unavailable.** Rebuild the known-good source with a new version, then preview and apply it.

Check the affected public addresses after the change. There is no need to delete the package to switch back.

[Deploy a new version](https://github.com/selldone/cli/wiki/Deployment-Workflow) · [Troubleshooting](https://github.com/selldone/cli/wiki/FAQ)
