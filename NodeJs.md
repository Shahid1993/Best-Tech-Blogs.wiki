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

*
