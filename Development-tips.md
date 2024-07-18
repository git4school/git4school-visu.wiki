* To avoid having to authenticate each time you compile, retrieve your token using a `console.log` and then write it in the _authService.ts_ file where you declare the _token_ variable.
* To compile for the first time, you need to use **Node 16** (I recommend using _NVM_ to change version if necessary) and follow the steps below:
  * `npm install --global yarn` to install yarn
  * `yarn` to install all the dependencies
  * `yarn run start` to start the server