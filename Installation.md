# How to install?


## For the server:

Step 1. Set up a computer with at least a network card and an internet card.

Step 2. Run `wget https://raw.githubusercontent.com/Basgamer999/backend-train-control/main/installer.lua && installer.lua` in the console.

Step 3. Follow the installer for what you want to set up.

Step 4. Run the program every program will be put in his own folder under home. For server this is /home/server, for locomotive controller this is /home/loco. 

Step 5. Make sure your loco and Redstone clients are running before you start the server, then press enter when all locomotives and Redstone controllers showed up.

## Options

Port: The port that gets opened on the wireless network for communication. This port has to be the same for the entire network to allow communication between all computers.

Pin: This is a pin code used to have 2 different networks not interfere with each other. The pin has to be the same on the entire network to show up. |

Currently, pin is not being used on the API ↔ server communication, so if you are not defining the modem ID they will interfere when searching for a server.

Name: Give the receiver a unique name to send to the server. Only works on locomotive or Redstone receivers.

## For the API:

Step 1. Set up a computer with at least a network card and an internet card.

Step 2. Run `wget https://raw.githubusercontent.com/Basgamer999/backend-train-control/main/api.lua`

Step 3. Require the library in your code: `local api = require("api")`

More info on the API, visit the API wiki page.