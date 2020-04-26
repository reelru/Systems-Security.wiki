# Yubikey on Ubuntu Desktop 20.04 (Focal Fossa)

## Sources

[Yubikey Guide](https://support.yubico.com/support/solutions/articles/15000011356-ubuntu-linux-login-guide-u2f)

## Preparation

You will need a compatible yubikey, I am using a Security Key from yubico, although most yubikeys will work. 

Once you have Ubuntu installed, you will need to enabled the Yubico PPA by running the command `sudo apt-get install libpam-u2f`

## Installation and Configuration

To begin, enter your yubikey into your computer and enter the following commands:
```sh
mkdir ~/.config/Yubico
pamu2fcfg > ~/.config/Yubico/u2f_keys
```
