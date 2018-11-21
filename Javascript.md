* [How do I test for an empty JavaScript object?](https://stackoverflow.com/questions/679915/how-do-i-test-for-an-empty-javascript-object)
  * [ECMA 5+](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys#Browser_compatibility):  
      ```javascript
		// because Object.keys(new Date()).length === 0;
		// we have to do some additional check
		Object.keys(obj).length === 0 && obj.constructor === Object
      ```
  * Pre-ECMA 5:  
      ```javascript
		function isEmpty(obj) {
		    for(var prop in obj) {
		        if(obj.hasOwnProperty(prop))
		            return false;
		    }

		    return JSON.stringify(obj) === JSON.stringify({});
		}
      ```
  * [jQuery](http://api.jquery.com/jQuery.isEmptyObject/):
      ```javascript
		jQuery.isEmptyObject({}); // true
      ```
  * [lodash](https://lodash.com/docs#isEmpty):
      ```javascript
		_.isEmpty({}); // true
      ```
  * [Underscore](https://underscorejs.org/#isEmpty):
      ```javascript
		_.isEmpty({}); // true
      ```
  * [Hoek](https://github.com/hapijs/hoek):
      ```javascript
		Hoek.deepEqual({}, {}); // true
      ```
  * [ExtJS](https://docs.sencha.com/extjs/6.0.2/modern/Ext.html#method-isEmpty):
      ```javascript
		Ext.Object.isEmpty({}); // true
      ```
  * [AngularJS (version 1)](https://docs.angularjs.org/api/ng/function/angular.equals):
      ```javascript
		angular.equals({}, {}); // true
      ```
  * [Ramda](https://ramdajs.com/docs/#isEmpty):
      ```javascript
		R.isEmpty({}); // true
      ```