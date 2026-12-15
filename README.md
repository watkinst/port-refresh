# Port Refresh

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Shell: Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)
![Platform: macOS](https://img.shields.io/badge/Platform-macOS-lightgrey?logo=apple)

A bash script that updates MacPorts, upgrades outdated ports, and optionally reclaims disk space.

## Motivation
Creating an easy way to keep MacPorts and everything installed with it up-to-date. It is the MacPorts counterpart to [Brew Refresh](https://github.com/watkinst/brew-refresh).

## Requirements
- macOS
- [MacPorts](https://www.macports.org). If it isn't installed in the default `/opt/local`, its `bin` directory must be on your `PATH`
- An account that can use `sudo`

MacPorts still works on Intel Macs, which Homebrew no longer supports. Some ports may be built from source, which can be slow. If you use an Apple silicon Mac and prefer [Homebrew](https://brew.sh), see [Brew Refresh](https://github.com/watkinst/brew-refresh) instead.

## Installation
1. Clone this repository and open its directory in a terminal.
1. Link the script into `/usr/local/bin`, which is on the default macOS `PATH`:

   ```bash
   sudo mkdir -p /usr/local/bin
   sudo ln -s "$PWD/portRefresh" /usr/local/bin/portRefresh
   ```

Because this is a link, running `git pull` in the repository also updates the installed script.

## Usage
Run `portRefresh` from any directory, without `sudo`. The script asks for your password when it needs it. This will:
  - Update MacPorts and its list of available ports
  - Upgrade all outdated ports

If any step fails, the script stops and exits with a non-zero status.

### Optional Arguments

- `-h | --help` - Display help
- `-v | --verbose` - Show detailed output
- `-c | --cleanup` - Run `port reclaim` afterwards, which finds files and ports you no longer need

Short flags can be combined, as in `portRefresh -vc`.

## License
[MIT License](LICENSE)
