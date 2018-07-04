Linting is one of the easiest ways to verify that the code you're writing is going to work. Since it doesn't just check for style (whether there's a space at the end of the file), but also checks that code will run properly (don't redefine that constant), helps reduce clutter (that variable you defined is never used), and can even help reduce complexity (checking how many logical paths a function contains). And the best thing is that it's easy to setup and a cinch to implement.

In this course we'll be installing the ESLint extension to VS Code, and using the [Standard](https://github.com/standard/standard) set of linting rules.

(This short walk through assumes that you have installed VS Code and node (and hence npm) on your system)
First, you'll want install the extension in VS Code. To do that click the square(-ish) `Extensions` button on the left side of the interface.

There you can search for `ESLint` and select the extension by `Dirk Baeumer` (it has about 9m downloads at the time of writing). Select install, then reload the interface once it's been installed.

Now that we've got the extension installed we can install ESLint itself. There are generally two ways you can install any npm package: either _globally_ or _locally_. The ESLint `Getting Started` docs are [here](https://eslint.org/docs/user-guide/getting-started). Generally we'll want to install ESLint locally so that we can make sure it always a part of our project, no matter who is working on it.

To start you'll need to make sure that you have a `package.json` file in the project you're installing ESLint into. If you do not, run the command `npm --init` and follow the prompts. The `package.json` file is what helps to manage your project and associated packages you have installed. In order to install packages with npm you'll need to have one of these in your project.

Once you are sure you have a `package.json` file, run the command `npm install eslint --save-dev`. The `--save-dev` flag means that it will be added to the `devDependencies` section of your `package.json` file. This section is reserved for packages that are used only during development. When the project is built, dev dependencies will not be packaged with the build. This makes sense for something like ESLint; we don't need to lint in production!

Once you've installed ESLint, you'll need to initialize it. Luckily it comes with an easy script to make this happen. The executable for ESLint is in the `./node_modules/.bin/` folder. Run `./node_modules/.bin/eslint --init`, and follow the prompts:

1. Select `Use a popular style guide`
2. Choose `Standard (https://github.com/standard/standard)`
3. Select `Javascript`

When prompted select `Yes` to install additional dependencies. You should now have ESLint working in your project. Note: You may need to reload VS Code for it to take effect.

### OPTIONAL: Activate Auto Fix on Save!

The ESLint extension comes with some environment settings you can play around with. One that I suggest enabling in particular is the `eslint.autoFixOnSave` feature. This will run the equivalent of `eslint --fix` on the current file each time you save it, basically automating the majority of your style linting!

To do this click on the gear icon on the bottom left of the interface and select `Settings`. This will open a list of all possible workspace/user settings for VS Code (including all settings that come with the various extensions you have installed), and two blank (if you haven't setup any settings yet) JSON configuration files.

One file is for the workspace, this is kept for just the single folder structure you currently have open. Putting settings in each workspace can be useful if you work on several different projects that require different settings. For example, if you're programming in Python you'll want the tab size to be 4 spaces, but in JS you'll want it to be 2 spaces, this is the kind of thing that you can keep in separate workspace settings files.

The other file is a user settings file, which acts as your global configuration file in VS Code. You can change which file you want to add rules to by clicking their tab at the top of the screen.

When you've got your preferred configuration file selected, search for `eslint.autoFixOnSave` in the search bar at the top of the page. Once you've found it in the left pane, click the pencil edit icon on the left side of it and select `true`. You should see the rule automatically populate into your configuration file with the correct setting!

For more information on settings in VS Code checkout the docs [here](https://code.visualstudio.com/docs/getstarted/settings).

