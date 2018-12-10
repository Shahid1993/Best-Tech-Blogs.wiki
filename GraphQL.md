* [Top Online Video Tutorials To Learn GraphQL](https://medium.com/quick-code/top-online-video-tutorials-to-learn-graphql-458056e3b583)

* [GraphQL](https://graphql.org/) : A query language for your API

* [Learn GraphQL: _graphql.rog_](https://graphql.org/learn/)

* [HOW TO GRAPHQL](https://www.howtographql.com/) : The Fullstack Tutorial for GraphQL

* [How to set up a GraphQL Server using Node.js, Express & MongoDB](https://medium.freecodecamp.org/how-to-set-up-a-graphql-server-using-node-js-express-mongodb-52421b73f474)

* [GraphQL is designed to be as simple as possible so it doesn't support constructions from programming languages, e.g. comparations.](https://github.com/facebook/graphql/issues/414)

* [How to get your GraphQL Java server up and running in no time](https://medium.freecodecamp.org/graphql-java-development-stack-in-production-21f402c4c37a)

* [Introduction to GraphQL: baeldung](https://www.baeldung.com/graphql)

* [GraphQL Java - Spring Boot Example](https://codenotfound.com/graphql-java-spring-boot-example.html)

* [GraphQL Tour: Variables](https://medium.com/the-graphqlhub/graphql-tour-variables-58c6abd10f56)

* [Building a GraphQL Server with Spring Boot](https://www.pluralsight.com/guides/building-a-graphql-server-with-spring-boot)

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

* [GraphQL vs REST: Overview](https://philsturgeon.uk/api/2017/01/24/graphql-vs-rest-overview/)  
	REST is an architectural concept for network-based software, has no official set of tools, has no specification, doesn't care if you use HTTP, AMQP, etc., and is designed to decouple an API from the client. The focus is on making APIs last for decades, instead of optimizing for performance.

	GraphQL is a query language, specification, and collection of tools, designed to operate over a single endpoint via HTTP, optimizing for performance and flexibility.

	You can only speak to GraphQL in terms of fields
	A REST API can do anything, not just send fields backwards and forwards - even if that is how REST is often used.

	Although GraphQL and REST can (and should) version via evolution just as easily, GraphQL really helps API developers out when it comes to deprecations.

	GraphQL is always the smallest possible request, whilst REST generally defaults to the fullest.

	REST over HTTP uses a whole pile of HTTP conventions that make existing HTTP clients, HTTP cache proxies, etc., all work easily to benefit both API clients and API servers, but with GraphQL… tough. Reorganize your data stores, use a bunch of Redis, and hope clients are caching too.

	The more customisation an endpoint-based API adds to the request, the fewer cache hits are likely at a network caching level, making the REST/HTTP approach less rewarding, and forcing you down the route of the application caching and database reorganisation that GraphQL forces anyway.If your API is highly customizable, it's another ticked box for considering GraphQL.

	GraphQL Removes "Include vs Endpoint" Indecision  

* [GraphQL vs REST: Caching](https://philsturgeon.uk/api/2017/01/26/graphql-vs-rest-caching/)

* [You Might Not Need GraphQL](https://philsturgeon.uk/api/2017/04/18/you-might-not-need-graphql/)

* [Representing State in REST and GraphQL](https://philsturgeon.uk/api/2017/06/19/representing-state-in-rest-and-graphql/)

* [How to build a full GraphQL server with Node.js](https://medium.freecodecamp.org/graphql-zero-to-production-a7c4f786a57b)  

* [GraphQL Documentation](https://facebook.github.io/graphql/June2018/#sec-Language.Directives) - June 2018 Edition

* [GraphQL Directives](https://medium.com/open-graphql/graphql-directives-3dec6106c384)  
  `@skip` always has higher precedence than `@include`.

* [Open GraphQL - _Blogs on Medium_](https://medium.com/open-graphql)

* [Introduction to GraphQL - _Spring Example_](https://www.baeldung.com/graphql)

* [Introduction to GraphQL: _developer.github.com_](https://developer.github.com/v4/guides/intro-to-graphql/#discovering-the-graphql-api)

* [Spring Boot + GraphQL + MongoDB](https://medium.com/oril/spring-boot-graphql-mongodb-8733002b728a)   

* [Building a GraphQL Server with Spring Boot](https://www.pluralsight.com/guides/building-a-graphql-server-with-spring-boot)

* [Getting Started with GraphQL and Spring Boot](https://www.baeldung.com/spring-graphql)

* [How to pass query with variables to graphql function directly?](https://github.com/graphql/graphql-js/issues/1043)

* [How can I send a GraphQL AJAX query with a variable?](https://stackoverflow.com/questions/45516743/how-can-i-send-a-graphql-ajax-query-with-a-variable)

* [4 simple ways to call a GraphQL API](https://blog.apollographql.com/4-simple-ways-to-call-a-graphql-api-a6807bcdb355)

* **[Multiple fields in mutations](https://graphql.github.io/learn/queries/)** :  
 
  A mutation can contain multiple fields, just like a query. There's one important distinction between queries and mutations, other than the name:  

  **While query fields are executed in parallel, mutation fields run in series, one after the other.** 
 
  This means that if we send two `incrementCredits` mutations in one request, the first is guaranteed to finish before the second begins, ensuring that we don't end up with a race condition with ourselves.  

* [Inline Fragments](https://graphql.github.io/learn/queries/#inline-fragments) 
  
   If you are querying a field that returns an interface or a union type, you will need to use inline fragments to access data on the underlying concrete type.

* [How to query your schema with GraphQL fragments](https://medium.com/graphql-mastery/graphql-fragments-and-how-to-use-them-8ee30b44f59e)  

* [Meta Fields](https://graphql.github.io/learn/queries/#meta-fields) : e.g., __typename



* **[Schemas & Types](https://graphql.github.io/learn/schema/) :**  
  
  * [Type system](https://graphql.github.io/learn/schema/#type-system)  
    Every GraphQL service defines a set of types which completely describe the set of possible data you can query on that service. Then, when queries come in, they are validated and executed against that schema.  

  * 