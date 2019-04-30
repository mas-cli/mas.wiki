The mas repo contains has a copy of the tool's Homebrew formula so that revisions to the formula can get added as part of a normal PR. Eventually, I hope to automate the formula updates from these source files:

- [`mas.rb`](https://github.com/mas-cli/mas/blob/master/Homebrew/mas.rb) - a copy of our [core formula](https://github.com/Homebrew/homebrew-core/blob/master/Formula/mas.rb)
- [`mas-tap.rb`](https://github.com/mas-cli/mas/blob/master/Homebrew/mas-tap.rb) - a copy of our [custom tap formula](https://github.com/mas-cli/homebrew-tap/blob/master/Formula/mas.rb) for older macOS support