

- Package.json

Comment using 
  "scriptsComments": {
    "FIELD": "COMMENT"
  },

{
  "name": "package name",
  "version": "1.0",
  "description": "package description",
  "scripts": {
    "start": "npm install && node server.js"
  },
  "scriptsComments": {
    "start": "Runs development build on a local server configured by server.js"
  },
  "dependencies": {
    "ajv": "^5.2.2"
  },
  "dependenciesComments": {
    "ajv": "JSON-Schema Validator for validation of API data"
  }
}

Source: https://stackoverflow.com/questions/14221579/how-do-i-add-comments-to-package-json-for-npm-install
