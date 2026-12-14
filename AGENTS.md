# NoteNyang releases

When the user asks for a new NoteNyang feature, carry the verified implementation through to a public GitHub release in [DalsamKim/obsidian-note-nyang](https://github.com/DalsamKim/obsidian-note-nyang) as part of the same task. Include pending fixes in that feature release and describe notable fixes in its notes. For a bug-fix-only or documentation-only task, keep the current version and leave tagging and publishing for the next feature release. Follow the user's explicit release instructions for the current task.

1. Check the current GitHub `main` and latest release. Verify the changed behavior in Obsidian where available, and check the bundle with `node --check main.js`.
2. Bump `manifest.json` to the next appropriate unused version for the feature. Use the same version for the release tag, without a `v` prefix.
3. Update `USER-GUIDE.ko.md` and `USER-GUIDE.en.md` where the change affects usage. Draft Korean and English release notes that describe what users can do and how to find the feature.
4. Commit the verified distribution files and guides to GitHub `main`. Use that commit for the tag. Publish a regular release with `main.js`, `manifest.json`, `styles.css`, `LICENSE`, the three upstream license files, and `THIRD-PARTY-NOTICES.txt` as assets.
5. Verify the published tag, version, and assets. Report the release URL and which platforms were tested. If the task includes updating an installed copy, sync the distribution files while preserving vault data and plugin settings.
