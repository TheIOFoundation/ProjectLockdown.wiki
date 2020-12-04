<a id="top"></a>
![logo](https://user-images.githubusercontent.com/9198668/85232285-68543380-b430-11ea-8353-1aafb79baf78.png)
***


# Table of Contents
1. [Abstract](#Abstract)
2. [TIOF general Dev Guidelines](#TIOF-General-Dev-Guidelines)
3. [Project Lockdown specific Dev Guidelines](#Project-Lockdown-Specific-Dev-Guidelines)
4. [Additional information](#Additional-Information)


GitHub Issues
- Templates
- Labels
- Pinned Issues

When creating a new Feature
- Create a Root Issue
- List all subtasks as Tasks Markdown)
- Create the necessary Issues for each task and populate them with the necessary information as per template.
- Add the Issue # to the Root Issue
(@@@ Look into automating this. Should be doable.)

Pull Requests
- Templates



***

# Abstract


<a href="#top">Back to top</a>

# TIOF general Dev Guidelines

@@@ Link to TIOF' Repo

@@@Add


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


- TIOF Labels




<a href="#top">Back to top</a>

# Project Lockdown specific Dev Guidelines

- PLD Labels


<a href="#top">Back to top</a>

# Additional information


<a href="#top">Back to top</a>


