* Download the files as a zip and extract them in your dev environment or use git to do it.
* Log into your development environment in the atlassian product
* Log in to forge using 
        `forge login`
  * ### Log in with:
        `<your email address @ whatever.com>`
        and your API token (created for forge testing): 
        `45345345345345345345344AC31`
* CD into your local directory where you added the original files
* `$ cd <your dev path>/jira-node-time`
* `npm install --legacy-peer-deps`
* `$ cd ./static/node-time`
* update the manifest to remove the app id like the one below:
  `app:
    id: ari:cloud:ecosystem::app/a1585cde-1ca6-4765-8d9b-032c989273d9`
* try to register the app
  `$ (cd ../../; forge register)`

`Warning: Your version of Forge CLI is out of date. We recommend you update to the latest version to get the latest features and bug fixes.
Run npm uninstall -g @forge/cli followed by npm install -g @forge/cli to update from version 6.4.0 to 6.4.1.`
* If you get a cli warning fix that then try registering again
  i.e.  `$ npm uninstall -g @forge/cli`
        `$ npm install -g @forge/cli`
        `$ (cd ../../; forge register)`
        Registering the app to you.
        Press Ctrl+C to cancel.
        Name your app. The app name can include dashes, spaces, and underscores.
        ? Enter a name for your app: *<node-time or whatever>*

        ✔ Registering app...
        ...

* `npm install --legacy-peer-deps`
* `$ npm audit fix
    npm ERR! code ERESOLVE
    npm ERR! ERESOLVE could not resolve
    npm ERR!
    npm ERR! While resolving: @atlaskit/css-reset@6.0.5
    npm ERR! Found: react@17.0.2
    npm ERR! node_modules/react
    npm ERR!   react@"^17.0.2" from the root project
    npm ERR!   peer react@">=17" from @reactflow/background@11.0.3
    npm ERR!   node_modules/@reactflow/background
    npm ERR!     @reactflow/background@"11.0.3" from reactflow@11.1.2
    npm ERR!     node_modules/reactflow
    npm ERR!       reactflow@"^11.1.2" from the root project
    npm ERR!   8 more (@reactflow/controls, @reactflow/core, ...)
    npm ERR!
    npm ERR! Could not resolve dependency:
    npm ERR! peer react@"^16.8.0" from @atlaskit/css-reset@6.0.5
    npm ERR! node_modules/@atlaskit/css-reset
    npm ERR!   @atlaskit/css-reset@"^6.0.1" from the root project
    npm ERR!
    npm ERR! Conflicting peer dependency: react@16.14.0
    npm ERR! node_modules/react
    npm ERR!   peer react@"^16.8.0" from @atlaskit/css-reset@6.0.5
    npm ERR!   node_modules/@atlaskit/css-reset
    npm ERR!     @atlaskit/css-reset@"^6.0.1" from the root project
    npm ERR!
    npm ERR! Fix the upstream dependency conflict, or retry
    npm ERR! this command with --force or --legacy-peer-deps
    npm ERR! to accept an incorrect (and potentially broken) dependency resolution.
    npm ERR!
    npm ERR!
    npm ERR! For a full report see:

    npm ERR! A complete log of this run can be found in:`
* `$ npm install --legacy-peer-deps`
* `$ npm audit`
    ...
    `fix available via `npm audit fix`
    node_modules/cross-fetch`
    ...
    `fix available via `npm audit fix`
    node_modules/json5
    node_modules/tsconfig-paths/node_modules/json5`
    ...
* `fix available via `npm audit fix`
    node_modules/loader-utils
    node_modules/react-dev-utils/node_modules/loader-utils`
    ...
* `fix available via `npm audit fix`
    node_modules/node-fetch`
  `  ...
* `nth-check  <2.0.1
    Severity: **high**
    Inefficient Regular Expression Complexity in nth-check - https://github.com/advisories/GHSA-rp65-9cf3-cjxr
    fix available via **`npm audit fix --force`**
    **Will install react-scripts@2.1.3, which is a breaking change**``
    ...
* `fix available via `npm audit fix`
    node_modules/ua-parser-js`
    ...
* `$ **npm install nth-check**`
* `$ npm install @atlaskit/css-reset`
* `npm ERR! Could not resolve dependency:
   npm ERR! peer react@"^16.8.0" from @atlaskit/css-reset@6.3.19`
* `$ **$ npm install react@16.8.0**`
* `**$ npm audit fix**`
* `npm ERR! While resolving: react-dom@17.0.2
   npm ERR! Found: react@16.8.0`
* `**$ npm install react-dom@16.8.0**`
* `$ npm install --legacy-peer-deps`
* `$ npm run build`
* `$ (cd ../../; forge deploy)`
    Deploying your app to the development environment.
    Press Ctrl+C to cancel.

    Running forge lint...
    No issues found.

    ✔ Deploying your app to development...

    ℹ Packaging app files
    ℹ Uploading app
    ℹ Validating manifest
    ℹ Snapshotting functions
    ℹ Deploying to environment

    ✔ Deployed

    Deployed your app to the development environment.

* **I didn't need to install into forge again because I copied my app id over from my old YAML and added it to my new one (my 2nd attempt one)**


* Navigate to the project of your choosing and click the node-time project page item
  * _Note it has a super generic icon.  You might want to change that in the manifest.yml file_

IT WORKS!
=========

I have not figured out how to use it yet, but I learned that the darn legacy code is a bit of a problem.
Live and learn...

![image](https://user-images.githubusercontent.com/7644613/214404826-8ae42c34-a86b-4ba3-88f3-7518e1b58026.png)


