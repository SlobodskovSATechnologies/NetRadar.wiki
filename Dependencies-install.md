# Preparations
## Windows
First and most importantly, when building a project on Windows, you must create an environment variable in PATH with the value "libs", which points to a directory with manually installed libraries. Without this, you will have to edit the solution/project yourself for proper compilation.  
And remember that it only works after a reboot.  

## Unix
You just need create two dirs:
```ssh
/home/username/libs
/home/username/projects
```  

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
The first option is the library's official website. Go to the website of a [specific version](https://www.boost.org/releases/1.91.0/) of the library or the [latest current](https://www.boost.org/releases/latest/) version. We will see the following window:  
![alt](https://github.com/SlobodskovSATechnologies/NetRadar/blob/main/github/wiki/Boost_website.png)

The second one is a [project page](https://github.com/boostorg/boost/releases) on GitHub with releases that are actually no different. However, I note that releases on GitHub can be downloaded marked "nodocs", they are much smaller in size.  

The next step is to unpack the resulting archive into a pre-prepared "libs" folder (see the beginning of the article).  
let's assume that we did everything right, then we will see the following path in the explorer (for example):
```sh
C:\Projects\Software\libs\boost_1.91.0
```
In order for the project to pull up everything without additional tinkering, rename the folder to a simple "boost" and ... ready!  
We need this result:
```sh
C:\Projects\Software\libs\boost
```

## Unix
The easiest way is via [github](https://github.com/boostorg/boost/releases). Go to the directory and download the archive from the list of releases (it is recommended to download "nodocs" archives, without documentation):  
```sh
cd /home/username/libs
wget https://github.com/boostorg/boost/releases/download/boost-1.91.0-1/boost-1.91.0-1-b2-nodocs.tar.gz
```
The next step is to unpack the archive and cleanup:  
```sh
tar -xzvf boost-1.91.0-1-b2-nodocs.tar.gz && rm boost-1.91.0-1-b2-nodocs.tar.gz
```
The last step is to rename the boost folder, deleting the version indication:  
```sh
mv ./boost-1.91.0-1 ./boost
```