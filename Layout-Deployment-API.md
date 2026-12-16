# Layout deployment API

Use the [Selldone developer documentation](https://selldone.com/documents) when building your own integration. If you only need to publish a storefront from your laptop, [the CLI](https://github.com/selldone/cli/wiki/Deployment-Workflow) handles sign-in and both requests.

## Access and prerequisites

The API base URL is `https://api.selldone.com`. Use an access token for the layout owner, send `Accept: application/json` and authenticate with `Authorization: Bearer <access_token>`.

| Action | Endpoint | Required scope |
| --- | --- | --- |
| [Check a version](https://selldone.com/documents/layouts/api.developer.layouts.check_version) | `POST /developer/layouts/check-version` | `selldone:developer:read` |
| [Upload a build](https://selldone.com/documents/layouts/api.developer.layouts.deploy) | `POST /developer/layouts/deploy` | `selldone:developer:write` |

For the two-request example, use both scopes on a [personal developer token](https://selldone.com/developer/access/personal). Keep it outside the storefront, Git and chat. Revoke a one-time token when finished.

You need a [valid manifest](https://github.com/selldone/cli/wiki/Deployment-Workflow#manifestjson) and a [layout ZIP](https://github.com/selldone/cli/wiki/Packaging-Layouts#make-a-zip-for-the-api) containing the `app/` tree. The following examples run in **Bash** from that project folder. Use a copy of the release manifest containing only the documented release fields. Skip the upload if the same version was already submitted through the CLI.

## 1. Check version

The request body is JSON with the package and version from your manifest. Example values are shown below.

```json
{
  "package": "linen-studio-store",
  "version": "1.0.2"
}
```

Use the same Bash session for both requests. The hidden prompt keeps the token out of command history. The authorization header is passed to curl through standard input.

```bash
read -rsp 'Developer token: ' SD_TOKEN
printf '\n'
CHECK_BODY=$(node -p "const {package: id,version}=require('./manifest.json'); JSON.stringify({package:id,version})")
printf 'Authorization: Bearer %s\n' "$SD_TOKEN" |
  curl -sS --fail-with-body -H @- \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    --data "$CHECK_BODY" \
    https://api.selldone.com/developer/layouts/check-version
```

An available version for a new package can produce this response.

```json
{
  "success": true,
  "version": "1.0.2",
  "layout": null
}
```

An existing package can return a layout object instead. A successful check does not reserve the version. Stop if the response contains an error. For a duplicate, change the version in the manifest, rebuild if necessary, and check again.

## 2. Upload deployment

Send a multipart request with two fields. Let curl set the multipart boundary.

| Field | Content |
| --- | --- |
| `manifest` | Text containing the JSON release manifest |
| `file` | A ZIP file, up to 50 MiB, containing `app/shop.js` and its assets |

This example reads `layout.zip` from the current folder. Using `manifest=<manifest.json` sends the file contents as a text field. The `@` in the ZIP field sends a file attachment.

```bash
printf 'Authorization: Bearer %s\n' "$SD_TOKEN" |
  curl -sS --fail-with-body -H @- \
    -H 'Accept: application/json' \
    -F 'manifest=<manifest.json' \
    -F 'file=@layout.zip;type=application/zip' \
    https://api.selldone.com/developer/layouts/deploy
unset SD_TOKEN CHECK_BODY
```

A successful response includes the layout and deployment. This shortened example shows the link between them.

```json
{
  "success": true,
  "layout": { "id": 42 },
  "deploy": { "layout_id": 42 }
}
```

Open [Developer → Layouts](https://selldone.com/developer/layouts) and find the returned layout. Wait for the intended version to become **Ready** before [previewing and assigning it](https://github.com/selldone/cli/wiki/Preview-and-Rollback). Neither request changes a shop selection.

## List layouts

The CLI's **Layouts** menu calls `GET /developer/layouts` with the signed-in account. When checking an earlier upload, match the `package` in the returned `layouts` array. Compare `version_stable` and `version_beta` with the release you expect and open [Developer → Layouts](https://selldone.com/developer/layouts) to check its status. A shop's selected version is managed separately.

## Handle failures

- Check the HTTP status **and** the response body. A business error can return HTTP 200 with `error: true` and an `error_msg`. Require `success: true` before continuing.
- For HTTP 422, inspect the field errors. Check the JSON types, package spelling, ZIP content and file size.
- For an authorization error, check the owning account and the scope for that request.
- For a capacity error, confirm that you kept the existing package ID when releasing an update.
- If the request times out, check the version list before you send another upload. Do not retry an accepted version blindly.

[Authentication](https://github.com/selldone/cli/wiki/Authentication) · [API and CLI walkthrough](https://selldone.com/help/220-build-and-deploy-a-private-custom-layout) · [Troubleshooting](https://github.com/selldone/cli/wiki/FAQ)
