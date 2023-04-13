We want to send xAPI statements to a learning record store (or, LRS). By following xAPI standards you can send to *any* xAPI-enabled LRS!

## Setting up an LRS

In this section, we will walk you through the process of setting up a Learning Record Store (LRS) using Veracity Learning. 

1. [Create an account on Veracity Learning](https://lrs.io/docs/manual/basics/#Creating-an-Account)
2. [Create an LRS](https://lrs.io/docs/manual/basics/#Creating-LRSs)
3. [Create an Access Key](https://lrs.io/docs/manual/basics/#xAPI-Access-Keys)

> :pencil2: **Access Key vs Login**  
> An access key is not the same thing as your Veracity login! The key is a unique identifier for your app. In our case the key consists of a username (key) and password (secret) pair. 

## Hook Up xAPI

At last! After setting up the Tweego Boilerplate and your LRS, organize your project files according to the following recommendations (or your own, if you so choose; this guide is following the file structure of this project):

1. Look inside the `src/scripts` folder, at the `config` directory. This directory will store your xAPI dependencies and configuration files.
2. Look in `xapi-config.js` inside the config directory, change the items after the parenthesis to your usrename and password. This project uses two LRS's, one for development and one for production. Just use the same one, or make two LRS's (and two keys) in Veracity!

> :pencil2: **A note on Security**  
> This method potentially exposes your key to the world. Depending on your project, this may or may not be OK. You can set up environment variables for your project, but that's outside the scope of this project. 

## Organize! 

Now, you should see the following file structure… in your sidebar… or something similar:

```
…
src
└── scripts
    ├── config
    │   ├── dependencies.js
    │   └── xapi-config.js
    ├── helpers
    │   ├── context.js
    │   ├── cookie-randomize.js
    │   ├── send-statement.js
    │   ├── sugar-cube-macros.js
    │   └── void-statement.js
    ├── statements
    │   ├── accessed.js
    │   ├── answered.js
    │   ├── chose.js
    │   ├── completed.js
    │   ├── interacted.js
    │   └── link.js
    ├── …
    ├── build.js
    ├── index.html
    └── souffle.html
```

The relevant parts are above. You can probably ignore everything else that isn’t in the diagram above. 

Tweego grabs all this stuff and jams it onto a single HTML page, so you can organize however you want — you just have to tell the compiler what to grab by adding the file to your `build.js` file:

```
const files = {
    // if you choose to include lists of files, only the included files will be compiled!
    js : [
        "config/dependencies.js", 
        "config/xapi-config.js", 
        "helpers/cookie-randomize.js", 
        "helpers/void-statement.js",
        "helpers/send-statement.js", 
        "helpers/context.js",
        "helpers/sugar-cube-macros.js",
        "statements/accessed.js",
        "statements/interacted.js",
        "statements/chose.js",
        "statements/answered.js",
        "statements/completed.js",
        "statements/link.js"
    ],
```

#### Config Folder

This contains your xAPI configuration files, and how it connects to the LRS. You need to add your authentication credentials here. 

#### Helpers Folder

This is just a place to store your reusable functions, which are often themselves parts of other functions. If you find yourself repeating the same code over and over, it's a good candidate for a helper function. For example, we use a function to set the xAPI statement and log its results in the console, instead of re-writing that code by hand every time we write a new statement! This keeps out code maintainable, because you only want to change one thing later on not dozens of things. 

#### Statements Folder

Here's the good stuff. We organized our xAPI statements by Verb. As the project grows, you might create sub-folders for different objects! 

> :exclamation: **Update `build.js`**  
> After adding new files, don't forget to update the `/build.js` file! 

## Compile the Code

First, our Twine app has TWO LRS's! Our preferred method is to separate test data from real user data. So, we use two Veracity LRSs. When we test, we compile using a development variable, and when we push to production were use a production variable. 

You need to tell Tweego which environment you're using before compiling if you want to use a similar setup! Look at `/scripts/xapi-config.js` and find the following lines:

```
// Set environment to 'development' or 'production'
setupXAPIConfig.environment = 'development'; 
```

Change `setupXAPIConfig.environment = 'development';` to either 

```
setupXAPIConfig.environment = 'development'; 
```

or

```
setupXAPIConfig.environment = 'production'; 
```

### Compile Commands

If you're in Visual Studio Code, go to `Terminal` -> `New Terminal`. A terminal window will open at the bottom of your editor. Type 

```
npm run build:test
```

to compile the project to the `/dist` directory. (this should be changed by the project owner to a `/test` directory later and is on the list). You should now see a file names `soufflé's.html` in your folder. You can double click it and run the Twine experience in your browser of choice! 

When you are ready for production, type

```
npm run build
```

and it will compile a `soufflé's.html` file to the project's root directory. 

Double-click, tinker, and enjoy!

