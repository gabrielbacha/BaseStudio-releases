# BaseStudio releases

This repository holds the installers and update files of the BaseStudio desktop app. The source
repository is private.

BaseStudio is a local database and to-do app for one person and their AI agent. Each record is a
Markdown note in an Obsidian vault or a row in one `.basestudio` database file on your disk.

## Download

Open the [latest release](https://github.com/gabrielbacha/BaseStudio-releases/releases/latest) and
download the file for your system:

| System                             | File                                         |
| ---------------------------------- | -------------------------------------------- |
| macOS, Apple Silicon (M1 or newer) | `basestudio-<version>-mac-arm64.dmg`         |
| Windows, 64-bit                    | `basestudio-Setup-<version>-win-x64.exe`     |
| Linux, 64-bit                      | `basestudio-<version>-linux-x86_64.AppImage` |

The Mac app is signed and notarized by Apple. The Windows installer is not signed: when Windows shows
**"Windows protected your PC"**, select **More info**, then **Run anyway**. `SHA256SUMS.txt` in each
release lists the checksum of every file.

The installed app checks this repository for updates and installs them itself. The other files of a
release (`latest*.yml`, `.blockmap`, `.zip`) are for the updater.

## Links

- **Website:** [basestudio.dev](https://basestudio.dev/?utm_source=github&utm_medium=referral&utm_campaign=basestudio_releases&utm_content=readme_home)
- **Install guide:** [Install BaseStudio](https://basestudio.dev/docs/start/install/?utm_source=github&utm_medium=referral&utm_campaign=basestudio_releases&utm_content=readme_install)
- **Documentation:** [BaseStudio docs](https://basestudio.dev/docs/?utm_source=github&utm_medium=referral&utm_campaign=basestudio_releases&utm_content=readme_docs)
- **Help:** [Get help](https://basestudio.dev/docs/reference/support/?utm_source=github&utm_medium=referral&utm_campaign=basestudio_releases&utm_content=readme_support), or write to support@basestudio.dev

BaseStudio is covered by the [license](LICENSE). Third-party components keep their own licenses.
Rights granted for an earlier copy remain unchanged.
