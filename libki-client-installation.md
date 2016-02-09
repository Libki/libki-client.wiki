# Libki Kiosk Management System Client
## [ Linux ]

In order to use the libki client on Linux, you must compile it from source. This is a novice friendly method of doing that. It may not be the most efficient way! If created on a 64bit machine, it will not work with a 32bit machine and vice versa.

### Compilation:

1. Download a copy of the libki client source. Either use git: “git clone https://bitbucket.org/libki-kms/libki-client.git”. If you don't feel comfortable doing that, you can also grab a zip file from the overview page.
2. Install a program called “qt creator”. It should be available in your distributions repository.
3. Open qt creator, then select “Open File or Project” from the file menu.
4. Select the “Libki.pro” file in the source folder you have just downloaded.
5. Select “Build Project Libki” from the build menu.
6. Copy the “libkiclient” file from the debug folder that was created in the same directory as the libkiclient source folder. With this file you can progress to the installation. 

### Installation: 

* NOTE: To have an operational client, you must have a working libki server setup and its details.

1. Copy the libki client /usr/local/bin
2. Make the file executable: “chmod +x /usr/local/bin/libkiclient”.
3. Install the required packages:
* Ubuntu/Debian: 
1. sudo apt-add-repository ppa:ubuntu-sdk-team/ppa
2. sudo apt-get update
3. qt5-default qttools5-dev-tools libqt5webkit5-dev libqt5script5

* NOTE: These may not be all the required packages. Remember libki uses qt5 now.
4. Create the Libki ini file and put it somewhere it can be read. This archive includes an example.ini file. Edit it and place it in one of the following areas:
* $HOME/.config/Libki/Libki Kiosk Management System.ini 
* $HOME/.config/Libki.ini
* /etc/xdg/Libki/Libki Kiosk Management System.ini
* /etc/xdg/Libki.ini

* NOTE: Set no_passwords=1 to no_passwords=0 if you have password authentication.

### Starting on Login:

There are a number of ways to approach this. Some are reflective of the environment libki is being run from.
1. By adding Libki to the list of startup programs. This is dependent of your desktop environment.
* XFCE: navigate to the system settings. Then select “Sessions and Startup”, “Application Autostart”. Press the “+” key, add the name, description and location of the libki client (“/usr/local/bin/libkiclient”).
* [Unity](http://askubuntu.com/questions/48321/how-to-start-applications-at-startup-automatically)
* [GNOME](http://gnomeshell.wordpress.com/2011/08/28/manage-the-startup-applications/)
* MATE should be the same as GNOME shell.
* [KDE](http://itg.chem.indiana.edu/inc/wiki/software/168.html)
2. Set the program to run on login. One way is to create a .desktop file for the program in the autostart directory ($HOME/.config/autostart). 


## [ Windows ]

### Installation: 

* NOTE: To have an operational client, you must have a working libki server setup and its details.

1. Login to the intended user you want to install libki for. My advice is to create a standard user, not an administrator as users could cause trouble with elevated permissions.
2. Download the latest version of the compiled client. It should be available in the downloads page of the libkiclient bitbucket. As of writing its: https://bitbucket.org/libki-kms/libki-client/downloads/Libki_Client_2.0.1.0_(13.11_Fry)_Installer.exe
3. Run the installer executable. Make sure it is being run as an administrator. It will prompt you to enter the administrator password and possibly the user name (not the current users password). 
4. Press “Next” after the welcome screen.
5. Enter the client name and the client location. The client name should be specific to the machine. This way you can identify it via the administration panel. The client location is also used to aid identification of machines. For example you could use the name “lib_desktop01” and “east wing library”. Press “Next” when you are done.
6. The installer with allow you to enter the server address and the server port. The address refers to the IP of the server. CAN THIS BE AN EXTERNAL IP ADDRESS? On most Linux servers, you should be able to determine the local IP using the “ifconfig” command. The server port refers to the port the libkiserver is listening on. By default it should be 8080. Press “Next” when you are done.
* NOTE: You can confirm the address by navigating to the server address and the port separated by a colon in your web browser i.e. 192.168.1.10:8080. If it returns the libki web page, those are the right values.
7. This page will ask for the libki install location. Program files should be fine for the majority of users. Press “Next” when you are done.
8. The next screen will show you the install location, and ask you to confirm the install. Press “Install” to start the installation.
9. The installer will complete and a check-box will be selected. This check-box is for a desktop locker password. A desktop locker password allows you to unlock libki and access the desktop with the key combination “cntrl + alt + shift + l”. Keep it selected if you want to enable this.
10. Press “Finish”. The installer will close, and a prompt will pop up allowing for a password to be entered. This password should be something unique and not obvious. Keep in mind this is not a substitute for other forms of protection for the machine.
11. You should have a working client! Run the application and login to test. You will need to have created a user already.
12. Libki should start automatically on reboot. You will also need to setup a a way of blocking keys to stop users alt-tabing, cntrl-alt-deleting etc.


*By Christopher Vella*
*Commissioned by "Calyx":http://www.calyx.net.au*
!http://www.calyx.net.au/media/calyx-logo-opac.png(Calyx Logo)!
