# Packaging layouts

The storefront loads a JavaScript module from `app/shop.js`. An app that works through the local development server can still fail after upload if its production build uses the wrong folder or root-relative URLs.

## Start with the output

Run `npm run build-production` or `yarn run build-production` in the storefront project. Check the actual files before you change the bundler.

```text
storefront/
├── manifest.json
├── package.json
└── dist/
    ├── index.html             Local build output, skipped by the CLI
    └── app/
        ├── shop.js            Nonempty browser module
        ├── shop.css           Primary styles
        ├── js/                Lazy chunks
        └── assets/            Images and fonts
```

`selldone deploy` takes only the `dist/app/` tree. A typical archive contains these entries.

```text
app/
app/shop.js
app/shop.css
app/js/catalog.a1b2c3.js
app/assets/logo.d4e5f6.svg
```

- Preserve the exact filename and lowercase spelling of `app/shop.js`. Use an ES module that mounts into the host page's `#app` element.
- The CLI supplies the `app/` directory entry. If your project emits no main CSS, it adds an empty `app/shop.css` **inside the archive**. This does not fix a stylesheet emitted to the wrong path.
- Keep the compressed ZIP at or below **50 MiB**. The server also validates the archive contents. Include only static storefront files. Exclude source secrets, hidden files, symbolic links and server code.
- Use relative asset references. A request to `/assets/logo.svg` starts at the host root and can miss the layout's files.
- Keep `manifest.json` in the project root and send it separately. The ZIP starts at `app/` with no project, `dist/`, package or version wrapper.

## Configure Vite

**A matching project created with New project** already receives the stock Vite path adjustments. Check the output first. **An existing or manually cloned project** keeps its own configuration.

If the [reference config](https://github.com/selldone/storefront/blob/main/vite.config.ts) emits `dist/<version>/shop.js`, make these two edits in `vite.config.ts`.

| Find | Replace with |
| --- | --- |
| `const VERSION_DIR = manifest.version;` | `const VERSION_DIR = "app";` |
| `base: baseURL,` | `base: IS_PRODUCTION ? "./" : baseURL,` |

Leave the actual release version in `manifest.json`. Preserve your plugins, aliases, dev server settings and the `shop` input name.

For a separate Vite project with an HTML entry, adapt the following output settings inside the existing config. This example combines CSS into one primary file.

```ts
import { defineConfig } from "vite"

export default defineConfig({
  base: "./",
  build: {
    outDir: "dist",
    cssCodeSplit: false,
    rollupOptions: {
      input: { shop: "index.html" },
      output: {
        entryFileNames: "app/shop.js",
        chunkFileNames: "app/js/[name].[hash].js",
        assetFileNames: asset => {
          const name = asset.names?.[0] ?? asset.name ?? ""
          return name.endsWith(".css")
            ? "app/shop.css"
            : "app/assets/[name].[hash][extname]"
        }
      }
    }
  }
})
```

For other bundlers, apply the same paths. Hash secondary chunks and assets while keeping the main entry predictable. Rebuild and test lazy-loaded pages and CSS font URLs.

## Validate before you deploy

The following command is an offline check from the storefront root. It does not sign in or upload anything.

```sh
node -e "const fs=require('node:fs'),s=fs.statSync('dist/app/shop.js');if(s.isFile()===false||s.size===0)throw Error('Missing or empty entry');console.log('Entry found:',s.size,'bytes')"
```

### Optional Python tools

The [validator](https://github.com/selldone/cli/blob/master/.agents/skills/package-selldone-storefront-layout/scripts/validate_layout_package.py) and [packager](https://github.com/selldone/cli/blob/master/.agents/skills/package-selldone-storefront-layout/scripts/package_layout.py) live in the CLI source checkout. A global npm install does not include them. Use Python 3.8 or later. These examples assume `cli/` and `storefront/` are siblings and you are in `storefront/`.

```sh
python ../cli/.agents/skills/package-selldone-storefront-layout/scripts/validate_layout_package.py dist --manifest manifest.json
```

Once the CLI has created `dist.zip`, inspect the archive and validate it separately.

```sh
python -m zipfile -l dist.zip
python ../cli/.agents/skills/package-selldone-storefront-layout/scripts/validate_layout_package.py dist.zip --manifest manifest.json
```

The validator expects an explicit `description` field, `storefront: true` and a `shop.css` file. For a CSS-free project, the CLI adds that file during packaging. A local check cannot determine server-side version availability or account capacity.

### Make a ZIP for the API

Skip this section when using `selldone deploy`. For a manual upload with Python 3, create a fresh archive from the `app` directory alone.

```sh
python -m zipfile -c layout.zip dist/app
python -m zipfile -l layout.zip
```

Check the entry names against the archive example above. If you use the repository's `package_layout.py` helper instead, give it a clean staging directory containing **only** the `app/` tree. It includes every file in its input directory.

## Diagnose the first mismatch

| What you see | Correction |
| --- | --- |
| `dist/1.0.2/shop.js` | Change the bundler output directory to `app`. |
| `app/shop.abc123.js` | Keep the main entry unhashed. |
| `dist/app/shop.js` inside the ZIP | Package from the parent of `app/`. |
| `app/shop.js` loads but images fail | Check the emitted references and ensure every referenced file is in the archive. |
| Styles missing | Confirm the real primary stylesheet is `app/shop.css` and referenced fonts are present. |

[Deploy from the terminal](https://github.com/selldone/cli/wiki/Deployment-Workflow) · [Upload through the API](https://github.com/selldone/cli/wiki/Layout-Deployment-API)
