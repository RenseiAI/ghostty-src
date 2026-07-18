# Rensei Ghostty source mirror

This public repository records the exact Ghostty source used to build Rensei's vendored `GhosttyKit.xcframework`.

The default `main` branch is intentionally governance-only. The only authorized upstream input for Parcel 3 is:

- upstream: <https://github.com/ghostty-org/ghostty>
- commit: `35e1a0160c4f6797e1bb1ef8e7a2b8c6b114ab58`
- upstream tree: `1eabd8439eb5a5a93941d03c79f244d916a538f4`

The exact upstream commit is preserved without rewriting on a dedicated mirror branch. A separate feature branch imports that pinned tree for review. Do not infer a Ghostty release tag, follow a moving branch, or use this repository for the existing `RenseiAI/ghostty` theme files.

No binaries, Git tags, or GitHub Releases are published from this repository.
