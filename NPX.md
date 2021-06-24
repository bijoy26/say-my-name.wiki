## NPM 

**NPM (node package manager)** is the package manager to install packages both globally and locally. It helps to manage the versions and dependencies of the installed packages.

npm by itself doesn’t run any packages.

## What is NPX

The npx stands for **Node Package Execute** and it comes with the npm package manager.
It is an **npm package runner** that can execute any package from the npm registry without even installing that package.

It is also a CLI tool whose purpose is to make it easy to install and manage dependencies hosted in the npm registry.

## Why NPX?

Sometimes you might want to take a look at a specific package and try out some commands. But you cannot do that without **installing the dependencies** in your local _node_modules_ folder.

That’s where npx comes in.

## How to Run with NPX?

Running `npx package-name`, you can save some disk space and simply use them only when you need them.

This also means your global variables will be less polluted.

## Run code directly from GitHub

You can use npx to run any GitHub gists and repositories!

`npx https://gist.github.com/Tynael/0861d31ea17796c9a5b4a0162eb3c1e8`

## Test different package versions

npx makes it extremely easy to test different versions of a Node.js package or module.

First get the dist tags of a package. **Dist tags** provide aliases for version numbers which makes it so much easier to type.

`$ npm v create-react-app`

**Output:**

```
dist-tags:

canary: 3.3.0-next.38
latest: 4.0.3
next: 4.0.0-next.117
```

Then use npx to try out the next dist tag of create-react-app which will create the app inside a **sandbox directory**.

`$ npx create-react-app@next sandbox`

npx will temporarily install the next version of create-react-app, and then it’ll **execute** to scaffold the app and install its dependencies.

## References

- geeksforgeeks
- freecodecamp
