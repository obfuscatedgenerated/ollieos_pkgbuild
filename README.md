# OllieOS Package Build System (pkgbuild)

[Click here for a template package!](https://github.com/obfuscatedgenerated/ollieos_test_pkg)

As of current, packages can only be programs (as opposed to libraries). They are installed to the system's `/usr/bin` directory and are run from the command line. They are not imported into other programs. (Note: the built in programs are found in `/bin` instead, as they are built into the system itself. They are not packages.)

The type interfaces of the OllieOS system to build against are installed through npm using the website's git repo. Types are automatically generated into the types branch on every push to main, so new types may appear before the new OS is published to the web. Webpack and Typescript are used to build the package.

Each program should be bundled to 1 file. Userspace programs run isolated (in a worker, or a sandboxed frame if they set `needs_dom`), so they should bundle everything they depend on. Programs should also set `compat: "3.0.0"`, as OllieOS 3 won't run programs written for an older major version.

If you wish to instead only write JavaScript, write directly to the output file instead and jump to the [Completing the package](#completing-the-package) section.

## Building with the OllieOS system

If you are using the template package, you can ignore this section. You just need to use `npm run build` to build the package.

`npm i --save-dev obfuscatedgenerated/ollieos_pkgbuild webpack-cli typescript@5`

Now import pkgbuild into your webpack.config.js and set up your package.

Example:

```js
/* eslint-env node */
/* eslint-disable @typescript-eslint/no-var-requires */

const pkgbuild = require("ollieos_pkgbuild");

// EDIT THIS OBJECT TO ADD MORE PROGRAMS OR CHANGE THE FILE PATHS/NAMES
// key: the name of the program (must match the name in the program's metadata)
// value: the path to the entry point, or an object with the entry point and the program's metadata (see below)
const programs = {
    "hwpkg": "./src/index.ts",
    // "hwpkg2": "./src/index.ts",
    // "hwpkg3": {entry: "./src/hwpkg3.ts", metadata: {name: "hwpkg3", description: "...", usage_suffix: "", arg_descriptions: {}, compat: "3.0.0"}},
};

// EDIT THIS ARRAY TO ADD DEPENDENCIES FOR THE VERSION CURRENTLY BEING BUILT
// format: name@version
const deps = [];

// EDIT THIS TO CHANGE THE HOMEPAGE URL
const homepage_url = "https://ollieg.codes";


// EDIT THIS OBJECT TO DEFINE ADDITIONAL WEBPACK EXTERNALS
// key: the name of the module
// value: the external name
const externals = {};

// EDIT THIS ARRAY TO DEFINE ADDITIONAL FILES TO BE INCLUDED IN THE PACKAGE
const additional_files = [
    // "./path/to/file.txt",
    // {local_path: "./path/to/file.txt", pkg_path: "custom_name.txt"},
    // {local_path: "./path/to/image.png", pkg_path: "images/image.png", binary: true}
];

// EDIT THIS OBJECT TO DEFINE TRIGGERS TO RUN ON INSTALL/REMOVAL
// key: the name of the trigger
// value: any data to pass to the trigger
const triggers = {
    // "create_trigger": "trigger-program",
    // "register_service": "path/to/service.json",
};

module.exports = pkgbuild(programs, deps, homepage_url, externals, triggers, additional_files);
```

Build with `npx webpack --mode=production`.

The system is set up automatically to use the version from the package.json file and a README file if found.

Each program's metadata (everything in its default export except `main` and `completion`) is read from the built program and written into a header at the top of it, and alongside it as `<program>.json` for older versions of OllieOS. To leave out the `.json`, pass an object with `entry` and `as_json: false` instead of a path. To read the metadata, the built program is imported in Node, so any code outside of the program's functions will run at build time. If your program needs to do work outside of program scope (e.g. touching `document` when it loads), the build will fail. In that case, provide the metadata yourself by passing an object with `entry` and `metadata` instead of a path, as with `hwpkg3` above. It's still a good idea to keep work inside your functions where you can, as the program is loaded again for every completion and thread it runs.

Additional files are installed to `/usr/lib/<package name>`, keeping their pkg paths. Programs are found by their top level `.js` files, so an additional file can't be a top level `.js` file, or a `.json` file named after one of your programs. Put these in a subdirectory instead (e.g. `pkg_path: "lib/helper.js"`).

There are no built in externals other than `ollieos` (which only provides types). Externals you define yourself are only available to kernelspace programs, as nothing provides them inside an isolated program.

If you require more customised behaviour, you can pass export your own webpack configuration object, but ensure you add the hooks as plugins (import them from the pkgbuild module). Note that `write_program_metadata` is asynchronous, so it must be tapped with `tapPromise` on `afterEmit`.
You will also need to ensure your programs are only ever bundled as their own single files, named after the program.


## Completing the package

Once you have the final script ready to be published, you should then write the package info file. If you used the build system, these details will be generated automatically from the npm `package.json`. **The package info file is shared across all versions of the package and does not change for each iteration.** It should be named `pkg.json` and take this format (example):

```json
{
    "latest_version": "1.0.0",
    "latest_timestamp": 1689109292000,
    "type": "program",
    "description": "A simple example package for OllieOS",
    "author": "obfuscatedgenerated",
    "license": "MIT",
    "repo_url": "https://github.com/obfuscatedgenerated/ollieos_test_pkg",
    "homepage_url": "",
    "long_desc": "This is a longer description of the package. If you do not wish to include a long description, you may omit this field."
}
```

The type field exists only for forwards compatibility and should always be set to "program" for now.

The latest_timestamp field is the time the package was built, in milliseconds since the Unix epoch.

---

These files may then be published to the package repo in the following directory structure from the root of the repo (example):

```
provided.txt
pkgs/
    hwpkg/
        versions.txt
        pkg.json
        1.0.0/
            meta.json
            hwpkg.js
            hwpkg.json
```

The `dist` directory generated by the build system is the entire directory in the repo for the package (e.g. dist -> pkgs/hwpkg/).

Each program is a pair of files at the top level of the version directory: `programname.js` and `programname.json`. For example, the directory structure indicates a program named `hwpkg` in a package named `hwpkg`. If it also contained `test.js` and `test.json`, it would indicate a program named `test` in the package. The file names must match the program names, as the OS looks programs up by name. The `.json` file is the program's metadata (its default export, without `main` and `completion`), and its `name` must match the file name.

**Programs must be at the top level of the version directory, along with the meta.json file. A top level `.js` file without a matching `.json` file is treated as an old style package and will be refused.** Any other files (such as additional files) may be placed in subdirectories, and are installed to `/usr/lib/<package name>`, keeping their paths. The names `pkg`, `meta` and `programs` are reserved and can't be used for programs.

The meta.json file provides vital information about the version of the package such as a file listing and dependencies. It is automatically generated by the build system. This file is used to download each file specified. The deps field is an array of dependencies for the package. Each entry should be in the format `name@version`. The externals field must be set to `"global"`, or the package will be refused. Example:

```json
{
  "files": [
    "hwpkg.js",
    "hwpkg.json"
  ],
  "version": "1.0.0",
  "deps": [],
  "triggers": {},
  "build_timestamp": 1727478000908,
  "externals": "global"
}
```

The versions.txt file provides a list of versions of the package, one per line. It is automatically edited by the build system.

Source maps should not be published. The provided.txt file is managed at the root of package repo, listing package names followed by newlines. It should be automatically updated by the package repo (e.g. using GitHub Actions).

It will then be installable inside OllieOS using the following command (example):

```
pkg add hwpkg
```

It can be queried using the following command (example):

```
pkg info hwpkg
```

It can be removed using the following command (example):

```
pkg remove hwpkg
```

## Getting developed programs into OllieOS (for testing)

Included in this package is a simple script to serve the contents of your dist directory over HTTP, as well as a WebSocket server to notify of changes.

To use it, run the following command from the root of your package project (where the dist directory is):

```
npx ollieos-pkg-serve
```

Your package.json scripts will probably end up something like this, where you can use `npm run dev` to both automatically rebuild and serve the package:

```json
"scripts": {
  "build": "webpack --mode=production", 
  "watch": "webpack --watch --mode=development", 
  "dev": "concurrently \"npm:watch\" \"npx ollieos-pkg-serve\""
},
```

(Of course remembering to install the dev dependencies with `npm i --save-dev concurrently webpack-cli typescript@5 https://github.com/obfuscatedgenerated/obfuscatedgenerated.github.io#types https://github.com/obfuscatedgenerated/ollieos_pkgbuild` first.)

This then gives you 2 options to get the files into OllieOS for testing:

### Option 1 - automatic updates with live-pkg

First, install the dev tool group if you haven't already:

```
pkg add dev
```

Now, from the directory you want to test in, you can run the `live-pkg` command to automatically download and update the package files whenever they change:

```
live-pkg
```

The files are synced into your current directory, updating whenever they change. Then you simply run the program by its relative path.

### Option 2 - manual download with webget

The served files will update in real time. You can then use `webget` to copy the program files to OllieOS. Remember that each program needs both its `.js` and `.json` file.

For example, `webget http://localhost:3006/1.0.0/hwpkg.js ./hwpkg.js` and `webget http://localhost:3006/1.0.0/hwpkg.json ./hwpkg.json` to download the hwpkg program to the system.

You can then run the program by its relative path.
