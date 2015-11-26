This page describes the codebase / directory structure. S stands for server-side, C for client-side and B for both sides.

```
   .
   S-api # Sails APIs, the crucial server-side code
   |---controllers # Sails controllers for handling requests
   |-----requestHandlers # handlers for different kinds of requests
   |-----utils # utilities used by request handlers, particularly for leveldb data access
   |---models # Sails models, not used as we don't use Sails models
   |---policies # Sails policies to check incoming requests before they are handled. Could also be used for authentication
   |---responses # Default Sails response types
   |---services # Not used
   B-assets
   |C---fonts # Custom Gene Network fonts
   |C---images # Images, a limited number is used since most images are generated canvases/SVGs
   |C-----favicons # Favicons generated with http://realfavicongenerator.net/
   |B---js # Non-React JavaScript utilities
   |C-----dependencies # sails.io.js for WebSockets
   |B-----sort # Sorting algorithms
   |C---jsx # JSX (React) JavaScript, user interface code
   |-----ReactComponents # All React components in the user interface
   |-------Gene # Components related to the gene page
   |C---styles # CSS styles
   |---templates # Not used
   |S-config # Sails configuration
   |---env # Environment-dependent config (development/production)
   |---locales # Not used
   |B-node_modules # Dependency npm packages for both server and client
   |S-servers # Additional node server applications for prediction and pathway analysis
   |B-stats # Statistics/math utilities
   |-tasks # Sails grunt tasks, only default tasks are used
   |---config
   |---register
   |-test # Mocha tests...
   |-views # View templates, homepage.ejs is the template used for the site
```
