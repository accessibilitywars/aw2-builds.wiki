`chatr` is a command-line tool (written in Rust) that translates gw2 build template chat codes into custom website markup used by the Accessibility Wars Too site.

chatr accesses the gw2 api, so internet access is required.

## Installation

Download the latest version from [the releases page](https://github.com/accessibilitywars/chatr/releases) for windows, or [build it yourself with cargo](https://github.com/accessibilitywars/chatr#dev-setup-on-fresh-machine) on any platform.

Run it on commandline with a chat code, as follows

`c:\whatever> chatr "[&DQMGKiYaHT4oAQAAkwEAAI4BAAAiAQAAiQEAAAAAAAAAAAAAAAAAAAAAAAA=]"`
  
_Note that chat codes must be quoted on command-line because of the special characters_

Paste the output into a build. Build examples can be seen in the `docs/_posts` directory of this repository.

---

_Bonus for old school vim nerds, issuing the following command will conveniently insert the markup directly into the file (assuming chatr is in your PATH):_

`:read! chatr '[&DQMGKiYaHT4oAQAAkwEAAI4BAAAiAQAAiQEAAAAAAAAAAAAAAAAAAAAAAAA=]'`