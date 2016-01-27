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
  "main": "index.js",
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
  "main": "index.js",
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