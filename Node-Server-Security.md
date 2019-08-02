**1. Node Modules Used :**
```javascript
helmet = require('helmet');
uuid = require('uuid');
cookieParser = require('cookie-parser');
csrf= require("csurf");
hpp = require('hpp');
```

**2. Helmet :**
```javascript
/** Security Patch - Shahid */
app.use(helmet());

app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'",
        'https://cdnjs.cloudflare.com:*',
        'https://maxcdn.bootstrapcdn.com:*',
        'https://fonts.gstatic.com:*'
    ],
    styleSrc: [
        "'unsafe-inline'", 
        "'self'",        
        "'unsafe-eval'",
        'data:',
        'blob:',
        'https://cdnjs.cloudflare.com/',
        'https://maxcdn.bootstrapcdn.com/',
        'https://fonts.googleapis.com/',
        'https://cloud.tinymce.com/',
        ,'http://localhost:*'
    ],
    scriptSrc: [
        "'unsafe-inline'", 
        "'self'", 
        "'unsafe-eval'",
        'data:',
        'blob:',
        'https://cdnjs.cloudflare.com/',
        'https://www.google.com/recaptcha/', 
        'https://jsonip.com/', 
        'https://www.gstatic.com/recaptcha/',
        'https://cloud.tinymce.com/',
        'https://frontenddeveloping.github.io/', 
        ,'http://localhost:*'
    ],
    frameSrc: [
        "'self'", 
        'https://www.google.com/'
        ,'http://localhost:*'
    ],
    connectSrc: [
        "'self'",
        'ws://*.codemantra.com:*',
        'https://*.amazonaws.com:*',
        'https://rainmaker.tinymce.com:*'
        ,'ws://localhost:*'
        ,,'http://localhost:*'
    ],
    imgSrc: [
        "'self'",
        'data:',
        'blob:',
        'https://*.codemantra.com:*',
        'https://*.amazonaws.com:*',
        'https://sp.tinymce.com:*',
        ,'http://localhost:*'
    ]
  }
}));

/**Helmet’s crossdomain middleware prevents Adobe Flash 
    and Adobe Acrobat from loading content on your site.  **/
app.use(helmet.permittedCrossDomainPolicies());

/*app.use(expectCt({
  enforce: true,
  maxAge: 30
}));*/

app.use(helmet.noCache());

// Sets "Referrer-Policy: no-referrer".
app.use(helmet.referrerPolicy());
```

**3. Access Restriction :**
```javascript
app.use(function (req, res, next) { 
    res.setHeader("Access-Control-Allow-Methods", "POST, PUT, OPTIONS, DELETE, GET");      
    res.header("Access-Control-Allow-Headers", "Origin, X-Requested-With, Content-Type, Accept");  
    res.header("Feature-Policy", "geolocation self;midi self;notifications self;push self;sync-xhr self;microphone self;camera self;magnetometer self;gyroscope self;speaker self;vibrate self;fullscreen self;payment self;");
    next();
});



app.all(['*server.js*', '*config.json*', '*key.pem*', '*package.json*', '*bower.json*',
'*cMSSL.crt*', '*c2.crt*', '*c3.crt*', '*ssl.key*', '*Gruntfile.js*', '*gulpfile.js*',
'*oatbundle.crt*', '*oatssl.crt*', '*oatssl.key*',
'*Dockerfile*', '*package-lock.json*', '*Public/**'], function (req, res, next){
  res.status(404).send({
     message: 'Not Found'
  });
});

app.all(['/var/*','/etc/*','/bin/*','/boot/*','/dev/*','/home/*','/lib/*','/lib64/*','/lost+found/*',
  '/media/*','/mnt/*','/opt/*','/proc/*','/root/*','/run/*','/sbin/*','/snap/*','/srv/*','/sys/*',
  '/tmp/*','/usr/*',], function (req,res, next) {

  res.status(403).send({
     message: 'Access Forbidden'
  });

});
```

**4. Secure Session Management :**
```javascript
app.set('trust proxy', 1) // trust first proxy
app.use(session({
    genid: function(req) {
        return uuid.v4() // use UUIDs for session IDs
    },
    secret: 'codemantra',  
    name: 'eaSession',
    resave: false,
    saveUninitialized: true,
    cookie: {
        httpOnly: true,
        secure: true,
        sameSite: true
    }
}));
```

**5. Protection against HTTP Parameter Pollution attacks :**
```javascript
/** To protect against HTTP Parameter Pollution attacks - Shahid**/
app.use(hpp()); 
```

**6. Rate Limiter :**
```javascript
/** Rate Limiter - Shahid**/

var limiter = require('express-limiter')(app, client);

limiter({
  path: '/login',
  method: 'post',
  lookup: ['connection.remoteAddress'],

  // 'total' requests in 'expire' milliseconds
  
  total: config.rate_limiter_total,
  expire: config.rate_limiter_expire,
  /*total: 2,
  expire: 100000,*/
  onRateLimited: function (req, res, next) {
    req.limiterMessage = 'Rate limit exceeded';
    req.limiterStatus = 429;
    next()
  }
})

...
...

app.post('/login', function (httpReq, httpRes) {
    var sessionId = httpReq.sessionID;
    var loginIP = httpReq.ip;
    httpReq.body.ip_address = loginIP;
    var email = httpReq.body.email_id;

    if(httpReq.limiterStatus == 429)
    {
        httpRes.json({code:429,status:'ERROR_LOGIN_RATE_LIMIT_EXCEEDED'});
        return;
    }
...
```
**7. Protection against CSRF Attacks :**
```javascript
/** To Protect against CSRF Attacks - START  - Shahid **/

app.use(cookieParser());

var csrfValue = function(req) {
  var token = (req.body && req.body._csrf)
    || (req.query && req.query._csrf)
    || (req.headers['x-csrf-token'])
    || (req.headers['x-xsrf-token']);
  return token;
};

/** CSRF Middleware for all apis **/
app.use(csrf({value: csrfValue}));

app.use(function(req, res, next) {
  res.cookie('XSRF-TOKEN', req.csrfToken());
  next();
});

/** CSRF Middleware for apis where 'csrfProtection' & 'xsrfCookieToken' 
  are passed as middleware functions **/

/*var csrfProtection = csrf({value: csrfValue});
var xsrfCookieToken = function(req, res, next) {
  res.cookie('XSRF-TOKEN', req.csrfToken());
  next();
};*/

/** To Protect against CSRF Attacks - END */
```

**8. [Restrict access to Node.js-based HTTP server by IP address](https://stackoverflow.com/questions/12349251/restrict-access-to-node-js-based-http-server-by-ip-address)**
```js
var http = require('http');
http.createServer(function (req, res)
{
    var ip = req.ip || req.connection.remoteAddress || req.socket.remoteAddress || req.connection.socket.remoteAddress;
    if (ip == '127.0.0.1') // exit if it's a particular ip
        res.end();
...
```



**9. Files Changed :**
* server.js
* config.json
* package.json