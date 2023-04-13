We want to send xAPI statements to a learning record store (or, LRS). By following xAPI standards you can send to *any* xAPI-enabled LRS!

## Setting up an LRS

In this section, we will walk you through the process of setting up a Learning Record Store (LRS) using Veracity Learning. 

1. [Create an account on Veracity Learning](https://lrs.io/docs/manual/basics/#Creating-an-Account)
2. [Create an LRS](https://lrs.io/docs/manual/basics/#Creating-LRSs)
3. [Create an Access Key](https://lrs.io/docs/manual/basics/#xAPI-Access-Keys)

> :pencil2: **Access Key vs Login**  
> Ann access key is not the login! This is a unique identifier for your your application when it interacts with the LRS API. In the case of an xAPI LRS, the access key usually consists of a username (key) and password (secret) pair. These credentials are different from the login credentials you use to access the LRS management dashboard. 

## Hook Up xAPI

At last! After setting up the Tweego Boilerplate and your LRS, organize your project files according to the following recommendations (or your own, if you so choose; this guide is following the file structure of this project):

1. Look inside the `src/scripts` folder, at the `config` directory. This directory will store your xAPI dependencies and configuration files.
2. Look in `xapi-config.js` inside the config directory, change the items after the parenthesis to your usrename and password. Thhis project uses two LRS's, one for development and one for production. Just use the same one, or make two LRS's (and two keys) in Veracity!

> :pencil2: **A note on Security**  
> This method potentially exposes your key to the world. Depending on your project, this may or may not be OK. You can set up environment variables for your project, but that;s outside the scope of this project. 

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

The relevant parts are above. You can probably ignore everything else that isn;t in the diagram above. 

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

This contains your xAPI confiuration files, and how it connexts to the LRS. You need to add your authenticatino credentials here. 

#### Helpers Folder

This is just a place to store your reusable functions, which are often themselves parts of other functionos. if you find yourself repeating the same code over and over, it's a good candidate for a helper function. For example, we use a function to set the xAPI statement and log its results in the conole, instead of re-writing that code by hand every time we write a new statement! This keeps out code maintainable, because you only want to change one thing later on not dozens of things. 

#### Statements Folder

Here's the good stuff. We organized our xAPI statements by Verb. As the project grows, you might create sub-folders for different objects! 

> :exclamation: **Update `build.js`**  
> After adding new files,don;t forget to update the `/build.js` file! 
