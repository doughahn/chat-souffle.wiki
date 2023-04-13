# What is Tweego?

You can download twine as a graphical app, and start building a simple story right away. You get an interface that shows each "passage" or "scene" in your twine experience:

![The default Twine app. It is easy to use, but more appropriate for simple projects.](https://i.imgur.com/4Jm0BIm.png)

However, the Twine app is limited. For example, you can only have one universal js file in it, and if you're writing a lot of xAPI statements that file will get unwieldily fast! Our project needed a lot of custom code, so we chose to use Tweego. 

[Tweego](http://www.motoslave.net/tweego/) is a command-line compiler for Twine games that provides several advantages over the Twine GUI app. While the Twine app is a great starting point for creating interactive fiction, Tweego allows for a more flexible and powerful development experience. That means you can use your preferred coding environment! This was our developer's preferred environment; not the file organization with xapi js statement organized by verb. 

![Visual Studio Code running Tweego to organize files](https://i.imgur.com/kTmI9DY.png)

#### Benefits of Tweego:

- **Choice of code editor**: Tweego allows you to use any code editor of your choice, such as Visual Studio Code, Sublime Text, or Atom. This enables you to take advantage of features like syntax highlighting, code folding, and version control.
- **Better file organization**: With Tweego, you can organize your project files in a more structured way, separating passages, stylesheets, and scripts into different folders. This makes it easier to manage and maintain your project as it grows in complexity.
Syntax highlighting: By using a code editor with syntax highlighting support for Twee, you can quickly identify errors and improve the readability of your code.
- **Integration with version control systems**: Tweego allows you to work with version control systems like Git, making it easier to collaborate with others, track changes, and maintain multiple versions of your project. This means you can *collaborate* with other authors.
- **Automation and build tools**: With Tweego, you can integrate your Twine project into an automated build process or use build tools like Webpack or Gulp, which can help optimize your project's performance and streamline your development workflow. This project will use some basic NPM commanbds to build your project. 

#### Install Tweego

You will need to use your command line. 

1. Get [NodeJS](docs/installing-node.md) if needed. 
1. Visit the Tweego [GitHub releases page](https://github.com/tmedwards/tweego/releases).
1. Download the appropriate Tweego version for your operating system (Windows, macOS, or Linux).
1. Extract the downloaded ZIP file to a location of your choice.
1. Add the extracted folder to your system's PATH environment variable. This will allow you to run the tweego command from anywhere in your terminal or command prompt. You can follow [these instructions](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/) for Windows 10, or [these instructions](https://coolestguidesontheplanet.com/add-shell-path-osx/) for macOS.

We used the [Tweego boilerplate](https://github.com/ChapelR/tweego-setup) to start this project. Please refer to their readme for full documentation. 

## Install Visual Studio Code (recommennded)

If you already know how to code and have an editor, then you can skip this part. However Visual Studio Code is free and has some excellent built-in extensions for Tweego!

1. Visit the Visual Studio Code [download page](https://code.visualstudio.com/Download).
1. Download the installer for your operating system (Windows, macOS, or Linux).
1. Run the installer and follow the installation instructions.

### Install the Twee Syntax-Highlighting Extension

1. Open Visual Studio Code.
1. Click on the Extensions view icon on the sidebar or press Ctrl+Shift+X.
1. Search for "Twee" in the search bar.
1. Locate the "Twee 2 Language Tools" extension by Daniel C. Sobral and click the Install button.

## Set up the Tweego Boilerplate

1. Visit the [Tweego Boilerplate GitHub page](https://github.com/ChapelR/tweego-setup).
1. Click on the green "Code" button and choose "Download ZIP."
1. Extract the downloaded ZIP file to a location of your choice.
1. Open Visual Studio Code and click on "File" > "Open Folder" or "Open Workspace" (depending on your OS).
1. Select the extracted Tweego Boilerplate folder. Visual Studio Code will now open the folder, and you can start working on your Twine game.

To build and run your game, follow instructions on [the documentation](https://github.com/ChapelR/tweego-setup#basic-tweego-setup-v3). 

## File Organization & Setup

In this section, we'll discuss how to organize your JavaScript files for better maintainability and how to control the loading order of your files. It's crucial to load your scripts in the correct order. Incorrect script loading can lead to unexpected behavior and errors in your game!

### Organizing JavaScript Files into Directories

It's a good practice to organize your JavaScript files into different directories based on their purpose. For a Twine project with xAPI integration, you can create the following directories inside the `src/scripts` folder:

- `config`: This directory can hold configuration-related files such as `dependencies.js` and `xapi-config.js`.
- `helpers`: This directory can contain helper functions and utility scripts that you can re-use across templates.
- `statements`: This directory can store xAPI statement files for different xAPI verbs. Our recommendation is to create a separate file for each verb your project uses, although a very small project might only need one fole, wnd another project might need subdirectories for verbs! 

### Controlling the Loading Order of JavaScript Files

By default, JavaScript and CSS files are loaded from the `src/scripts` and `src/styles` directories in any order. To control the loading order of your JavaScript files, you can modify the files object located at the top of the /build.js file.

Here's an example of a recommended setup for the files object as they appear in this project's `/build.js` file:

```
// list of javascript and CSS files (optional)
// leave the arrays empty and the files in the relevant folders will be compiled in the order provided by the OS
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
        "statements/preferred.js",
        "statements/answered.js",
        "statements/completed.js",
        "statements.js"
    ],
    css : [
        // if order of files is important, list them here in the correct order
    ]
};
```

By listing your JavaScript files in the desired loading order within the js array, you can ensure that the files are loaded correctly during the build process.

By following these recommendations, you can improve the organization and maintainability of your Twine project, ensuring that your code is easy to navigate and modify as your project grows in complexity.