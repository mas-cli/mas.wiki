# GitHub

1. Decide on the new version using [Semantic Versioning](https://semver.org)
1. Edit the ["Draft" release](https://github.com/mas-cli/mas/releases)
   - Set the tag name using the format: `v<version>` (e.g. `v1.2.3`)
      - This is harder now since GitHub will automatically generate a tag like "untagged-4cd67b0c4b7042a7bd7d"
   - Set the release title using the format: `v<version>: <emoji?> <subject>` (e.g. `v1.8.1: 📼 Fix outdated & upgrade commands`)
1. Click the "Publish release" button

# Homebrew ([core](https://github.com/Homebrew/homebrew-core))

1. After creating the tagged release in GitHub, `brew bump-formula-pr mas --tag=v1.8.1`.

# Homebrew ([custom tap](https://github.com/mas-cli/homebrew-tap))

1. Tap the custom tap: `brew tap mas-cli/tap`
1. Edit the custom tap formula at `$HOMEBREW_PREFIX/Library/Taps/mas-cli/homebrew-tap/Formula/mas.rb`.
   1. Update the `tag` field with the same tag name you created above.  
      Example: `tag:      "v1.8.1",`
   1. Update the `revision` field with the hash that the tag points to. Use command: `git rev-list -n 1 v1.8.1`  
      Example: `revision: "23a36b4555f5625fe29915b31b8b101064452dca"`
   1. Update the `root_url` field with the new tag.  
      Example: `root_url "https://github.com/mas-cli/mas/releases/download/v1.8.1"`
1. Run the `script/bottle` script. This generates bottles for the custom tap.
1. Update the hashes in the formula with the output of `shasum -a 256 .build/bottles/mas-*.bottle.tar.gz`.
1. Edit the release on GitHub and upload the `.build/bottles/mas-*.bottle.tar.gz` assets for the custom Homebrew tap.
1. Commit your changes in `$HOMEBREW_PREFIX/Library/Taps/mas-cli/homebrew-tap` and push to GitHub.
1. Optionally, untap the custom tap and reinstall the core `mas` bottle: `brew untap mas-cli/tap && brew install mas`

# MacPorts

* TBD. Currently maintained by a [third party](https://ports.macports.org/port/mas/).

# Installer Package

1. Fetch the new release tag from GitHub: `git fetch --tags`
1. Verify that `script/version` shows the new version.
   - This will update the generated `Sources/MasKit/Package.swift` file (not tracked in git).
1. Run the `script/build_artifacts` script.
   - This generates the `.build/mas.pkg` installer package
1. Edit the release on GitHub and upload the `.build/mas.pkg` asset.