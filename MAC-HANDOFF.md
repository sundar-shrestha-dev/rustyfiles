# Handoff: continuing on the Mac

Written 25 December 2026 on the Windows PC. For the owner of this fork and for Claude Code opened in this folder on the Mac.
`CLAUDE.md` on this branch loads this file by itself, so a new Claude session here already knows what follows.

**This file and the changed `CLAUDE.md` belong to the branch `mac-work` only.** Never put them in a pull request to
`gelenmedya/rustyfiles`. The rules for the code are in `AGENTS.md` and apply as they are.

## Start here

```
git clone https://github.com/sundar-shrestha-dev/rustyfiles.git
cd rustyfiles
git remote add upstream https://github.com/gelenmedya/rustyfiles.git
git switch mac-work
claude
```

Then say what to do, for example: "Read MAC-HANDOFF.md, build the Mac app and look at the Trash problem."

Before the first commit on the Mac, set the address GitHub shows, so that a private one is not published:
`git config user.email "27021576+sundar-shrestha-dev@users.noreply.github.com"`

## Building on the Mac

- Needs macOS 26, Xcode 26 (Swift 6) and Rust. The Mac app is Swift (`macos/`, AppKit) over a Rust core (`crates/rf-mac`).
- `macos/build.sh debug` or `macos/build.sh release` makes `macos/build/rustyfiles.app`. It builds the Rust core first and writes the
  Swift bindings; `swift build` alone fails before that has run once.
- Rust tests: `cargo test --manifest-path crates/rf-mac/Cargo.toml --target-dir target/mac`
- `crates/rf-mac` is outside the Windows workspace. `cargo build` at the root is the Windows app and does not build on a Mac.
- **Nothing here has been built or run on a Mac yet.** Build once before changing anything, to know what works.

## The branches

| Branch | What it is |
|---|---|
| `main` | The fork's main. Behind upstream; not changed by this work |
| `community-fixes` | Upstream of 25 December, 19 open community pull requests, and the four fixes below |
| `mac-work` | `community-fixes` and this note. Mac experiments go here |
| `fix-5483-folder-of-pdfs` | Pull request #6068, open |
| `fix-5899-one-permission-question` | Pull request #6069, open |
| `fix-5976-bin-takes-turns` | Pull request #6072, open. Another contributor's earlier #6056 is open for the same issue, and 6072 says so |
| `fix-5073-phone-cut` | Pull request #6070, open. Not tried with a real phone |

A new commit on one of the three `fix-` branches with a pull request shows up in it. For one from the Mac, start a new branch from `upstream/main`, not from `mac-work`: one change each.

## The four Windows fixes, and what they mean for the Mac

All four are in Windows-only code (`rf-win`, `rf-app`). The Mac app does not get them by itself. Read in the source, not tried:

1. **Recycle Bin: Empty and Delete ran against each other (#5976). Look at this one first.**
   The Mac app has a similar gap. `emptyTrash()` and `deleteImmediately()` in `macos/Sources/RustyFiles/FileListController.swift` do
   not know of each other. `TrashBin.delete` in `TrashSupport.swift` goes through its list with `try fm.removeItem`, so the first item
   that is already gone ends the run with an error and leaves the rest. Confirm it first, with a scratch folder of test files and
   never with the real Trash. Likely fix: skip an item that no longer exists, and let only one such job run at a time.
2. **Folders of PDFs closed the program (#5483).** The cause is Adobe's Windows DLL. The Mac app gets its thumbnails from Apple's
   `QLThumbnailGenerator`. Nothing to carry over.
3. **Two permission questions for one copy (#5899).** Windows' administrator prompt. The Mac has its own question to answer: what
   happens when something is copied into a folder that needs a password (`/Library`, for example). `Transfers.swift` has no code for
   asking; see what the person is shown.
4. **Cut and paste from a phone (#5073).** Windows shows phones as folders, macOS does not. Nothing to carry over.

## Features the Windows side has and the Mac app seems not to have

From the community pull requests in `community-fixes`. A quick search of the Swift source found nothing for these three; check before
starting, and look for an open issue or pull request upstream first:

- Folders left out of the folder history (#5775)
- Tabs that close by themselves after a chosen time (#5836)
- Several tabs chosen with Cmd or Shift+click (#4276)

## Good to know

- Interface texts: Windows writes Turkish in `t!("...")`; the Mac app uses `String(localized:)` in English with
  `macos/Localization/*.json`.
- The shared crates are `rf-core`, `rf-archive` and `rf-nearby`. A change to a public type there touches Windows and Mac both.
  `community-fixes` changes only a test in `rf-core`.
- Two tests fail on the Windows PC for reasons of that PC or of upstream, not of these changes: the address bar test that expects no
  `Z:` drive, and `rf-glass`, which crashes when its tests run together (on clean upstream too).
- Nothing is pushed to `gelenmedya/rustyfiles`, and no further pull request or comment is sent, without the owner saying so.
