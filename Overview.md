Gene Network has been written entirely in JavaScript ([Node.js](https://nodejs.org/en/) on the server side). This is because of the recent developments of the Node.js environment that make it fast, fun, and hip, and because JavaScript is the language that browsers understand. It's convenient to have the same programming language on both sides, server and client.

Gene Network uses the [Sails.js](http://sailsjs.org/) server side framework. The full MVC capabilities of Sails are not used, though, since [React](https://facebook.github.io/react/) is used on the client-side. Essentially there are two applications: The Sails application runs on the server and provides an API (with JSON responses and websocket access) for the React application to build a user interface upon. Many CommonJS modules can be used on both sides.

Some utility libraries are used throughout the codebase, especially [lodash](https://lodash.com/) and [async](https://github.com/caolan/async). Network visualizations are created with [D3](http://d3js.org/). The full list of dependency packages is in package.json.

[Elasticsearch](https://www.elastic.co/products/elasticsearch) is used for storing and searching text (such as gene names and descriptions). [Redis](http://redis.io/) is used as a pub/sub queue for real-time pathway analysis of gene sets. [leveldb](http://leveldb.org/) is used for storing all numerical data.

