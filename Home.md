#How to use QLegance
QLegance can be integrated into your app with two simple steps:

1) After installing the bind.js file, inject a script tag into the html file referencing the module as shown below

``` html
<html>
  <head>
    <script type="text/javascript" src="bind.js"></script>
  </head>
  <body>
  </body>
</html>
```

2) In your javascript file, initialize the QLegance environment and set the GraphQL server with the following:
``` html
QL.initializer('graphql_endpoint');
```