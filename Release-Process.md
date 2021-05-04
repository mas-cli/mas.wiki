# GitHub

1. Decide on the new version (semver)
1. Edit the "Draft" release
  - Set the tag name using the format: "v<version>" (e.g. "v1.2.3")
  - Set the release title using the format: "v<version>: <emoji?> <subject>" (e.g. "v1.8.1: 📼 Fix outdated & upgrade commands")
1. Click the "Publish release" button

# Local Terminal

1. Pull new tag from mas repo
1. Run the `script/version` script.
  - This will update the generated `Sources/MasKit/Package.swift` file (not tracked in git).
  - Run `swift run mas version` to validate.
