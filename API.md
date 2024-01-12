# Getting started
Make sure to get the `api.lua` file in your project directory first
### Example code:
```lua
local api = require("api") --Call the api
api.connect(port,id[optional]) --Make a connection to the server specified on the port.
api.horn(1) --Simple example. Makes train 1 horn.
```

# Arguments

### api.connect(port, id[optional])
Makes a connection to a server. If no ID is specified, it broadcasts on that port to get the modem server ID.
This will be saved for further use, so this is the first function you are required to call before using the API.
***
### api.getAllLocs()
Returns all locomotives that the server currently has. Returns an array.
***
### api.info(id)
Returns an array of information of the locomotive with his ID.
***
### api.consist(id)
***
### api.getTag(id)
Returns the tag of the locomotive as a string.
***
### api.setTag(id, tag)
Set the tag of the locomotive which can be retrieved with api.getTag()
***
