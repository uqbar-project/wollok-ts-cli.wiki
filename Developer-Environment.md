## Required skills

- **Typescript**: Intermediate
- **NPM**: Basic - install, run commands
- **Bash / Git Bash**: Basic - run commands

## Working Environment

Take a look at [this page](https://uqbar-project.github.io/wollok-ts/pages/How-To-Contribute/Developer-environment.html) in order to install the required components for developing Wollok.

## Unit tests

You can run the whole test suite by executing

```bash
npm test
```

In case you want to run a single file, type the following command:

```bash
npx mocha --parallel -r ts-node/register/transpile-only test/run.test.ts
```

(this runs only the `run.test.ts`  file)

## Testing CLI locally

### Watch mode

After that, you are ready to start working. You can build the project by running `npm run build`; this will compile all assets to the `/build` folder, leaving everything ready to run but, **if you are a developer, you will probably want to run `npm run watch` instead and leave it running in a separate window so it will update the `/build` folder whenever any code is changed** (notice that this only works for TS changes, to update any other kind of file you have to restart the watch).

### Build & test

Once the code has been built, you can **run the CLI** by running `npm start`. Remember that, while running through npm, you will need to add a `--` before any non npm related flags. For example, to see the application manual you can run

```bash
npm start -- --help
```

Another example, opening REPL on a specific file in a Wollok project:

```bash
npm start -- repl /home/you/myWollokProject/birds.wlk -p /home/you/myWollokProject 
    # --skipValidations in case the file has errors
```

## Packing the executable (not available since v1.0.0)

Finally, you can generate wollok-ts-cli **executable binaries** (a.k.a. the distributable user-ready program) by running:

```bash
npm run pack
```

And checking the `/dist` folder. For example, in Linux you can do the following:

```bash
# in wollok-ts-cli root folder
sudo cp ./dist/wollok-ts-cli-linux-x64 /usr/bin/wollok
# then go to any Wollok project and do
wollok repl ...
wollok test ...
# or simply open VSC and run tests/REPL/programs inside the IDE
```

Another option could be

```bash
# only in Terminal
./dist/wollok-ts-cli-linux-x64 repl /home/you/myWollokProject/birds.wlk -p /home/you/myWollokProject 
```

## Debugging

If you open a Terminal in Debug mode

![image](https://github.com/user-attachments/assets/592d92c7-8d36-4616-9876-d76b0da4ade5)

you can add a breakpoint and run the tests:

![debuggingWollokTsCLI](https://github.com/user-attachments/assets/d2a588dd-53fb-4c70-a62e-6339a97ffa5b)

You can also run and debug a project in Visual Studio Code by adding the following configuration to your launch.json:
```
    {
      "command": " npm start -- run -g --port 4200 'myProgramFile.MyProgramName' --skipValidations -p 'path/to/my/project' ",
      "name": "run my game",
      "request": "launch",
      "type": "node-terminal"
    }
```

## We, the People

If you need some human interaction, you're always welcome at [our Discord channel](https://discord.gg/Nv72jnTR). We also have [a list of first good issues](https://github.com/uqbar-project/wollok-ts-cli/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) you can take a look and ask for help to get more information.
