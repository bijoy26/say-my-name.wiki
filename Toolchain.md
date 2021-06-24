## What's a Toolchain?

A **toolchain** is a set of programming tools that is used to create and deliver a software product.

Each tool in the chain is itself a piece of software that serves a different function and is optimized to work together with other tools in the chain.
Ex- Gradle, Jenkins, Create-react-app etc.

## Components

A basic toolchains often include the following:

- **Compiler** -- used to generate executable code from the source code of a program.
- **Linker** -- links a set of program files together into a single program.
- **Debugger** -- used to test and debug programs.
- **Runtime libraries** -- used to interface with an operating system. It allows the program to reference external functions and resources. An API is an example of this.
- **Assembler** -- converts assembly language into code.

---

## JavaScript Build Toolchain

A JavaScript build toolchain typically consists of:

- A **package manager**, such as Yarn or npm. It allows to connect with a vast ecosystem of third-party packages, and easily install or update them.
- A **bundler**, such as webpack or Parcel. It lets you write modular code and bundle it together into small packages to optimize load time.
- A **compiler** such as Babel. It lets you write modern JavaScript code that still works in older browsers.

### Recommended JS toolchains-

- If you’re learning React or creating a new single-page app, use **Create React App**.
- If you’re building a server-rendered website with Node.js, try **Next.js**.
- If you’re building a static content-oriented website, try **Gatsby**.
- If you’re building a component library or integrating with an existing codebase, try **More Flexible Toolchains**.

---

## Create React App

**Create React App** is a build toolchain used for creating a new single page app.

It sets up the development environment to latest JavaScript features (using Babel) and optimizes the app for production (using Webpack).
It basically creates a _frontend build pipeline_ using packages from npm.

---

### References

- [reactjs docs](https://reactjs.org/docs/create-a-new-react-app.html)
- [techtarget.com](https://searchsoftwarequality.techtarget.com/definition/software-toolchain)
- Wikipedia
