# Commands

Use `selldone` in an interactive terminal. Use `selldone deploy` when you already know which project you want to upload.

| Command | What it does |
| --- | --- |
| `selldone` | Opens the interactive menu. With input or output redirected it prints help. |
| `selldone deploy` | Checks your account and manifest, asks for confirmation, builds, packages and uploads. |
| `selldone --version` | Prints the installed version. |
| `selldone --help` | Lists the available command and options. |
| `selldone deploy --help` | Shows deploy help without opening sign-in or starting a build. |

## Interactive menu

![The signed-in menu with Deploy selected and Layouts below it](https://raw.githubusercontent.com/selldone/cli/master/_docs/images/run-selldone-cli.png)

Move with the arrow keys and press Enter. **Deploy** starts selected. Menu actions such as **Layouts** and **Sign in** are available through `selldone`. They are not standalone subcommands.

| Menu action | When visible | What to expect |
| --- | --- | --- |
| **New project** | Always | Clones [Storefront](https://github.com/selldone/storefront) into a new `storefront/` folder. Choose a package ID and name. |
| **Deploy** | Always | Uses the current directory and starts sign-in if needed. |
| **Layouts** | Saved login | Shows account capacity and the returned layouts, including package IDs and Stable and Beta versions. |
| **Sign in** | No saved login | Opens a browser for [authentication](https://github.com/selldone/cli/wiki/Authentication). |
| **Sign out** | Saved login | Removes this device's saved CLI login. |
| **Exit** | Always | Leaves the menu. |

## Reading the terminal

On a wide terminal the menu includes descriptions. On narrow screens the labels remain and long values can move to a separate line. The four numbered deployment steps identify where an error occurred. The upload progress bar appears in a compatible interactive terminal.

To keep the text and Unicode indicators without color, set `NO_COLOR` for the session.

**Bash or zsh**

```sh
NO_COLOR=1 selldone
```

**PowerShell**

```powershell
$env:NO_COLOR = '1'
selldone
Remove-Item Env:NO_COLOR
```

The CLI uses plain status lines in redirected output. Deployment still requires confirmation. There is no unattended `--yes` flag. For a separate integration, see the [deployment API](https://github.com/selldone/cli/wiki/Layout-Deployment-API).

## Files and package managers

- Run **Deploy** where `manifest.json` and `package.json` live. The build writes `dist/app/` and the CLI creates or replaces `dist.zip`.
- If the environment identifies npm or Yarn, the CLI uses that package manager. Otherwise it asks. **Yarn** is the default in that prompt. Choose **npm** if that is what the project uses.
- A preview server runs separately. The CLI runs `build-production` again before uploading.

## Debug mode

`--debug` targets a local Selldone development environment with a separate saved login. It can select `manifest-debug.json` and can skip the build when `dist.zip` exists. It still packages the current `dist/app/` and can upload it to that environment. For an offline check, run the [build and validation steps](https://github.com/selldone/cli/wiki/Packaging-Layouts) instead.

[Create a project](https://github.com/selldone/cli/wiki/Getting-Started) · [Follow a deployment](https://github.com/selldone/cli/wiki/Deployment-Workflow) · [Troubleshooting](https://github.com/selldone/cli/wiki/FAQ)
