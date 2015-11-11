`ntm` is useful for monkey-patching things for the back-end. If you want to just monkey-patch the thing on the front-end you may want to do that on your front-end packager, *if* you have one. For example, if you use `browserify`, you might wanna use a Browserify transform instead.

Let's look at an example here. Suppose you want `fs-promise` to just use native promises. `fs-promise` depends on `any-promise` for promise loading.

Take note that this example scenario will only work on simple, single-script modules. For other scenarios you might have some additional work to do.

You *can* install `ntm` right now, but it'll do nothing.

First, create a `mod` directory in your module root. Then install `ntm`.

*module directory*
```
ntm-example
- mod/
- node_modules/
  - fs-promise
  - ntm
- index.js
- package.json
```

Next, create an install script that will load the main file of `fs-promise`, monkey-patch it as desired, and copy it to your `mod` directory.

*install.js*
```javascript
const FS = require('fs')
const Path = require('path')

// read the main file of fs-promise
let src = FS.readFileSync(require.resolve('fs-promise'), { encoding: 'utf8' })
// replace any call to require `any-promise` to the `Promise` global
src = src.replace(`require('any-promise')`, 'Promise') 
// write to `mod` directory
FS.writeFileSync(Path.join(__dirname, 'fs-promise.js'), { encoding: 'utf8' })
```

Now install `ntm`, or if it is already installed, re-run the installation script:
```javascript
cd node_modules/ntm
npm run postinstall
cd ../..
```

Now you can call the monkey-patched `fs-promise` wherever:
*index.js*
```javascript
const FS = require('mod/fs-promise')
```