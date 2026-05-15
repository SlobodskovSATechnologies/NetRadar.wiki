# Windows
First and most importantly, when building a project on Windows, you must create an environment variable in PATH with the value "libs", which points to a directory with manually installed libraries. Without this, you will have to edit the solution/project yourself for proper compilation.  
And remember that it only works after a reboot.  

# Unix
???  

# OpenSSL
## Windows
Open a terminal (CMD or PowerShell) and type the following:
```sh
winget search OpenSSL
```
After a short wait, you will see something like the following:
```sh
-------------------------------------------------------------------------------------
OpenSSL              ShiningLight.OpenSSL.Dev       4.0.0                    winget
FireDaemon OpenSSL 3 FireDaemon.OpenSSL             4.0.0.1 Command: openssl winget
OpenSSL Light LTS    ShiningLight.OpenSSL.LTS.Light 3.5.6   Command: openssl winget
OpenSSL Light        ShiningLight.OpenSSL.Light     4.0.0   Command: openssl winget
FireDaemon Lozenge   FireDaemon.FireDaemonLozenge   3.1.3   Tag: openssl     winget
Stunnel              MichalTrojnara.Stunnel         5.78    Tag: openssl     winget
```
We need a package with a prefix."Dev", because only this package contains the library itself and its compiled binary files. Other packages contain mostly openssl.exe with minor differences. Actually, in our case, we need a package called "ShiningLight.OpenSSL.Dev". So we continue with the following command:
```sh
winget install ShiningLight.OpenSSL.Dev
```
Then, after waiting for the download for some time, the classic installer will start, which will only ask you for administrator rights.  
Congratulations! The library is installed and ready for use.

## Unix
Let's start with the classics:
```sh
sudo apt update && sudo apt upgrade -y
```
And immediately, the next step is to install the OpenSSL library and application:
```sh
sudo apt install openssl libssl-dev
```
You're beautiful!

# Boost
## Windows
Go to the official website of a [specific version](https://www.boost.org/releases/1.91.0/) of the library or the [latest current](https://www.boost.org/releases/latest/) version. We will see the following window:  
![alt](url)

## Unix
//TODO