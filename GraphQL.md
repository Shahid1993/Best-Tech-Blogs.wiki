* [GraphQL](https://graphql.org/) : A query language for your API

* [HOW TO GRAPHQL](https://www.howtographql.com/) : The Fullstack Tutorial for GraphQL

* [How to set up a GraphQL Server using Node.js, Express & MongoDB](https://medium.freecodecamp.org/how-to-set-up-a-graphql-server-using-node-js-express-mongodb-52421b73f474)

* [GraphQL is designed to be as simple as possible so it doesn't support constructions from programming languages, e.g. comparations.](https://github.com/facebook/graphql/issues/414)

* [Difference between include and skip directives](https://stackoverflow.com/questions/52987112/how-can-we-differentiate-between-include-and-skip-directives-in-graphql)  
  According to the spec, there is no real difference -- both directives can be used to prevent a field from being resolved. Under the hood, the only difference is that if both `skip` and `include` exist on a field, the `skip` logic will be evaluated first (i.e. if `skip` is true, the field will always be omitted regardless of the value of `include`).  
  There is no preference between the two. Having both directives allows you to reuse the same variable for both cases where you want to include or exclude different fields. It also makes queries easier to read and reason about.  
  For example, if you had a schema like this:
	```
	type Query {
	  pet: Pet
	}

	type Pet {
	  # other fields
	  numberLitterBoxes: Int
	  numberDogHouses: Int
	}
	```  
  Having both directives allows you to reduce the number of variables that have to be included with your request. For example, you can query:  
	```
	query ExampleQuery ($isCat: Boolean) {
	  pet {
	    numberLitterBoxes @include(if: $isCat)
	    numberDogHouses @skip(if: $isCat)
	  }
	}
	```  
  If you only had one directive or the other, the above query would require you to pass in two variables (`isCat` and `isNotCat`).

* [Realtime GraphQL UI Updates in React with Apollo.](https://scotch.io/tutorials/realtime-graphql-ui-updates-in-react-with-apollo)

* [A Practical GraphQL Getting Started Guide with Node.js](https://scotch.io/tutorials/a-practical-graphql-getting-started-guide-with-nodejs)

* [How to set up a GraphQL Server using Node.js, Express & MongoDB](https://medium.freecodecamp.org/how-to-set-up-a-graphql-server-using-node-js-express-mongodb-52421b73f474)

* [GraphQL vs. REST - A GraphQL Tutorial](https://www.toptal.com/api-development/graphql-vs-rest-tutorial)  

  Modern applications generally use several different services, which expose several APIs. We could actually think of GraphQL as a gateway or a wrapper to all these services. All clients would hit the GraphQL endpoint, and this endpoint would hit the database layer, an external service like ElasticSearch or Sendgrid, or other REST endpoints

* [GraphQL server for enterprise development](https://medium.com/@tomyitav/graphql-server-for-enterprise-development-675d2ff2d0ed)

* [Full-stack React + GraphQL Tutorial](https://blog.apollographql.com/full-stack-react-graphql-tutorial-582ac8d24e3b)

* 