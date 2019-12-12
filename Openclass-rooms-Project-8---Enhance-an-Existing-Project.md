**# Overview**

In this project, I was provided with an already existing app by OpenClassroom. The codebase belongs to the famous TodoMVC Project, the language they chose was Vanilla JS.
The application's architecture is based on MVC i.e. Model, View and Controller.


### The core features of the application are:
* Ability to create and add ToDo.
* Edit existing ToDos.
* Mark/Unmark ToDos as completed.
* Clear completed ToDos.
* Delete ToDos.

The basic idea of MVC Architecture is that a user sees a view when entered the correct URL as routes are handled by Controllers to render view, some controllers also help in triggering the manipulation in models and then the views are updated with the changes in the data. The below image can define the flow in a better way.
 
 ![mvc image ](http://quaytechsystems.co.uk/wp-content/uploads/2018/06/quaytech-systems-blog-not-as-smart-mvc.png)
 
 
### MVC Model

**The Model** 
component corresponds to all the data-related logic that the user works with. This can represent either the data that is being transferred between the View and Controller components or any other business logic-related data.

**View**
The View component is used for all the UI logic of the application. 

**Controller**
Controllers act as an interface between Model and View components to process all the business logic and incoming requests, manipulate data using the Model component and interact with the Views to render the final output. 
 
**Goals of this project includes:**
 * Understand the codebase
 * Find and fix the bugs
 * write tests using [jasmine](https://jasmine.github.io/)
 * optimize the performance
 * perform audits to compare performance with the competitor's application.

### **Project Structure**

***

The basic file system tree of the project looks like this:

```├── index.html
   ├── js
   ├── license.md
   ├── node_modules
   ├── package.json
   ├── package-lock.json
   ├── README.md
   └── test
3 directories, 5 files.
```

The `root` directory contains few important files like:

**index.html**: This is the landing page of our ToDo application. All the CSS and JS are loaded. The route is '/', hence the controller shows all Todos by default.
**license.md**: This file contains license details for the code.
**package.json**: This file contains the package's information, version, author and all installed packages used in the project.
**package-lock.json**: This file contains the locked configuration of the node_modules, this changes if we change package.json and run `npm i`
**README.md**: This file contains basic information about the project.

### **Directories**

***

**/js/**

```js
├── app.js
├── controller.js
├── helpers.js
├── model.js
├── store.js
├── template.js
└── view.js
```
## /node_modules/
** node_modules**
```
├── jasmine-core
├── todomvc-app-css
└── todomvc-common

3 directories, 0 files.
```
## /test/
**test**
```
├── ControllerSpec.js
└── SpecRunner.html

0 directories, 2 files.
```

# Project Goals

***

**Bug Fixes**
There were 2 bugs that I found on the application.
_**Bug 1 (Typo @ ` /js/controller.js:95`)**_
An extra d in function name prevented from adding new todos.

***
### initial code on the project 
```
Controller.prototype.adddItem = function (title) {
     var self = this;
     if (title.trim() === '') {
         return;
     }
```

### Code fix 
```
Controller.prototype.addItem = function(title) {
    var self = this;
    if (title.trim() === "") {
      return;
    }

```

## Bug 2 (ID Duplication Check @ `/js/store.js:83`)
The IDs generated for the new todo were not checked for uniqueness, which will lead to duplication of ID in HTML

***

### initial code on the project 
```
// Generate an ID
var newId = ""; 
var charset = "0123456789";
for (var i = 0; i < 6; i++) {
    newId += charset.charAt(Math.floor(Math.random() * charset.length));
}
```


### Code After fix:
```
// Generate an ID
var newId = "";
var charset = "0123456789";
let isUnique = false;
```
