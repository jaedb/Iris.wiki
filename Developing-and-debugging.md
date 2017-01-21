### Working with Iris

Iris is a javascript application built with [React](https://facebook.github.io/react/) and [Redux](http://redux.js.org/docs/introduction/). Iris is open-source software and you are welcome to experiment with it, however you must credit the authors and never charge for it's use.


### Setting up your development environment

To develop Iris, you need to run it from a local directory that you can manage. You will also need to recompile the code once you've made your changes.

1. Remove previous installations of Iris (eg `pip uninstall Mopidy-Iris`)
2. Clone this repository `git clone git@github.com:jaedb/Iris.git ./` to your local system
3. Install [Node.js and NPM](https://docs.npmjs.com/getting-started/installing-node)
4. Install all dependencies `npm install`
5. Compile Iris `npm run dev` for unminified test builds (and `npm run prod` for final minified code)
6. Install Iris in develop mode `python ./setup.py develop`
7. Run Mopidy `mopidy`


### Debugging

You can trace issues using Iris' debug tools, found under _Settings_ > _Debugger_. To use these to their full capacity, you need to be running Iris in test mode. This is simply an alternative html file that uses the unminified build with logging capabilities, eg `http://localhost:6680/iris/test.html`.

When compiling your code for debugging, you must run `npm run dev` in order to compile unminified code.

When in test mode, you can access the full Redux store by typing `window._store.getState()` into your browser's developer console (ie Firebug).