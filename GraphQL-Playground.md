You can get it here [Graph QL Playground](https://www.graphqlbin.com/v2/new) and then use this `.graphqlconfig` file.
````
{
  "schemaPath": "schema.graphql",
  "extensions": {
    "endpoints": {
      "dev": {
        "url": "http://your_dev_url/graphql",
        "subscription": {
          "url": "ws://your_dev_url/wss2/"
        }
      },
      "prod": {
        "url": "https://your_prod_url.ch/graphql",
        "subscription": {
          "url": "wss://your_prod_url.ch/wss2/"
        }
      }
    }
  }
}
````