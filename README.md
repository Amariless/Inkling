<p align="center">
  <img src="docs/banner.png" alt="Inkling" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Amariless/Inkling/releases/latest"><img src="https://img.shields.io/badge/Windows-Installer_·_portable-17161c?style=for-the-badge&labelColor=4f7cff" alt="Download for Windows"></a>
  <a href="https://github.com/Amariless/Inkling/releases/latest"><img src="https://img.shields.io/badge/Linux-AppImage_·_.deb_·_.rpm-17161c?style=for-the-badge&labelColor=4f7cff&logo=linux&logoColor=white" alt="Download for Linux"></a>
  <a href="https://github.com/Amariless/Inkling-source"><img src="https://img.shields.io/badge/Source_code-4f7cff?style=for-the-badge&labelColor=17161c" alt="Source code"></a>
</p>

<p align="center">
  <a href="https://github.com/Amariless/Inkling/releases/latest"><img src="https://img.shields.io/github/v/release/Amariless/Inkling?label=version&color=4f7cff" alt="Latest version"></a>
  <a href="https://github.com/Amariless/Inkling/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Amariless/apps/stats/Inkling.json" alt="Installer downloads"></a>
  <img src="https://img.shields.io/badge/license-MIT-3d444d" alt="MIT license">
  <img src="https://img.shields.io/badge/platform-Windows_|_Linux-3d444d" alt="Windows and Linux">
</p>

<p align="center">
  <img src="docs/01-markdown-dark.png" alt="Inkling in the dark theme with three tabs open, showing a garden plan with headings, a table, a task list, a quote and a Python code block" width="100%">
</p>

## What it is

Inkling is a notepad with tabs, like the one in Windows 11, that also understands Markdown. Type `# ` for a heading, `- ` for a list or `[ ] ` for a task, and it turns into formatting as you write. Notes are saved as plain `.md` files that any other app can open.

It never loses what you write. Every note is saved to disk moments after you stop typing, even if you never gave it a name, and closing the app brings back every window and tab as you left them.

## Highlights

<p align="center">
  <img src="docs/06-code.png" alt="A Python file with its colors and line numbers, and a list of suggestions after typing a dot" width="100%">
</p>

**Code too.** More than 170 languages with their colors, line numbers and indentation, at any size. Suggestions appear while you type, brackets and quotes close by themselves, and <kbd>Ctrl</kbd>+<kbd>/</kbd> comments lines. Notes work as before.

<table>
<tr>
<td width="50%"><img src="docs/02-dusk-outline.png" alt="The Dusk theme with the outline panel listing the note's headings"></td>
<td width="50%"><img src="docs/03-split-view.png" alt="Split view with a Markdown note on the left and a plain text note on the right"></td>
</tr>
<tr>
<td valign="top"><b>Themes and an outline.</b> Ten themes plus <i>System colors</i>, any accent color, and a panel with the note's headings.</td>
<td valign="top"><b>Split view.</b> Two tabs side by side with <kbd>Ctrl</kbd>+<kbd>\</kbd>. Drag a tab out to make it its own window.</td>
</tr>
<tr>
<td><img src="docs/04-welcome-theme.png" alt="Welcome, step 2: theme and text size"></td>
<td><img src="docs/05-welcome-notes.png" alt="Welcome, step 3: formatted text or plain text"></td>
</tr>
<tr>
<td valign="top"><b>A short welcome.</b> Language, theme and text size, each applied as you pick it.</td>
<td valign="top"><b>Formatted or plain.</b> Choose how new notes start: Markdown that formats as you type, or exactly what you type.</td>
</tr>
</table>

<details>
<summary><b>Writing</b></summary>
<br>

- Headings, bold, italic, strikethrough, code, links, quotes, code blocks and horizontal lines.
- Code blocks with syntax highlighting for 28 languages and a copy button.
- Bulleted, numbered and task lists with clickable boxes, nested with <kbd>Tab</kbd>.
- Markdown tables: <kbd>Tab</kbd> moves between cells, right click adds rows and columns.
- Images inline: paste a screenshot and it is saved next to the note.
- Compatible with Obsidian, Jekyll and Pandoc notes: front matter, footnotes, `[[links]]` and formulas are kept as they are.
- Multiple cursors and column selection.
- Spell checking with suggestions.

