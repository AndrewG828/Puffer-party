---
name: verify
description: Build and test the Puffer Party iOS app. Use before calling any change done.
---

# Verify

`main` holds only a README. The app is on the unmerged branch `claude/epic-brahmagupta-7mltms`; on `main` there is nothing to build or run.

## On the app branch

Needs macOS with Xcode 15 or later and iOS 17+. Its README says the code has never been compiled.

1. After adding or removing Swift files, run `python3 scripts/generate_xcodeproj.py`. This runs on Linux too.
2. Open `PufferParty.xcodeproj` and choose a signing team.
3. Press `⌘U` to run `PufferPartyTests`.
4. Run on a simulator or device and drive the screen you changed.

The app talks to the live krillion.io backend, where real players are. Ask before running anything that joins a room, chats or submits answers.

Without a Mac, say the change is unbuilt and untested.
