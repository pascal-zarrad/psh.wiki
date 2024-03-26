## Linux
To run psh you need a Linux-based system that is compatible with zsh. In addition, currently only Debian based systems (Systems that support apt & dpkg) are supported.

The following requirements **should** be met to use psh:
* zsh is supported by your distribution
* In addition your system should support git, imagemagick, xclip, curl
* If there're dependencies that need to be installed: You have the permissions to use sudo
* Bash (or zsh) is installed on your system so you can run the psh script

You should be able to install psh on the following distributions without issues:
 * Arch Linux
 * Manjaro Linux
 * Ubuntu
 * Debian
 * PopOs!

Most things used by psh are available on a wide-range of versions of these distributions. This is why no specific version numbers have been added to the list above. You can always assume that the newest psh version is supported on current newest distribution version at time of the psh release.

## Windows
Though this tool is written using shellscripts that are designed for bash, this does not mean that Windows is not supported. If you have enabled the Windows Subsystem for Linux you're ready to go! The installation procedure is simillar to the one on native Linux. Please use **WSL2** when using psh.

Please check the above list of Linux distributions. psh should run in the WSL2 on the same distributions without issues as when running them native.

## macOS
macOS support is currently planned and in development.