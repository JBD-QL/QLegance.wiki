#How to use QLegance
QLegance can be integrated into your app with two simple steps:

1) After installing the bind.js file, inject a script tag into the html file referencing the module as shown below:

``` html
<html>
  <head>
    <script type="text/javascript" src="bind.js"></script>
  </head>
  <body>
  </body>
</html>
```

2) After defining your schema, initialize the QLegance environment and set the GraphQL server with the following in your client-side js file:
``` html
QL.initializer('graphql_endpoint');
```

## Defining components 

Once the schema is defined in the backend, you can now compose components in your HTML to define their data needs. Using the following syntax:

```html
<section ql-list='type_name | query_field_name([args])' >
  <div">
    <h3 ql-field="field_name"></h3>
    <h3 ql-field="field_name">
    <p ql-field="field_name"></p>
  </div>
</section>
```
Ex 1:

HTML:
```html
<section ql-list='project | getProjects()' id="project">
  <div">
    <h3 ql-field="name"></h3> |
    <h3 ql-field="company">
    <p class="description" ql-field="description"></p>
  </div>
</section>
```
GraphQL Schema:
With the following schema in the GraphQL server:
``` js
const Project = new GraphQLObjectType({
  name: 'project',
  fields: () => ({
    name: {type: new GraphQLNonNull(GraphQLString)},
    company: {type: new GraphQLNonNull(GraphQLString)},
    size: {type: GraphQLInt},
    description: {type: new GraphQLNonNull(GraphQLString)},
    stack: {type: new GraphQLList(GraphQLString)}
  })
});

const Query = new GraphQLObjectType({
  name: 'ProjectSchema',
  fields: () => ({
    getProjects: {
      type: new GraphQLList(Project),
      resolve: (source, args) => {
        return projectModel.find({});
      }
    }
  })
});

You can have your HTML components define your data needs by writing 