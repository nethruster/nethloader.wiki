# Setup and Installation

Nethloader consists of two parts: 
- A **_backend_**, which contains the core logic of the service and serves the API.
- A **_frontend_**, which connects to said backend and provides a web interface to consume the API to more easily manage the Nethloader instance.




## Setting up the backend
#### Requirements:
* `npm `or `yarn ` _**(recommended)**_
* `ffmpeg`
* A relational database

***
First of all, create a new file in `server/config/MACHINENAME.machine.config.json`, where you'll add the server config. 
Replace `MACHINENAME` by your machine hostname. Take `config.js` as the config model.

[Config documentation](https://github.com/nethruster/nethloader/wiki/Server-config)

Then, inside the `server/` folder, run the  following scripts in order:

#### Yarn
- `yarn` - Install and update dependencies. _**(only necessary once)**_
- `yarn setup` - Configure the server using the cli installer _**(only necessary once)**_
- `yarn start` - Start the server

#### NPM
- `npm install` - Install and update dependencies. _**(only necessary once)**_
- `npm run setup` - Configure the server using the cli installer _**(only necessary once)**_
- `npm run start` - Start the server


## Setting up the frontend

**Adjust the config**

**Change the language** _(optional)_

**Customze colors** _(optional)_

**Compile**

**Serve with nginx**


