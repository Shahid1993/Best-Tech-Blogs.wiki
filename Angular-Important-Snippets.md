**1. Idle Timeout :**
 * Angular Module used : [ngIdle](https://www.npmjs.com/package/ng-idle)

```javascript
> Inside run() function

	Idle.watch();
	$rootScope.$on('IdleStart', function() {});
	$rootScope.$on('IdleTimeout', function() {
	    /*$window.location.href = '/logout'; */
	    $rootScope.logout();
	});

>
app.config(function(IdleProvider, KeepaliveProvider) {
    IdleProvider.idle(3600); // 60 min
    IdleProvider.interrupt('mousemove keydown DOMMouseScroll mousewheel mousedown');
    //IdleProvider.idle(10*60); // 15 min
    IdleProvider.timeout(3);
    //KeepaliveProvider.interval(600); // heartbeat every 10 min
    //KeepaliveProvider.http('/api/heartbeat'); // URL that makes sure session is alive
    KeepaliveProvider.interval(300); // heartbeat every 5 min
    KeepaliveProvider.http('/keepalive');
});
```

**2.  HTTP Response Interceptor :**
```javascript
	app.factory('authHttpResponseInterceptor', ['$q', '$location', function($q, $location) {
	    return {
	        responseError: function(rejection) {
	            if (rejection.status === 401) {
	                console.log("Response Error 401", rejection);
	                location.href = '/login';
	            }
	            return $q.reject(rejection);
	        }
	    }
	}])

	app.config(['$httpProvider', function($httpProvider) {
	    $httpProvider.interceptors.push('authHttpResponseInterceptor');
	}]);
```

**3. Multilingual Translator :**
 * Angular Module used : pascalprecht.translate

```javascript
> Inside run() function

	$translate.use($rootScope.language);

>
	app.config(function($translateProvider) {
	    $translateProvider.useStaticFilesLoader({
	        prefix: '../resources/lang/locale-',
	        suffix: '.json'
	    });
	    //	$translateProvider.preferredLanguage('en');
	    $translateProvider.useSanitizeValueStrategy('escape');
	});
``` 

* [AngularJS - ng-disabled not working for Anchor tag](https://stackoverflow.com/questions/30479105/angularjs-ng-disabled-not-working-for-anchor-tag)