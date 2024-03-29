### Required skills

- **Typescript**: Intermediate
- **NPM**: Basic - install, run commands
- **Bash / Git Bash**: Basic - run commands

### Working Environment

Before anything else, you will need a *TypeScript* editor. We recomend [Visual Studio Code](https://code.visualstudio.com/) along with the following plugins:

- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [TypeScript Importer](https://marketplace.visualstudio.com/items?itemName=pmneo.tsimporter)
- [Move TS](https://marketplace.visualstudio.com/items?itemName=stringham.move-ts)
- [Wollok Highlight](https://marketplace.visualstudio.com/items?itemName=uqbar.wollok-highlight)
- [Git Lens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
- [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)

### Node, npm, and dependencies

#### For Linux, MacOS:

You need to install [nvm - Node Version Manager](https://github.com/nvm-sh/nvm).

Before anything make sure you'll use the right version of node by running this command:

```bash
nvm use
```

Expected output is the node version that will be used, for example:

```bash
Found '/home/you/wollok-ts-cli/.nvmrc' with version <lts/XXXX>
Now using node v18.18.2 (npm v8.5.5)
```

#### For Windows

You need to install the [NVM- for Windows](https://github.com/coreybutler/nvm-windows).

Run the installer `nvm-setup.exe` as Administrator.

Open an elevated Command Prompt or Git Bash in the project folder (with Administrator privileges) and run:

```bash
nvm install <<version number>>
nvm use <<version number>>
# The version number is in the .nvmrc file (do not use codename version e.g. lts/gallium, in Windows you have to use the equivalent version number e.g. 16.15.0)
```

#### For all

In the previous step, `nvm use` also installs [NPM](https://www.npmjs.com/). If you are not familiar with *dependency manager tools*, you can think of this program as the entry point for all the important tasks development-related tasks, like installing dependencies and running tests.


Expected output is the node version that will be used:
```bash
node -v
```
So now you need to use npm to install dependencies:

```bash
# This will install all the project dependencies. Give it some time.
npm install
```

### Unit tests

You can run the whole test suite by executing

```bash
npm test
```

In case you want to run a single file, type the following command:

```bash
npx mocha --parallel -r ts-node/register/transpile-only test/run.test.ts
```

(this runs only the `run.test.ts`  file)

### Running and manual testing

After that, you are ready to start working. You can build the project by running `npm run build`; this will compile all assets to the `/build` folder, leaving everything ready to run but, **if you are a developer, you will probably want to run `npm run watch` instead and leave it running in a separate window so it will update the `/build` folder whenever any code is changed** (notice that this only works for TS changes, to update any other kind of file you have to restart the watch).

Once the code has been built, you can **run the CLI** by running `npm start`. Remember that, while running through npm, you will need to add a `--` before any non npm related flags. For example, to see the application manual you can run

```bash
npm start -- --help
```

Another example, opening the repl on a certain file in a certain wollok project:

```bash
npm start -- repl /home/you/myWollokProject/birds.wlk -p /home/you/myWollokProject/
```

Finally, you can generate wollok-cli **executable binaries** (a.k.a. the distributable user-ready program) by running:

```bash
npm run pack
```

And checking the `/dist` folder.