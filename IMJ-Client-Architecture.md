

<p align="center">
  <h1 align="center">IMJ Client-Architecture</h1>
  <p align="center">
    General documentation on the Client-structure of the IMJ project
  </p>
</p>

## Introduction
This project built for The Israel Museum, Jerusalem (IMJ).


### Client API
<b>Production:</b>
<a href="https://www.yisraelbar.xyz">https://www.yisraelbar.xyz</a><br>
<b>Local:</b>
<a href="http://localhost:3001">http://localhost:3000</a>


### Server API
<b>Production:</b>

> <ol><li>Rest: <a href="https://rest-api.yisraelbar.xyz">https://rest-api.yisraelbar.xyz</a></li><li>WebSocket: <a href="wss://ws-api.yisraelbar.xyz">wss://ws-api.yisraelbar.xyz</a></li></ol>


<b>Local:</b>
> <ol><li>Rest: <a href="http://localhost:3001">http://localhost:3001</a></li><li>WebSocket: <a href="ws://localhost:3020">ws://localhost:3020</a></li></ol>


<b>  Server Git Repository <a href="https://github.com/yisrael35/rest_imj">https://github.com/yisrael35/rest_imj</a></b>

 
The project goal is a Management events system for IMJ.
 

## Download and Launch the project
Step 1) Clone the project - `git clone https://github.com/yisrael35/react_imj.git`

Step 2) create .env by - `./_env` 

Step 3) Install all the dependencies - `npm i`


## The main folder structure
> The app starts at the entry point that is `index.js`, where we render the `<App/>`

- Main files and Folders:
- App.js contains all the routes to the main pages
- src/pages/ contain all the main pages
- src/pages/Home.js The main page of the events
- src/redux/ contain the store and all redux file, and all calls to BackEnd happens in "action" files
- src/services/ init a web-worker thats init a WS the BackEnd (Register to get events - Design patterns observer)


## Routing information
 The main routes are:

 <ol>
  <li> Login - NOT private </li>
  <li> TwoFaVerification - NOT private </li>
  <li> ResetPassword/:token - NOT private </li>
  <li> ForgotPassword - NOT private</li>
  <li> Home </li>
  <li> Register </li>
  <li> Users </li>
  <li> Bids </li>
  <li> Events </li>
  <li> Reports </li>
  <li> CreateBid </li>
  <li> ProfileSettings </li>
  <li> Clients </li>
  <li> Suppliers </li>
</ol>


## Login  

There are 3 type of users:

1. Admin - all permissions
2. user - all actions except users
3. guest - can view just the main screen

- All calls to the BackEnd - REST/WS done by token thats you get in the login

> You can get and learn more about token <a href="https://wiki-imj.herokuapp.com/en/Backend/auth"> Here </a>



## WS
### WS connetion setup and structure
WS connection is built based on the external package "workerize-loader": "^1.3.0".

The main setup can be seen in "/src/services/index.js" and "src/services/websocket.js".


### WS management 
After you get a token in the Login page you being transfer to Home page `./src/pages/Home.js` 
We call to the web-worker: `import workerInstances from '../services'`
After that we calling in useEffect to init the ws: 
```js
  useEffect(() => {
    workerInstances.init_ws({ token })
  }, [])
```
And in order to message that are coming form the WS:
```js
 useEffect(() => {
    const receiveData = (message) => {
      if (message?.data?.type === 'events' && !message?.data?.error) {
        const response = { ...message.data }
        dispatch(action_home.set_events(response.content))
      } else {
        // const response = { ...message.data }
      }
    }
    workerInstances.addEventListener('message', receiveData)
    return () => {
      workerInstances.removeEventListener('message', receiveData)
    }
  }, [])
```