# Selldone CLI

![Selldone CLI — build, package and deploy custom storefront Layouts](https://raw.githubusercontent.com/selldone/cli/master/_docs/images/banner-cli.jpg)

**Selldone CLI** (`selldone-cli` on npm, `selldone` on your command line) deploys custom storefronts to
**Selldone® Business OS**. Run it in your project folder and it signs you in, validates `manifest.json`, builds the
project, packages the build as a ZIP and uploads it as a new **Layout** version. A Layout is a custom storefront web app
served by Selldone for your shops.

## Start here

- New to the CLI? Follow [Getting Started](Getting-Started) to install it and deploy your first Layout.
- Already have a project? Run `selldone deploy` and read [Deployment Workflow](Deployment-Workflow) to understand each step.
- Build output rejected or assets missing? Read [Packaging Layouts](Packaging-Layouts).

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Requirements, installation, creating a project and the first deployment. |
| [Commands](Commands) | `selldone`, `selldone deploy`, every menu action and debug mode. |
| [Deployment Workflow](Deployment-Workflow) | What happens during a deployment, the `manifest.json` rules and the premium requirement. |
| [Packaging Layouts](Packaging-Layouts) | The fixed `app/shop.js` and `app/shop.css` contract, bundler settings and the validator scripts. |
| [Authentication](Authentication) | OAuth2 browser login, 2FA and where the access token is stored. |
| [Layout Deployment API](Layout-Deployment-API) | The `check-version` and `deploy` endpoints, scopes, request and response bodies. |
| [FAQ](FAQ) | Common questions and fixes. |

## At a glance

```shell
npm install -g selldone-cli   # install
cd my-storefront              # folder with manifest.json
selldone deploy               # sign in, build, ZIP and upload
```

![Run selldone cli screenshot](https://raw.githubusercontent.com/selldone/cli/master/_docs/images/run-selldone-cli.png)

Video walkthrough:

[![Watch the Selldone CLI tutorial](https://raw.githubusercontent.com/selldone/cli/master/_docs/images/selldone-cli-video-cover.png)](https://youtu.be/UBwjxznQz0U)

## Where it fits

The CLI is the release step of the Selldone open-source ecosystem. You build with the
[Storefront](https://github.com/selldone/storefront) app, the [Storefront SDK](https://github.com/selldone/storefront-sdk),
[Components](https://github.com/selldone/components) and the [Page Builder](https://github.com/selldone/pagebuilder);
the CLI ships the result to Selldone, where you manage it in the
[Layouts dashboard](https://selldone.com/developer/layouts).

[![Selldone open-source ecosystem](https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg)](https://github.com/selldone#ecosystem)

## Related projects

| Project | Description |
|---|---|
| [Storefront](https://github.com/selldone/storefront) ([wiki](https://github.com/selldone/storefront/wiki)) | Production-ready Vue 3 + Vite storefront (a Selldone Layout). |
| [Storefront SDK](https://github.com/selldone/storefront-sdk) ([wiki](https://github.com/selldone/storefront-sdk/wiki)) | Customer-facing API client: products, basket, auth, user, coupons. |
| [Components](https://github.com/selldone/components) ([wiki](https://github.com/selldone/components/wiki)) | Pre-built Vue 3 commerce components for storefront and backoffice. |
| [Page Builder](https://github.com/selldone/pagebuilder) ([wiki](https://github.com/selldone/pagebuilder/wiki)) | Visual drag-and-drop page builder; pages stored as structured JSON. |
| [Core](https://github.com/selldone/core) ([wiki](https://github.com/selldone/core/wiki)) | Shared models, types, enums and helpers. |

## Next steps

- [Getting Started](Getting-Started)
- [Commands](Commands)
- [Repository on GitHub](https://github.com/selldone/cli)
- [All Selldone repositories](https://github.com/selldone)
