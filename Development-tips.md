* **Authentication (Optional):** To avoid authenticating on every build, you can store a _Personal Access Token_ in your browser's local storage. Open your browser's developer console and run:
```javascript
localStorage.setItem('dev_github_token', '<YOUR_PERSONAL_ACCESS_TOKEN>')
```
> ⚠️ Note: Git4School only reads this token from your local storage for development convenience, it is never stored externally.

* **First-time Setup:** Ensure you are using Node 16 (we recommend using [nvm](https://github.com/nvm-sh/nvm) to manage Node versions). Then, run the following commands:
  * `nvm use 16` if you use nvm
  * `npm install --global yarn` to install yarn
  * `yarn` to install all the dependencies
  * `yarn start` to start the server