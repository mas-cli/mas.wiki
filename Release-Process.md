# GitHub

1. Decide on the new version using [Semantic Versioning](https://semver.org)
1. Edit the ["Draft" release](https://github.com/mas-cli/mas/releases)
   - Set the tag name using the format: `v<version>` (e.g. `v1.2.3`)
      - This is harder now since GitHub will automatically generate a tag like "untagged-4cd67b0c4b7042a7bd7d"
   - Set the release title using the format: `v<version>: <emoji?> <subject>` (e.g. `v1.8.1: 📼 Fix outdated & upgrade commands`)
1. Click the "Publish release" button

# Installer Package

1. Pull the new tag from mas repo
1. Run the `script/version` script.
   - This will update the generated `Sources/MasKit/Package.swift` file (not tracked in git).
   - Run `swift run mas version` to validate.
1. Run the `script/build_artifacts` script.
   - This generates the `.build/mas.pkg` installer package
1. Edit the release on GitHub and upload the `.build/mas.pkg` asset.

# Homebrew ([custom tap](https://github.com/mas-cli/homebrew-tap))

1. Edit the Homebrew formula in [`Formula/mas-tap.rb`](https://github.com/mas-cli/homebrew-tap/blob/master/Formula/mas-tap.rb)
   1. Update the `tag` field with the same tag name you created above.  
      Example: `tag:      "v1.8.1",`
   1. Update the `revision` field with the hash that the tag points to. Use command: `git rev-list -n 1 v1.8.1`  
      Example: `revision: "23a36b4555f5625fe29915b31b8b101064452dca"`
   1. Update the `root_url` field with the new tag.  
      Example: `root_url "https://github.com/mas-cli/mas/releases/download/v1.8.1"`
1. Run the `script/bottle` script. This generates bottles for the custom tap.
1. Update the hashes in `Formula/mas-tap.rb` with the output of `shasum -a 256 .build/build/mas-*.bottle.tar.gz`.
1. Edit the release on GitHub and upload the `.build/build/mas-*.bottle.tar.gz` assets for the custom Homebrew tap.

# Homebrew ([core](https://github.com/Homebrew/homebrew-core))

1. Edit the Homebrew formula in [`Formula/mas.rb`](https://github.com/Homebrew/homebrew-core/blob/master/Formula/mas.rb)
   1. Update the `tag` field with the same tag name you created above.  
      Example: `tag:      "v1.8.1",`
   1. Update the `revision` field with the hash that the tag points to. Use command: `git rev-list -n 1 v1.8.1`  
      Example: `revision: "23a36b4555f5625fe29915b31b8b101064452dca"`
1. Create a pull request with your change, following the Homebrew [contribution guidelines](https://github.com/Homebrew/homebrew-core/blob/HEAD/CONTRIBUTING.md).

# MacPorts

* TBD. Currently maintained by a [third party](https://ports.macports.org/port/mas/).