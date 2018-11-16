* [HTTP Status Codes](https://www.restapitutorial.com/httpstatuscodes.html)
```
$ node
> http.STATUS_CODES
```

* [Use specific middleware in Express for all paths except a specific one](https://stackoverflow.com/questions/12921658/use-specific-middleware-in-express-for-all-paths-except-a-specific-one)

Use
```javascript
app.use(/^(\/.+|(?!\/).*)$/, function(req, resp, next){...
```

This pass any url apart from /. Unless, it works for me.

In general

```javascript
/^(\/path.+|(?!\/path).*)$/
```

* [body-parser](https://www.npmjs.com/package/body-parser) : [node.js express bodyParser POST limit](https://stackoverflow.com/questions/31967138/node-js-express-bodyparser-post-limit)

  * Defaults to '100kb'. 
  * Can be increased as :
```javascript
app.use(bodyParser.json({limit: '50mb'});
```

* [How to kill a nodejs process in Linux?](https://stackoverflow.com/questions/31649267/how-to-kill-a-nodejs-process-in-linux)  
  ```
  killall node  
  ```    

  In order to kill use: `killall -9 /usr/bin/node`  
  To reload use: `killall -12 /usr/bin/node`


