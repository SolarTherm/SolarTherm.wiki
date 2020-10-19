To run SolarTherm on Windows, the following steps should be followed:

## Step 1 - Enable the Windows Subsystem for Linux (WSL)
* Go to **Control Panel** and search for **Turn Windows features on or off**

[[https://github.com/solartherm/solartherm/blob/master/doc/img/WSL-00.PNG|alt=Screenshot]]
* At the Windows Features pop up screen, locate and thick **Windows Subsystem for Linux**. To enable the feature, click **OK**

[[https://github.com/solartherm/solartherm/blob/master/doc/img/WSL-04.PNG|alt=Screenshot]]
* Wait until the installation is complete and click on **Restart Now**

[[https://github.com/solartherm/solartherm/blob/master/doc/img/WSL-06.PNG|alt=Screenshot]]

## Step 2 - Download and Install a Linux Distribution from Windows store 
* Open Microsoft Store page and search for **Ubuntu 18.04 LTS**. When the link opens, click **Get**.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/ubuntu-01.PNG|alt=Screenshot]]

* Wait until Ubuntu is downloaded.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/ubuntu-02.PNG|alt=Screenshot]]

* When the installation is complete. Click on **Launch**. Linux installation will start.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/ubuntu-04.PNG|alt=Screenshot]]
* When prompted, type a username. Then press enter.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/ubuntu-05.PNG|alt=Screenshot]]
* At the password prompt, type a password for the previous user and press enter. Then retype the password and press enter again.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/ubuntu-06.PNG|alt=Screenshot]]

* Type `exit` to close the prompt window.

## Step 3 - Download and install Xming
* Download Xming from https://sourceforge.net/projects/xming/
* Run the installer and follow the steps. When the installation is complete, click on Finish.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/xming-07.PNG|alt=Screenshot]]

* If you are running Xming for the first time, allow the access through the firewall by clicking on **Allow access**

[[https://github.com/solartherm/solartherm/blob/master/doc/img/xming-08.PNG|alt=Screenshot]]

* If Xming is not running, press the Windows Icon and then type `Xming` and click on the Xming icon.

## Step 4 - Download and set-up Visual Studio Code (Optional)
* Download Visual Studio Code from https://code.visualstudio.com/ 
* Run the installer and follow the steps. When the installation is complete, click on Finish.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/visual-studio-07.PNG|alt=Screenshot]]
* Open Visual Studio Code and from the **View** menu, click on **Extensions**

* Search and install the **REMOTE - WSL** extension.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/ubuntu-07.PNG|alt=Screenshot]]
* After the installation is complete, from the **View** menu click on **Command Palette...**

* On the command palette, type `REMOTE-WSL` and click on **REMOTE-WSL: New Window**.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/vscode-remote-command-palette.png|alt=Screenshot]]

* The Remote-WSL extension splits VS Code into a **client-server** architecture, with the **client** (the user interface) running on your Windows machine and the **server** (your code, Git, plugins, etc) running remotely.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/ubuntu-11.PNG|alt=Screenshot]]

* From the **Terminal** menu click on **New Terminal** to open a Terminal window in Visual Studio Code. Launch Xming if it is not running already.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/ubuntu-12.PNG|alt=Screenshot]]

* From this point follow the steps from the page [Building SolarTherm](https://github.com/SolarTherm/SolarTherm/wiki/Building-SolarTherm) to install OpenModelica and SolarTherm in the **server**.