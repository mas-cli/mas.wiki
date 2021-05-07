# GitHub

1. Decide on the new version using [Semantic Versioning](https://semver.org)
1. Edit the ["Draft" release](https://github.com/mas-cli/mas/releases)
   - Set the tag name using the format: `v<version>` (e.g. `v1.2.3`)
   - Set the release title using the format: `v<version>: <emoji?> <subject>` (e.g. `v1.8.1: 📼 Fix outdated & upgrade commands`)
1. Click the "Publish release" button

# Build

1. Pull the new tag from mas repo
1. Run the `script/version` script.
   - This will update the generated `Sources/MasKit/Package.swift` file (not tracked in git).
   - Run `swift run mas version` to validate.
1. Run the `script/build` script.
   - This generates the `.build/apple/Products/Release/mas` binary
1. Run the `script/archive` script.
   - This generates the `.build/mas.zip`file
1. Run the `script/package` script.
   - This generates the `.build/mas.pkg` installer package

# Homebrew

1. Update the Homebrew formula in `Homebrew/mas*.rb`
   1. Update the `tag` field with the same tag name you created above.  
      Example: `tag:      "v1.8.1",`
   1. Update the `revision` field with the hash that the tag points to. Use command: `git rev-list -n 1 v1.8.1`  
      Example: `revision: "23a36b4555f5625fe29915b31b8b101064452dca"`
1. Commit the changes to the Homebrew formula into a new topic branch. This will serve as a reference as you update Homebrew.


