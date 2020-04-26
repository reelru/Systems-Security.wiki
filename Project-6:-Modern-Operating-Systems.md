# Yubikey on Ubuntu Desktop 20.04 (Focal Fossa)

## Sources

[Yubikey Guide](https://support.yubico.com/support/solutions/articles/15000011356-ubuntu-linux-login-guide-u2f)

## Preparation

You will need a compatible yubikey, I am using a Security Key from yubico, although most yubikeys will work. 

Once you have Ubuntu installed, you will need to enabled the Yubico PPA by running the command `sudo apt-get install libpam-u2f`

## Installation 

To begin, enter your yubikey into your computer and enter the following commands:
```sh
mkdir ~/.config/Yubico
pamu2fcfg > ~/.config/Yubico/u2f_keys
```
## Configuration for sudo access

Completing this configuration will prevent users from running sudo commands unless their yubikey is plugged into the computer. 

```sh
sudo vim /etc/pam.d/sudo
```
add the line `auth       required   pam_u2f.so` after the line `@include common-auth`

## Configuration for login

Completing this configuration will prevent users from logging into the system without their yubikey.

```sh
sudo vim /etc/pam.d/gdm-password
```
add the line `auth       required   pam_u2f.so` after the line `@include common-auth`

