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

## Step 4 - Running Linux shell commands on Window 10
* Press the Windows icon, type `Xming` and click on the `Xming` icon. Allow the access through the firewall if necessary.
* Press the Windows icon, type `Ubuntu` and click on the `Ubuntu 18.04 LTS` icon. A new prompt window will pop-up.
* On the terminal window, you can type the commands to install [OpenModelica and SolarTherm](https://github.com/SolarTherm/SolarTherm/wiki/Building-SolarTherm)