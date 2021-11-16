## Release Notes

Latest version: ![Version](https://img.shields.io/github/package-json/v/ucoline/fkit)

You can see more releases on [GitHub](https://github.com/ucoline/fkit/releases)

## Requirements

- [Webpack](https://webpack.js.org/) >= 5
- [Node.js](https://nodejs.org/en/) >= 10.13.0 (LTS)

## Installation

First, let’s make sure that your development environment is ready.

* If you don’t have **Node.js** installed, [install it from here](https://nodejs.org/). You’ll need Node.js version **10.13** or later.
* You’ll be using your own text editor and terminal app for this tutorial.

If you are on Windows, we recommend [downloading Git for Windows](https://gitforwindows.org/) and use **Git Bash** that comes with it, which supports the UNIX-specific commands in this tutorial.

### Create a Fkit app

To get Fkit app using git clone, open your terminal and run the following command:

```sh
git clone https://github.com/ucoline/fkit.git
```

You now have a new directory called `fkit`. Let’s cd into it:

```sh
cd fkit
```

Then, run the following command to install **npm modules**:

```sh
npm install
```

Start the local development server:

```sh
npm run start
```

This starts your development environment accessible by default at [http://localhost:8080/](http://localhost:8080/)

Congratulations 🎉🎉🎉 Now you’re ready to make changes to your pages!

Try editing the home page in `src/pages/index.html`. Saved changes will live reload in the browser.