HmoePioneer is a program on the Windows platform to protect your TCP packets from interference

We Stand Up for Internet Freedom

The program is based on [GhosTCP](https://github.com/macronut/ghostcp)
## download

The program and its source code are currently archived on GitHub, GitLab and Codeberg, see the project homepage for details
Download the packaged program under Release

### Please note that the program is divided into built-in and external download versions of WinDivert64.sys and WinDivert.dll. The two main built-in files are downloaded from the WinDivert project library through GitHub Actions. If you cannot trust the built-in version, please download the external download version , we ensure that the external download link comes from the official download source of the WinDivert project and decompress it

## use
Unzip the downloaded compressed package, find the StartUp.bat inside, and start the program through the script
The startup script will output the following:
```
1. Prepare necessary files
2. Start Hmoe Pioneer normally
3.Install HmoePioneer as your system service
4. Uninstall the system service of HmoePioneer
5.Start the system service of Hmoe Pioneer
6. Stop the system service of Hmoe Pioneer
7.Full install Hmoe Pioneer automatically
8. Exit
Please input your choice and press Enter:
```
### It needs to be explained here, if the downloaded version is the built-in version, there is no need to run the first step
After the startup is complete, you will see HmoePioneer in Console mode, which will take over all your traffic, divert according to the requirements of the configuration file, and protect TCP packets
This way, you can minimize HmoePioneer and enjoy your free internet