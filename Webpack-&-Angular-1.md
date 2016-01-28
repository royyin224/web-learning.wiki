#[webpack](https://webpack.github.io/) + [angular 1](https://angularjs.org/)
**_Roy Yin@2016.01.26_**

To make this combination happen, first of all, you need to install both of them, as for how to install them, I believe there are plenty of guide out there in the wild that can explain this matter better than I do; Also, I'll be using [Node.js](https://nodejs.org/en/) for this project.

For my personal experience, I installed them as global package through npm, since I'm planning to work with them for quite a while, maybe not so much with angular 1, because I'm eager to try out the angular 2, though angular 1 is still more stable at this moment.

Now that we have both of them installed, let's start the combination!

##1. Create a project.

Execute the following shell command:
```shell
npm init
```
after responding to some basic questions, it should end up into something like this:
```json
{
  "name": "web-learning-exercise",
  "version": "1.0.0",
  "description": "exercise for web-learning",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [
    "web",
    "learning",
    "exercise"
  ],
  "author": "Roy.Yin <ishien224@gmail.com> (https://github.com/royyin224",
  "license": "MIT"
}
```
##2. Adding dependencies

If you installed the webpack and angular 1 as global package like I do, you will need to manually modify your `package.json` into this
```json
{
  "name": "web-learning-exercise",
  "version": "1.0.0",
  "description": "exercise for web-learning",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [
    "web",
    "learning",
    "exercise"
  ],
  "author": "Roy.Yin <ishien224@gmail.com> (https://github.com/royyin224",
  "license": "MIT",
  "devDependencies": {
    "webpack": "^1.12.9"
  },
  "dependencies": {
    "angular": "^1.4.8"
  }
}
```
otherwise, execute following shell commands to install them locally as this projects dependencies:
```shell
npm install -D webpack
npm install --save angular
```

##5. Webpack configuration

After installation, let's do some basic configurations on webpack.

Webpack takes a js file ```webpack.config.js``` as it configuration file, yes, it is a js file and not a json file, which means that you can put some logic inside of your configuration file, turning it into a dynamic configuration.

>#####Side note about webpack
>Since the webpack is a module bundler that can deal with module dependencies as well, let's see 
>the basic commands to define and refer to a module.
>
>**Define**:
>To define a module in webpack environment, you must use the ```module.export```, any thing put
>into this variable, will be returned when it is required by another module, i.e., if in a js
>file named ```myModule.js``` you set the ```module.export``` with number ```2```, whenever you reference
>```myModule```, it will return number ```2``` to you, and if you set the ```module.export``` with a
>```function```, then a reference to ```myModule``` will return the same ```function``` to you.
>
>**Refer**:
>To reference any module, made by you or others, you must call the function ```require```, pass 
>the file path into this function (we will describe the file path resolution later), create a
>variable to hold the return value and that's it!
>
>Also, by holding the value returned by calling the ```require``` function is one way to refer
>to module, it is possible to just call the ```require``` function without holding it returned
>value
>
>Ex.: in ```myModule.js```
>```
var myName = 'Roy';
module.exports = function() {
    return myName;
};
```

##4. Hello world!

Now that we have everything set, let's try to build an angular hello world application.

There are many ways to organize your application, each with their own advantage, for this example, I'm organizing it as follow:
```
web-learning-exercise\
    |--app
        |--builds
            |--[Built files]
        |--modules
        |--index.html
        |--index.js
    |--node_module
        |--[Node.js modules]
    |--package.json
```