</details>

<details>
<summary><b>Never losing anything</b></summary>
<br>

- Each note is written to disk shortly after the last key, safely and in the background.
- Windows, tabs, cursor, scroll and zoom come back after closing the app, logging out or shutting down.
- Reopen closed tabs with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd>.
- A version history for each note (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>H</kbd>), with the changes since any version marked in red and green.
- Notices when another program changes an open file.
- If Inkling ever crashes, it saves a short report on your computer (never your text) and tells you next time. It sends nothing.

</details>

<details>
<summary><b>More</b></summary>
<br>

- Find and replace, with regular expressions, and search across all open tabs.
- Command palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>), focus mode, typewriter scrolling and full screen.
- Big files open at once: the start shows right away and the rest loads while you read.
- UTF-8, UTF-16, ISO-8859-1 and ANSI, with LF, CRLF or CR line endings, kept when you save.
- Print, export to PDF and HTML, and to Word, EPUB and more with Pandoc if you have it.
- Keyboard shortcuts you can change.
- A portable mode: put a file named `portable` next to the program and its data stays there.

</details>

<details>
<summary><b>What's new in 1.5</b></summary>
<br>

- Files of code open with their colors, line numbers and indentation, in more than 170 languages and at any size.
- Suggestions while you type: the words of the language, the names in the file and, after a dot, methods and fields. <kbd>Tab</kbd> accepts one; <kbd>Enter</kbd> is always a new line unless you picked one with the arrows.
- Brackets and quotes close by themselves, and <kbd>Ctrl</kbd>+<kbd>/</kbd> comments lines.
- Preferences: dimming the rest of the text shows its choices and keeps them.

</details>

<details>
<summary><b>What's new in 1.4</b></summary>
<br>

- A welcome inside the window: language, theme, text size and kind of notes in three short steps.
- Big files open at once: the start shows right away and the rest loads while you read.
- The *System colors* theme, which follows your desktop's colors and accent as they change.
- Two high contrast themes, picked automatically when your desktop asks for high contrast.
- Short crash reports saved on your computer, never your text.
- Make Inkling the app for text and Markdown files right from the welcome.
- Nothing you write is lost with a full disk or when you close many notes at once (1.4.3).
- Saving a Markdown file only changes the lines you edited, and Inkling asks before saving over a file another program changed (1.4.3).
- Long Markdown notes open at once (1.4.3), and huge paragraphs several times faster (1.4.4).
- The version history window fits on small screens (1.4.2).

</details>

## Download

