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

1. Edit the Homebrew formula in the [`homebrew-tap`](https://github.com/mas-cli/homebrew-tap/blob/master/Formula/mas.rb) repository.
   1. Update the `tag` field with the same tag name you created above.  
      Example: `tag:      "v1.8.1",`
   1. Update the `revision` field with the hash that the tag points to. Use command: `git rev-list -n 1 v1.8.1`  
      Example: `revision: "23a36b4555f5625fe29915b31b8b101064452dca"`
   1. Update the `root_url` field with the new tag.  
      Example: `root_url "https://github.com/mas-cli/mas/releases/download/v1.8.1"`
   1. Commit your change and push it to GitHub.
1. Run the `script/bottle` script. This generates bottles for the custom tap.
1. Update the hashes in [`homebrew-tap`](https://github.com/mas-cli/homebrew-tap/blob/master/Formula/mas.rb) repository with the output of `shasum -a 256 .build/bottles/mas-*.bottle.tar.gz`.
1. Edit the release on GitHub and upload the `.build/bottles/mas-*.bottle.tar.gz` assets for the custom Homebrew tap.

Note that during this process, until it is completed, users of the custom tap will be unable to install or update from bottles. Care should be taken to complete the process as quickly as reasonable.

# MacPorts

* TBD. Currently maintained by a [third party](https://ports.macports.org/port/mas/).

# Installer Package

1. Fetch the new release tag from GitHub: `git fetch --tags`
1. Run the `script/version` script.
   - This will update the generated `Sources/MasKit/Package.swift` file (not tracked in git).
   - Run `swift run mas version` to validate.
1. Run the `script/build_artifacts` script.
   - This generates the `.build/mas.pkg` installer package
1. Edit the release on GitHub and upload the `.build/mas.pkg` asset.