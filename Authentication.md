# Authentication

Sign in with the Selldone account that owns the layout. The shop you plan to use and the account that owns the package can have different permissions.

## Sign in from the terminal

1. Run `selldone` and choose **Sign in**, or run `selldone deploy` to sign in as part of the upload.
2. Keep the terminal open. The CLI starts a local callback listener on port `3777` and opens Selldone in your browser.
3. Check the account shown in the browser and complete sign-in. Your browser returns to `http://localhost:3777/callback` on the same computer.
4. If prompted, enter your six-digit verification code in the terminal. The input is masked. The CLI continues after Selldone verifies the code.
5. For a deployment, read the account shown in the terminal and review the package and version before confirming.

The CLI uses the browser authorization flow and checks the saved session on the next deployment. You do not need to paste a personal API token into the CLI.

## Which login do I need?

| Task | Account or connection |
| --- | --- |
| Install the public CLI from npm | No npm publisher login required |
| Clone the starter with **New project** | GitHub CLI sign-in for the clone |
| Upload a private layout | The layout owner's Selldone login |
| Connect a coding assistant | A [Selldone MCP connection](https://selldone.com/mcp/connections) for the intended shop |
| Integrate the HTTP API yourself | A [personal developer token](https://selldone.com/developer/access/personal) with the appropriate [scopes](https://github.com/selldone/cli/wiki/Layout-Deployment-API) |

## Switch accounts or sign out

Run `selldone`, select **Sign out**, then open the menu again and choose **Sign in**. Select the intended account in the browser. Confirm that **Layouts** shows the expected package before uploading.

Sign-out clears the local CLI login for the selected environment. It does not remove your layouts, delete versions or change a shop's storefront. Treat the local `.selldone-dev` directory under your home folder as private. Never share its contents, a callback URL, a token or a verification code.

## If sign-in stalls

- **Browser finished, terminal still waiting.** Check the terminal for a verification prompt. Make sure the browser and CLI run on the same machine. A remote terminal, container or virtual machine can have a different localhost.
- **Port 3777 is busy.** Finish any other pending CLI sign-in, then retry from one terminal. Keep the callback on localhost.
- **Wrong account.** Sign out of the CLI, verify your browser account and start again.
- **Invalid code.** Check the device clock and use the current code for the correct account.
- **Signed in but upload denied.** Review package ownership and [layout capacity](https://selldone.com/developer/layouts). A saved login does not guarantee permission to upload an arbitrary package.

[Deployment workflow](https://github.com/selldone/cli/wiki/Deployment-Workflow) · [More troubleshooting](https://github.com/selldone/cli/wiki/FAQ)
