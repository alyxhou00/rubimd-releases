# RubiMD

A lightweight desktop app to open a Markdown file in an aesthetically pleasing view. In this era when LLMs prevail, we inevitably need a good way to view and edit Markdown files, especially in a simple app that exactly does this.

<img width="2560" height="852" alt="image" src="https://github.com/user-attachments/assets/7a7179c8-d83c-40f8-8333-a5c68b116c38" />

It opens rendered, and you edit in place, like a note-taking app.
Plain Markdown editing is, of course, also possible.
It can also render furigana above kanji, git diffs of the file, and common extended syntax such as a table of contents, callouts, highlights and footnotes.
It can also open and edit pages from the Anytype app.
Emphasis, links and tables also work next to Chinese and Japanese text.

The name comes from ruby (ルビ), the typesetting term for furigana, plus MD for Markdown.

This repository holds only the releases.

## Install

RubiMD runs on Windows, macOS and Linux.
Download the installer for your system from the [latest release](https://github.com/alyxhou00/rubimd-releases/releases/latest).
(The installers aren't signed, so the system warns the first time.)

- **Windows:** open `RubiMD_<version>_x64-setup.exe` and follow the steps. When Windows warns, click **More info**, then **Run anyway**.
- **macOS:** open `RubiMD_<version>_<arch>.dmg` and drag RubiMD to Applications. The first time, macOS refuses to open it: go to **System Settings → Privacy & Security** and click **Open Anyway**.
- **Linux:** install the `.deb` (Debian, Ubuntu) or `.rpm` (Fedora), or run the `.AppImage`.

Open a newer installer the same way to update.

To open `.md` files with RubiMD:

- **Windows:** right-click one in Explorer and choose **Open with** → **Choose another app** → **RubiMD** → **Always**.
- **macOS:** select one in Finder, press **Cmd+I**, choose RubiMD under **Open with**, then click **Change All**.
- **Linux:** right-click one in the file manager and choose **Open With** → **RubiMD**, and make it the default there.

## Report a bug

Open an [issue](https://github.com/alyxhou00/rubimd-releases/issues) with your system, the RubiMD version (the installer's file name) and the steps to see the problem.

## License

RubiMD is freeware: free to use, but not to redistribute or modify. See [LICENSE](LICENSE).
The bundled fonts, KaTeX and the furigana dictionary keep their own licenses, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and under **Settings → Open-source licenses** in the app.
