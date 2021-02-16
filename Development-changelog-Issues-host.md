Errors/Issues:

Feburary 15/2021:

Issue setting up project to work, error:

The CLI moved into a separate package: webpack-cli
Please install 'webpack-cli' in addition to webpack itself to use the CLI
-> When using npm: npm i -D webpack-cli
-> When using yarn: yarn add -D webpack-cli
internal/modules/cjs/loader.js:960
  throw err;
  ^

Error: Cannot find module 'webpack-cli/bin/config-yargs'
Require stack:
- H:\CodingProjects\Web Projects\Pathfinder Project\PathfinderWebFrontend\node_modules\webpack-dev-server\bin\webpack-dev-server.js
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:957:15)
    at Function.Module._load (internal/modules/cjs/loader.js:840:27)
    at Module.require (internal/modules/cjs/loader.js:1019:19)
    at require (internal/modules/cjs/helpers.js:77:18)
    at Object.<anonymous> (H:\CodingProjects\Web Projects\Pathfinder Project\PathfinderWebFrontend\node_modules\webpack-dev-server\bin\webpack-dev-server.js:65:1)
    at Module._compile (internal/modules/cjs/loader.js:1133:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1153:10)
    at Module.load (internal/modules/cjs/loader.js:977:32)
    at Function.Module._load (internal/modules/cjs/loader.js:877:14)
    at Function.executeUserEntryPoint [as runMain] (internal/modules/run_main.js:74:12) {
  code: 'MODULE_NOT_FOUND',
  requireStack: [
    'H:\\CodingProjects\\Web Projects\\Pathfinder Project\\PathfinderWebFrontend\\node_modules\\webpack-dev-server\\bin\\webpack-dev-server.js'
  ]
}
npm ERR! code ELIFECYCLE
npm ERR! errno 1
npm ERR! PathfinderWebFrontend@1.0.0 watch: `webpack-dev-server --inline --hot`
npm ERR! Exit status 1
npm ERR!
npm ERR! Failed at the PathfinderWebFrontend@1.0.0 watch script.
npm ERR! This is probably not a problem with npm. There is likely additional logging output above.

npm ERR! A complete log of this run can be found in:
npm ERR!     C:\Users\Shad\AppData\Roaming\npm-cache\_logs\2021-02-16T00_43_42_301Z-debug.log

**Solutions:**

Potential Solution found here:
https://stackoverflow.com/questions/59611597/error-cannot-find-module-webpack-cli-bin-config-yargs
