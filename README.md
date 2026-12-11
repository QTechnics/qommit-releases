# Qommit

A fast, native Git client for macOS and Windows. A single small app with no Electron, no web view and no account required. It works on top of the `git` you already have installed.

## Download

| Platform | Package |
|---|---|
| macOS 11+ (Apple silicon and Intel) | [Qommit-macOS.dmg](https://github.com/QTechnics/qommit-releases/releases/latest/download/Qommit-macOS.dmg) |
| Windows 10/11 (x64) | [Qommit-Windows-x64.zip](https://github.com/QTechnics/qommit-releases/releases/latest/download/Qommit-Windows-x64.zip) |

Older versions and release notes are on the [Releases](https://github.com/QTechnics/qommit-releases/releases) page.

**Requirement:** Git must be installed and on your `PATH` (`git --version` should work in a terminal).

## Install

### macOS

1. Open `Qommit-macOS.dmg` and drag **Qommit** into **Applications**.
2. The first time, right-click Qommit and choose **Open**, then confirm.
   The app is not notarized by Apple yet, so a normal double-click is blocked once.
   If macOS still refuses, go to **System Settings → Privacy & Security** and click **Open Anyway**.

### Windows

1. Unzip `Qommit-Windows-x64.zip` anywhere you like (for example `C:\Tools`).
2. Open the `Qommit` folder and run `Qommit.exe`. If SmartScreen warns about an unknown publisher, click **More info → Run anyway**.

## Features

- **Commit graph:** every branch, merge and tag in a clear, colour-coded lane layout. Repositories reload on their own when files change.
- **Staging:** stage whole files or single hunks, then write the commit in the side panel.
- **Diffs:** inline or side-by-side, per hunk or for the whole file, with syntax highlighting.
- **Branches by drag and drop:** drop one branch on another to merge or rebase it. Right-click menus cover the rest, including opening a pull request on the web.
- **Tabs:** several repositories open side by side, plus an overview page that fetches and pulls all of them at once.
- **Remotes and hosting:** clone from GitHub, GitLab, Bitbucket or Azure DevOps after a one-click browser sign-in, add remotes, and see pull requests.
- **Gitflow:** start and finish features, releases and hotfixes.
- **Profiles:** switch between identities (name, email, SSH key) on one computer.
- **AI helper (optional):** suggests commit messages and how to split your changes into clean commits. You review everything before it happens.
- **Built-in terminal:** a real shell docked under the graph, already in the repository's folder.
- **Command palette:** press `Cmd+P` / `Ctrl+P` and type a few letters of any action.

## Updates

Qommit checks this repository for a new release every few hours. When one is available it offers to install it. The download is checked against its published SHA-256 checksum before anything is replaced, and if the swap fails your current version stays in place.

You can also download the newest package from the links above at any time.

## Privacy

Qommit has no telemetry. It only goes online when you ask it to (fetch, push, sign-in, pull request lists, the AI helper), to load author avatars from Gravatar, and to check this page for updates.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/QTechnics/qommit-releases/issues/new).
