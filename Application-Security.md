1. [Node.js Security Checklist](https://blog.risingstack.com/node-js-security-checklist/) <br>

2. [Production Best Practices: Security](https://expressjs.com/en/advanced/best-practice-security.html) <br>

3. [Awesome-Hacking](https://github.com/Hack-with-Github/Awesome-Hacking) : A collection of various awesome lists for hackers, pentesters and security researchers<br>

4. [awesome-appsec](https://github.com/paragonie/awesome-appsec) : A curated list of resources for learning about application security <br>

5. [Discover, Report & Remediate Security Vulnerabilities At Scale](https://secapps.com/suite) <br>

6. [awesome-security-checklist](https://github.com/mostafahussein/awesome-security-checklist) : If you're launching a new application and have security in mind, this is a good starting point <br>

7. [Defenders think in lists. Attackers think in graphs. As long as this is true, attackers win.](https://blogs.technet.microsoft.com/johnla/2015/04/26/defenders-think-in-lists-attackers-think-in-graphs-as-long-as-this-is-true-attackers-win/) <br>

8. [A Gentle Introduction to Application Security](https://paragonie.com/blog/2015/08/gentle-introduction-application-security) <br>

9. [Migrating from SSL and Early TLS](https://www.pcisecuritystandards.org/documents/Migrating_from_SSL_Early_TLS_Information%20Supplement_v1.pdf) <br> Add this to the https options object: <br>
`secureOptions: require('constants').SSL_OP_NO_TLSv1` <br>

10. [hpp](https://github.com/analog-nico/hpp) : Express middleware to protect against HTTP Parameter Pollution attacks <br>

11. [Hacking NodeJS and MongoDB](https://blog.websecurify.com/2014/08/hacking-nodejs-and-mongodb.html) <br><br>
**POST `http://target/` HTTP/1.1**<br>
Content-Type: `application/x-www-form-urlencoded`  <br>
username[$gt]=&password[$gt]= <br><br>
**you will get:**<br><br>
`request.body = {username: {'$gt': ''}, password: {"$gt": ""}};` <br> <br>
[mongodb_injection_nodejs.txt](https://gist.github.com/mchow01/49f8979829f1c488d922) : MongoDB Request Injection Attack in Node.js + Express Web Applications <br>

12. [masterkey](https://www.npmjs.com/package/masterkey) : Safeguard your secrets in Azure Key Vault and have a better secret management workflow. <br>

13. [cipherscan](https://github.com/mozilla/cipherscan) : A very simple way to find out which SSL ciphersuites are supported by a target. <br>

14. [SSL Labs](https://www.ssllabs.com/index.html) : SSL Labs is a collection of documents, tools and thoughts related to SSL. It's an attempt to better understand how SSL is deployed, and an attempt to make it better.<br>

15. [snyk](https://snyk.io/) : A developer-first solution that automates finding & fixing vulnerabilities in your dependencies <br>


16. [Web Application Security Testing Cheat Sheet](https://www.owasp.org/index.php/Web_Application_Security_Testing_Cheat_Sheet) : This cheat sheet provides a checklist of tasks to be performed during blackbox security testing of a web application. <br>

17. [setInterval/setTimeout interval should not include duration of callback](https://github.com/nodejs/node/issues/7554) <br>
JavaScript timer is not 100% accurate. However, it should be logically accurate, which is important and necessary, especially for the IoT applications.

setInterval/setTimeout is defined in ../lib/timer.js as:
```javascript
exports.setTimeout = function(callback, after) {
...
exports.setInterval = function(callback, repeat) {
...
```


Timer should follow these rules(`repeat` stands for both `repeat` and `after`):
* If all the callbacks in a timer list can be executed within `repeat`, the real interval should be `repeat`.
* If all the callbacks in a timer list executed longer than `repeat`, the real interval should be the real execute time (given other event almost takes little time to execute).
* The above logic should work for timers with different `repeat`.

**When using setInterval, the real interval is not as expected.**

* Node.js 4.x, 5.x and 6.x:
  - Real interval includes double duration of callback.
* Node.js 0.10.x and 0.12.x
  - Real interval includes the duration of callback. <br>

18. [secapps.com](https://secapps.com/suite) : **Discover, Report & Remediate Security Vulnerabilities At Scale** 
Browser-based, penetration testing toolkit for in-house security teams and developers. <br>

19.[eval() isn’t evil, just misunderstood](https://humanwhocodes.com/blog/2013/06/25/eval-isnt-evil-just-misunderstood/) <br>

20.Use either [JSLint](http://www.jslint.com/), [JSHint](http://jshint.com/) or [ESLint](https://github.com/eslint/eslint). Static code analysis can catch a lot of potential problems with your code early on. <br>

21. [TestPyramid](https://martinfowler.com/bliki/TestPyramid.html) <br>

22. [What is SSL/TLS? (And why it’s time to upgrade to TLS 1.3)](https://www.csoonline.com/article/3246212/encryption/what-is-ssl-tls-and-why-its-time-to-upgrade.html) <br>

23. [express-session vs cookie-session](https://stackoverflow.com/questions/23566555/whats-difference-with-express-session-and-cookie-session)<br>
`express-session` stores the session identifier in the cookie while the actual session data resides in backend session store like `connect-redis`, where as `cookie-session` allows you to store the session data in a cookie (client-side). <br>

From the documentation of `cookie-session`: <br>

>A user session can be stored in two main ways with cookies: on the server or on the client. This module stores the session data on the client within a cookie, while a module like express-session stores only a session identifier on the client within a cookie and stores the session data on the server, typically in a database. <br>

The main advantage of using `cookie-session` is when you have a clustered `node.js` app, then you don't have to rely on sharing session data between forked processes. <br>

24. [Configuring a Content-Security-Policy for use with WebSockets](https://outlandish.com/blog/configure-content-security-policy-with-websockets-and-express/)

```javascript
var hostname = 'domain.com';
 
app.use(helmet.contentSecurityPolicy({
    connectSrc: [
        "'self'",
        "ws://" + hostname
    ]
}));
```

25. [**ZAP** - The OWASP Zed Attack Proxy](https://www.zaproxy.org/)
>The OWASP Zed Attack Proxy (ZAP) is one of the world’s most popular free security tools and is actively maintained by hundreds of international volunteers*. It can help you automatically find security vulnerabilities in your web applications while you are developing and testing your applications. Its also a great tool for experienced pentesters to use for manual security testing. 

26. [AWS Vulnerabilities and the Attacker’s Perspective](https://rhinosecuritylabs.com/cloud-security/aws-security-vulnerabilities-perspective/) - AWS Security Vulnerabilities and Configurations

27. [Helmet](https://helmetjs.github.io/docs/) : Helmet is a collection of 12 middleware to help set some security headers.

28. [International Journal of PoC || GTFO issues](https://openwall.info/wiki/people/solar/pocorgtfo)

29. [Abusing JSONP with Rosetta Flash](https://miki.it/blog/2014/7/8/abusing-jsonp-with-rosetta-flash/)

30. [How does SSL/TLS work?](https://security.stackexchange.com/questions/20803/how-does-ssl-tls-work)

31. [express-limiter](https://www.npmjs.com/package/express-limiter#examples) : Rate limiting middleware for Express applications built on redis
```javascript
var limiter = require('express-limiter')(app, client);

limiter({
  path: '/login',
  method: 'post',
  lookup: ['connection.remoteAddress'],

  // 'total' requests in 'expire' milliseconds  
  total: config.rate_limiter_total,
  expire: config.rate_limiter_expire,
  /*total: 50,
  expire: 30 * 60 * 1000,*/
  onRateLimited: function (req, res, next) {
    req.limiterMessage = 'Rate limit exceeded';
    req.limiterStatus = 429;
    next()
  }
})


app.post('/login', function (httpReq, httpRes) {
 if(httpReq.limiterStatus == 429)
 {
     httpRes.json({code:429,status:'ERROR_LOGIN_RATE_LIMIT_EXCEEDED'});
     return;
 }
...

```

32. [hpp](https://github.com/analog-nico/hpp) : Express middleware to protect against **HTTP Parameter Pollution** attacks

33. [understanding-csrf](https://github.com/pillarjs/understanding-csrf) : What are CSRF tokens and how do they work?

34. [Using CSRF protection with Express and AngularJS](http://www.mircozeiss.com/using-csrf-with-express-and-angular)

  The following is taken from the docs and describes where the middleware is looking for the token.
>The default value function checks req.body generated by the bodyParser() middleware, req.query generated by query(), and the "X-CSRF-Token" header field.

  AngularJS also has CSRF features built into its $http service.
>When performing XHR requests, the $http service reads a token from a cookie called XSRF-TOKEN and sets it as the HTTP header X-XSRF-TOKEN

  Both frameworks offer CSRF protection. To make them work together we have to make some adjustments. Follow the steps below to make CSRF work for your next app

1. Adding CSRF middleware to an Express app
```javascript
app.use(express.cookieParser('your secret here'));
app.use(express.cookieSession());
app.use(express.csrf());
```

2. Telling CSRF middleware to use the right token
```javascript
var csrfValue = function(req) {
  var token = (req.body && req.body._csrf)
    || (req.query && req.query._csrf)
    || (req.headers['x-csrf-token'])
    || (req.headers['x-xsrf-token']);
  return token;
};
```
 * Now pass this function to the CSRF middleware from step 1.
```javascript
app.use(express.csrf({value: csrfValue}));
```

3. Using custom middleware to set a cookie for AngularJS client from Express server
```javascript
app.use(function(req, res, next) {
  res.cookie('XSRF-TOKEN', req.session._csrf);
  next();
});
```

4. Using AngularJS $http library for XHR requests
 *    No changes here...

```javascript
/** To Protect against CSRF Attacks - START */

csrf= require("csurf");
cookieParser = require('cookie-parser');
app.use(cookieParser());

var csrfValue = function(req) {
  var token = (req.body && req.body._csrf)
    || (req.query && req.query._csrf)
    || (req.headers['x-csrf-token'])
    || (req.headers['x-xsrf-token']);
  return token;
};

/** CSRF Middleware for all apis */
/*app.use(csrf({value: csrfValue}));

app.use(function(req, res, next) {
  res.cookie('XSRF-TOKEN', req.csrfToken());
  next();
});*/

/** CSRF Middleware for apis where 'csrfProtection' & 'xsrfCookieToken' 
  are passed as middleware functions */

var csrfProtection = csrf({value: csrfValue});
var xsrfCookieToken = function(req, res, next) {
  res.cookie('XSRF-TOKEN', req.csrfToken());
  next();
};

/** To Protect against CSRF Attacks - END */
```

35. [Using Snyk, NSP and Retire.JS to Identify and Fix Vulnerable Dependencies in your Node.js Applications](https://developers.redhat.com/blog/2017/04/12/using-snyk-nsp-and-retire-js-to-identify-and-fix-vulnerable-dependencies-in-your-node-js-applications/)

36. **[Feature Policy Header](https://scotthelme.co.uk/a-new-security-header-feature-policy/) :**
> [**Feature Policy :** Draft Community Group Report, 14 August 2018](https://wicg.github.io/feature-policy/)

Features that you could restrict:
* geolocation
* midi
* notifications
* push
* sync-xhr
* microphone
* camera
* magnetometer
* gyroscope
* speaker
* vibrate
* fullscreen
* payment (PaymentRequest)

37. [Set up Feature-Policy, Referrer-Policy and Content Security Policy headers in Nginx](https://fearby.com/article/set-up-feature-policy-referrer-policy-and-content-security-policy-headers-in-nginx/)

38. [The 8 HTTP Security Headers Best Practices](https://www.globaldots.com/8-http-security-headers-best-practices/)





