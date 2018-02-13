

Welcome, we are happy to see you here. We suggest you to read all guides before contributing.

## Table of Contents

* [Prerequisites](#Prerequisites)   
* [Project Skeleton](#Project-Skeleton)   
* [Setup for development](#Setup)
* [Contribution](#Contribution)

<h4 id="Prerequisites"> Prerequisites </h4>

> _You just need to be aware of using below things <br/>_

* Node
* ExpressJs  
* AJAX  
* Mocha  
* Chai   
* Supertest   

<h4 id="Project-Skeleton"> Project Skeleton </h4>

```
Ludo/
├─ public/
│  ├─ css/
│  ├─ js/
|  ├─ img/
│  └─ *.html
├─ src/
│  ├─ handlers/
│  ├─ models/
│  └─ lib/
├─ test/
│  ├─ libTest/
│  ├─ integration/
│  └─ modelTest/
├─ templates/
├─ logs/
│  └─  *.log
├─ .gitignore
├─ .eslintrc
├─ README.md
├─ .editorconfig
├─ package.json
├─ server.js
└─ pre-commit.sh
```
<h4 id="Setup-for-development"> Setup for development </h4> 
 To contribute for this project you should follow this process:-
1. clone the repository
 ```
 > git clone https://github.com/STEP-tw/ludo-dvamps
 ```
2. Create a softlink to pre-commit hook file from hooks folder
 ```
  > ln -s ./pre-commit.sh .git/hooks/pre-commit
 ```
3. Install dependencies
 ```bash
 > npm install
 ```

<h4 id="Contribution"> Contribution </h4>


After preparing development environment , select a story that you want to work on and assign it to yourself.

As a pair follow ` TDD `, write tests to cover every line of code you added.

[Home](Home)