Open the [latest release](https://github.com/Amariless/Inkling/releases/latest) and pick the file for your system:

<div align="center">

| Your system | File to download | How to install |
|:---|:---|:---|
| **Windows 10 or 11** | the `Windows-Setup.exe` installer, or the `Windows-portable.zip` | Run the installer. If SmartScreen appears, choose *More info*, then *Run anyway*. |
| **Ubuntu 24.04, Linux Mint 22, Debian 13** or newer | `Inkling-1.5.0-Debian-Ubuntu-amd64.deb` | `sudo apt install ./Inkling-1.5.0-Debian-Ubuntu-amd64.deb` |
| **Fedora, openSUSE Tumbleweed** | `Inkling-1.5.0-Fedora-x86_64.rpm` | `sudo dnf install ./Inkling-1.5.0-Fedora-x86_64.rpm` or `sudo zypper install --allow-unsigned-rpm ./Inkling-1.5.0-Fedora-x86_64.rpm` |
| **Any other Linux** | `Inkling-1.5.0-Linux-x86_64.AppImage` | Make it executable (`chmod +x`) and open it. Spell-check dictionaries come inside. |

</div>

**Updates:** a small notice in the title bar tells you when there is a new version (you can turn it off in *Preferences → General*). With the Windows installer, the AppImage, the `.deb` or the `.rpm`, *Update now* downloads it, checks its SHA-256 and installs it; Inkling closes for a moment and comes back with your notes as they were.

There is no macOS version.

## Where your notes are kept

| | Linux | Windows |
|---|---|---|
| Settings | `~/.config/Inkling/settings.ini` | `%LOCALAPPDATA%\Inkling\settings.ini` |
| Session, closed tabs and history | `~/.local/share/Inkling/` | `%APPDATA%\Inkling\` |

## Languages

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/languages/en.png" width="40" alt="American English"><br><sub>English</sub></td>
<td align="center"><img src="docs/languages/es.png" width="40" alt="Spanish"><br><sub>Español</sub></td>
<td align="center"><img src="docs/languages/pt.png" width="40" alt="Brazilian Portuguese"><br><sub>Português</sub></td>
<td align="center"><img src="docs/languages/fr.png" width="40" alt="French"><br><sub>Français</sub></td>
<td align="center"><img src="docs/languages/de.png" width="40" alt="German"><br><sub>Deutsch</sub></td>
<td align="center"><img src="docs/languages/it.png" width="40" alt="Italian"><br><sub>Italiano</sub></td>
</tr>
</table>
</div>

## Feedback

Found a bug, have an idea or want to say something? Each button opens a short form.

<p align="center">
  <a href="https://github.com/Amariless/Inkling/issues/new?template=bug.yml"><img src="https://img.shields.io/badge/Report_a_bug-4f7cff?style=for-the-badge" alt="Report a bug"></a>
  <a href="https://github.com/Amariless/Inkling/issues/new?template=idea.yml"><img src="https://img.shields.io/badge/Suggest_an_idea-4f7cff?style=for-the-badge" alt="Suggest an idea"></a>
  <a href="https://github.com/Amariless/Inkling/issues/new?template=comment.yml"><img src="https://img.shields.io/badge/Leave_a_comment-4f7cff?style=for-the-badge" alt="Leave a comment"></a>
</p>

## Open source

The code is in **[Amariless/Inkling-source](https://github.com/Amariless/Inkling-source)**, under the MIT license: you can use it, change it and share it, as long as you keep the credit. Inkling uses Qt 6 (LGPL v3) and Hunspell, linked as separate libraries. The app icon is by [Smashicons](https://www.flaticon.com/authors/smashicons) on Flaticon and is not covered by the MIT license.

## More apps

<div align="center">
<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Sonora"><img src="docs/apps/sonora.png" width="56" alt=""><br><b>Sonora</b></a><br><sub>Music player</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Atelier"><img src="docs/apps/atelier.png" width="56" alt=""><br><b>Atelier</b></a><br><sub>Creative toolbox</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/atelier-mobile-releases"><img src="docs/apps/atelier-mobile.png" width="56" alt=""><br><b>Atelier Mobile</b></a><br><sub>Toolbox for Android</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Socialite"><img src="docs/apps/socialite.png" width="56" alt=""><br><b>Socialite</b></a><br><sub>All your chats</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Waypoint-Explorer"><img src="docs/apps/waypoint.png" width="56" alt=""><br><b>Waypoint Explorer</b></a><br><sub>File manager</sub></td>
</tr>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Onyx"><img src="docs/apps/onyx.png" width="56" alt=""><br><b>Onyx</b></a><br><sub>Notes in Markdown</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Emojify"><img src="docs/apps/emojify.png" width="56" alt=""><br><b>Emojify</b></a><br><sub>Emoji picker</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Linux-Store"><img src="docs/apps/linux-store.png" width="56" alt=""><br><b>Linux Store</b></a><br><sub>App store for Linux</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Kalky"><img src="docs/apps/kalky.png" width="56" alt=""><br><b>Kalky</b></a><br><sub>Calculator</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Dial-Settings"><img src="docs/apps/dial-settings.png" width="56" alt=""><br><b>Dial Settings</b></a><br><sub>Settings for KDE Plasma</sub></td>
</tr>
</table>
</div>
