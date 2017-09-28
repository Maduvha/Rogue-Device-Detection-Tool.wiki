![sysarch](https://github.com/Maduvha/Rogue-Device-Detection-Tool.git/sysarchi.png)Welcome to the Rogue-Device-Detection-Tool wiki!

# **Rogue-Device-Detection-Tool (RDDT)**

The RDDT is a network scanning tool that scans the network identifying all connected devices on the network.
The tool was fully developed on a machine using Windows 7 operating system. 

## _**Getting Started**_

## _**Framework Used**_
* Python Django

## _**Technologies Used**_
* [Pycharm] (https://www.jetbrains.com/pycharm/download/#section=windows)
* [Nmap] (https://nmap.org/book/inst-windows.html)
* [PHP] (https://www.sitepoint.com/how-to-install-php-on-windows/) 
* [Python] (https://github.com/BurntSushi/nfldb/wiki/Python-&-pip-Windows-installation)
* [XAMMP] (https://www.apachefriends.org/download.html)
* [Sigma.js] (http://sigmajs.org/)

## _**Download Source Code**_
* [RDDT Source Code](https://github.com/Maduvha/Rogue-Device-Detection-Tool.git)

## _**System Architecture**_
* [System Architecture Image](https://github.com/Maduvha/Rogue-Device-Detection-Tool/blob/master/sysarchi.png)

The application layer represents the RDDT’s interface which will be used to display the device details, allowing a user to add a device and viewing the network topology. The business layer controls the communication between the application layer and the database access layer. This allows for sending and retrieving data between the application layer and the data access layer. The data access layer displays the database wherein the all information is stored and retrieved from.

## _**System Usage Architecture**_
* [System Usage Architecture Image](https://github.com/Maduvha/Rogue-Device-Detection-Tool/blob/master/sysusage.png)

Upon execution of the command, data that has been generated will be displayed onto the terminal and an xml file will be generated. The data that is generated and displayed is simultaneously stored onto the database. The user will be able to view the data that has been generated on the RDDT web page. A user will be able to add a device manually on the web page.


## _**System Activity Diagram**_
* [System Activity Image](https://github.com/Maduvha/Rogue-Device-Detection-Tool/blob/master/sysart.png)

This figure identifies the functions and processes that occur during the functioning of the system. These functions include scanning the network, saving data into xml file, storing and retrieving data from that database and the requests and responses made to and from the RDDT webpage.

## _**Basic Usage**_

The following represents the execution of commands and scripts that are used to run the RDDT.

* Execute Manager Script
This script will render a url link that can be used to access the web interface.

`$python manage.py runserver`

* Execute Scan Network Script 
This script stores a devices information onto an xml file.

`$python ScanNetwork.py`

* Execute Devices Script
This script stores device name and device status (Offline/Online).

`$python devices.py`

* Execute Port Scanner Script
This script scans the ports that are open on a device.

`$python portscanner.py`

* Execute Create Json Script
This script creates a json that is used to display the network topology.

`$python createjson.py`

## _**Script Execution Sequence**_

The following section gives a representation of how the scripts are executed in sequential form.

1. `$python manage.py runserver`
2. `$python ScanNetwork.py`
3. `$python devices.py`
4. `$python portscanner.py`
5. `$python devices.py`
6. `$python createjson.py`

