# BeamNG-MP-Server
The files required to host a BeamNG-MP server

# Contents
* [Setup](https://github.com/Starystars67/BeamNG-MP-Server/wiki/Setup)
* [Installation](https://github.com/Starystars67/BeamNG-MP-Server/wiki/Installation)
* [Launching The Server](https://github.com/Starystars67/BeamNG-MP-Server/wiki/Launching-The-Server)
* [Joining The Server](https://github.com/Starystars67/BeamNG-MP-Server/wiki/Joining-The-Server)

# Setup
### Port Forwarding
In order to allow others to connect, port forwarding must be enabled on ports **30813** and **30814**

# Installation
In order to properly run a server you are required to have Node.js, which can be found [Here](https://nodejs.org/en/). 

Once installed, download the BeamNG-MP-Server files and unzip them. In the folder, open a console and run the command "npm install"

Opening a console can be done by Shift + Right Clicking 

![](https://i.imgur.com/Lu6FYOd.jpg)

# Launching The Server
In the BeamNG-MP-Server folder, open a console and run the command "node index". Three ports should appear meaning that the server is ready to be connected to.

![](https://i.imgur.com/dY1t47Y.png)

# Joining The Server
When joining the server, users not on the host network must use the BeamNG-MP-Bridge application which can be downloaded [Here](https://github.com/Starystars67/BeamNG-MP-Bridge/releases/tag/v0.1.0-alpha).
***
In order to connect, users must input a port, and a player name. This is done through the UI app "Multiplayer" found in the BeamNG-MP mod which can be downloaded [Here](https://github.com/Starystars67/BeamNG-MP)
***
If the game is running on the host network, players must enter the port "30813" to the UI app.

If the game is running on a remote network, players must enter the port "4444" to the UI app.

