This project uses the [Commandant](https://github.com/Carthage/Commandant) framework to parse arguments and it also generates the `help` command output. You can use `mas help <command>` to see the options for any command.

```
$ mas help install
Install from the Mac App Store

(integer)
	app ID(s) to install

--force
	force reinstall

$ mas help uninstall
Uninstall app installed from the Mac App Store

(integer)
	ID of app to uninstall

--dry-run
	dry run
```

I'd love to see a script to auto-generate the shell completion files by parsing the `help` command output, but that should probably be in a separate PR.

Each command (in [MasKit/Commands/](https://github.com/mas-cli/mas/tree/master/MasKit/Commands)) has a type conforming to [`OptionsProtocol`](https://github.com/Carthage/Commandant/blob/master/Sources/Commandant/Option.swift#L20-L35) (usually at the end of the file) which is where arguments and flags are declared.

- `NoOptions` is pretty obvious. 
- [`Argument`](https://github.com/search?utf8=%E2%9C%93&q=Argument+repo%3Amas-cli%2Fmas+path%3AMasKit%2FCommands+language%3ASwift&type=Code&ref=advsearch&l=Swift&l=) declares positional arguments
- [`Switch`](https://github.com/search?utf8=%E2%9C%93&q=Switch+repo%3Amas-cli%2Fmas+path%3AMasKit%2FCommands+language%3ASwift&type=Code&ref=advsearch&l=Swift&l=) is for boolean flags where `key` is the `--long` form and `flag` is the short `-l` form (if non-nil)
- [`Option`](https://github.com/search?utf8=%E2%9C%93&q=Option+repo%3Amas-cli%2Fmas+path%3AMasKit%2FCommands+language%3ASwift&type=Code&ref=advsearch&l=Swift&l=) is a `--named argument`
