1. [method-override](https://www.npmjs.com/package/method-override) : Lets you use HTTP verbs such as PUT or DELETE in places where the client doesn't support it.

2. [csrf](https://www.npmjs.com/package/csrf) : Logic behind CSRF token creation and verification.

3. [csurf](https://www.npmjs.com/package/csurf) : Node.js CSRF protection middleware.
   * Requires either a session middleware or [cookie-parser](https://www.npmjs.com/package/csurf) to be initialized first.

4. [cookies](https://www.npmjs.com/package/cookies)  
   * Cookies is a node.js module for getting and setting HTTP(S) cookies. Cookies can be signed to prevent tampering, using [Keygrip](https://www.npmjs.com/package/keygrip). It can be used with the built-in node.js HTTP library, or as Connect/Express middleware.

5. [Keygrip](https://www.npmjs.com/package/keygrip) : 
   * Keygrip is a node.js module for signing and verifying data (such as cookies or URLs) through a rotating credential system, in which new server keys can be added and old ones removed regularly, without invalidating client credentials.

6. [cookie-session](https://www.npmjs.com/package/cookie-session) : Simple cookie-based session middleware.

7. [masterkey](https://www.npmjs.com/package/masterkey) : To safeguard your secrets in Azure Key Vault and have a better secret management workflow.

8. [rate-limiter-flexible](https://www.npmjs.com/package/rate-limiter-flexible) : limits number of actions by key and protects from DDoS and brute force attacks at any scale.

9. [express-session](https://www.npmjs.com/package/express-session)

10. [nvm](https://github.com/creationix/nvm) : Node Version Manager - Simple bash script to manage multiple active node.js versions

* Run any arbitrary command in a subshell with the desired version of node:
```
nvm exec 8.12.0 ace --outdir ~/Documents/OAT/Ace ~/Documents/OAT/9781628925494_ePub.epub
```
* [Using Node Version Manager (NVM) to Manage Multiple Node.js Versions](http://codetheory.in/using-node-version-manager-nvm-to-manage-multiple-node-js-versions/)
* [Set default node version with NVM](https://eric.blog/2016/08/23/set-default-node-version-with-nvm/)
```
nvm alias default 6.1.0
```
* [Comprehensive Node Version Manager (NVM) Tutorial](https://www.keycdn.com/blog/node-version-manager/)
* [Installing Node.js Tutorial: Using nvm](https://nodesource.com/blog/installing-node-js-tutorial-using-nvm-on-mac-os-x-and-ubuntu/)
* [Node Version Manager install - nvm command not found](https://stackoverflow.com/questions/16904658/node-version-manager-install-nvm-command-not-found)
* [NVM command works in terminal but not in screen](https://stackoverflow.com/questions/19235196/nvm-command-works-in-terminal-but-not-in-screen)
* [bash doesn't load node on remote ssh command](https://stackoverflow.com/questions/33357227/bash-doesnt-load-node-on-remote-ssh-command)

11. [@daisy/ace](https://www.npmjs.com/package/@daisy/ace) : Assists with the evaluation of the accessibility of EPUB publications.
```
npm i @daisy/ace -g --unsafe-perm=true --allow-root
```
