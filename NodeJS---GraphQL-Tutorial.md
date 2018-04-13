
* This tutorial teaches you how to build an _idiomatic_ GraphQL server.

## Technologies Used
1. graphql-yoga: GraphQL server implementation built ontop of express.
2. Prisma: GraphQL database proxy, the API part. Provides realtime CRUD.
3. graphql-config
4. GraphQL Bindings: Binding functions to API.
5. GraphQL Playground: GraphQL IDE

## [https://github.com/graphcool/graphql-yoga](GraphQL-Yoga)
* Fully featured GraphQL server bases on ExpressJS and other libraries (graphql-playground).

> Here’s a list of its features:
GraphQL spec-compliant
Supports file upload
Realtime functionality with GraphQL subscriptions
Works with TypeScript typings
Out-of-the-box support for GraphQL Playground
Extensible via Express middlewares
Resolves custom directives in your GraphQL schema
Query performance tracing
Accepts both application/json and application/graphql content-types
Runs everywhere: Can be deployed via now, up, AWS Lambda, Heroku etc.

## Getting Started

```javascript
const { GraphQLServer } = require('graphql-yoga')

/*
typeDefs constant defines GraphQL schema. This defines a Query type with one field info.
The '!' means that info can never be null.
*/
const typeDefs = `
type Query {
	info: String!
}
`
/*
resolvers Object is the actual implementation of GraphQL Schema.
*/
const resolvers = {
	Query: {
		info: () => `This is the API of a Hackernews Clone`
	}
}
/*
typeDefs and resolvers are bundled and passed to GraphQLServer imported from graphql-yoga
*/
const server =  new GraphQLServer({
	typeDefs,
	resolvers,
})

server.start(() => console.log(`Server is running on http://localhost:4000`))
```
* **graphql-playground* is used by graphql-yoga to have a UI for graphql server.
* **graphql-js** (used in graphql-yoga) reference implementation ensures that the return types of your resolvers adhere to the type definitions from your GraphQL schema

### GraphQL Schema
* **GraphQL Schemas** are usually written in SDL, they have special root types that correspond to the 3 operation types offered by GraphQL:
1. Query
2. Mutation
3. Subscription
* Field on root types are called **root fields** which define the available API, _root types must start with a root field_.

* When the type of a root field is an object type, you can further expand the query (or mutation/subscription) with fields of that object type. The expanded part is called **selection set**.
* When querying an object type you must query at least one of its fields in a selection set.

```javascript
type Query {
  users: [User!]!
  user(id: ID!): User
}

type Mutation {
  createUser(name: String!): User!
}

type User {
  id: ID!
  name: String!
}
```
`Future Research: How does GraphQL logically look for User when resolving Query (same for Mongoose)??? kinda explained below`
Additional resource: https://blog.graph.cool/graphql-server-basics-the-schema-ac5e2950214e?gi=8ec450721e53

## A Simple Query
* In general, when adding a new feature to the API, the process will look pretty similar every time (schema-first development):
1. Extend the GraphQL schema definition with a new root field (and new data types, if needed)
2. Implement corresponding resolver functions for the added fields
*  _Virtually all fields on the types in a GraphQL schema have resolver functions_.

### Query Resolving Process
* GraphQL essentially only needs to call each resolver for each field, since each field has one resolver that is responsible for returning that data. So GraphQL calls each resolver and packages data in the structure of the call.
* Every GraphQL resolver function actually receives four input arguments. The first argument being 'root' (aka parent) which is the result of the previous resolver. However, GraphQL can infer what to return as well.
Additional Resource: https://blog.graph.cool/graphql-server-basics-the-schema-ac5e2950214e#9d03

## A Simple Mutation
* One convenient thing about the constructor of the GraphQLServer is that typeDefs can be provided either directly as a string (as you previously did) or by referencing a file that contains your schema definition.
* GraphQL resolvers second parameter is 'args' which carries the arguments defined by the GraphQL schema.

## Adding a Database
* Typically when implementing resolvers and connecting to database there are 2 options:
1. Directly accessing database through SQL language or NoSQL database API.
2. Using an ORM
* Using SQL queries on GraphQL database can be very tedious and error prone. (study SQL)
* ORMs are a better option however are also lacking in complexity since they over simplify the solution.
* Another solution is... **Prisma** which provides a GraphQL query engine which resolves queries. Using **Prisma Bindings** (schema stitching and schema delegation) implementing resolvers to delegate incoming queries to the Prisma Engine is easier.

### Architecture
![](https://i.imgur.com/ik5P7RO.png)
1. Application Layer  
* GraphQL API (using graphql-yoga) which defines the API client applications will communicate with and is where business logic takes place. The API is of the application layer is the schema file which can be referred to as the **application schema**

2. Database Layer  
* Prisma provides the database layer, a GraphQL-based interface to the database. Prisma API mirrors a database API, allowing CRUD operations on certain data types that are defined by you using SDL.
* Once your data model is defined in SDL, **Prisma Database Schema** will automatically translate that into a database schema and setups the database accordingly, so when you send query and mutations to Prisma it will perform the database operations for you.
[Example](https://gist.github.com/gc-codesnippets/3f4178ad93c51d03195c92ce119d444c)
* Prisma is only the interface for communicating with your database. Logic is done before accessing the database for needs such as authentication and such, and directly talking to the database from client can lead to security concerns. Due to [introspection](http://graphql.org/learn/introspection/) anyone with access to the API can access the entire API.

### Creating the Prisma Service with a connected database


### 

## Glossary

Crud