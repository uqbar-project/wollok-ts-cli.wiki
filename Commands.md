Here, we detail all the **commands** supported by the CLI.

## Create a new Wollok project `wollok init [options] [folder]`

```bash
wollok init [options] [folder]
```

Create a basic Wollok project. This command create some template files for a Wollok project. 

### Example
```zsh
➜  example wollok init
Creating project in /Users/palumbon/example...
Creating definition file example.wlk
Creating test file testExample.wtest
Creating package.json
Creating CI files
Creating README
Creating Gitignore
Initializing Git repository
✨ Project succesfully created. Happy coding!
➜  example git:(master) ✗ ls
README.md         example.wlk       log               package.json      testExample.wtest
```

- `[options]` the options are
  - `-p, --project <path>` path to project. Default: _current folder_
  - `-n, --name [name]` name of the example. Default: `'example'`
  - `-g, --game` adds a game program to the project. Default: `false`
  - `-t, --noTest` avoids creating a test file. Default: `false`
  - `-c, --noCI` avoids creating a file for CI. Default: `false`
  - `--noGit` avoids initializing a git repository. Default: `false`
  - `-N, --natives [natives]` folder name for native files. Default: _current folder_

- `[folder]` you can say a folder where to put the files, it will be created by the command. If not, it will create all the files in the current folder.

```zsh
➜  example wollok init someFolder 
Creating project in /Users/palumbon/example/someFolder...
```

## Run Wollok tests `wollok test [options] [filter]`

```bash
wollok test [options] [filter]
```

Run the tests in your project and display the results.

### Example
```zsh
➜  example git:(master) ✗ wollok test
🧪 Running all tests on /Users/palumbon/example
🌏 Building environment for /Users/palumbon/example...

✓ No problems found building the environment!
✓ No errors or warnings found! 

Running 3 tests...
 testExample
   "group of tests for pepita"
     ✓ "pepita has initial energy"
   "group of tests for example"
     ⚠️ "1 is 2"
     ✗ "1 divided by 0"


✗ testExample."group of tests for example"."1 is 2"
  wollok.lib.AssertionException: Expected <2> but found <1>
    at testExample."group of tests for example"."1 is 2" [testExample.wtest:15]

✗ testExample."group of tests for example"."1 divided by 0"
  wollok.lang.EvaluationError: RangeError: Message (/): quotient should not be zero
    at testExample."group of tests for example"."1 divided by 0" [testExample.wtest:19]

 ✓ 1 passed ⚠️ 1 failed ✗ 1 errored 
```


- `[options]` the options are
  - `-p, --project <path>` path to project. Default: _current folder_
  - `-f, --file [file]` path to file relative to the project. Default: `undefined`
  - `-d, --describe [describe]` describe to run. Default: `undefined`
  - `-t, --test [test]` test to run. Default: `undefined`
  - `--skipValidations` skip code validation. Default: `false`
  - `-v, --verbose` print debugging information. Default: `false`

- `[filter]` filter any pattern to match with the names of any file, describe or test.

```zsh
➜  example git:(master) ✗ wollok test pepita
🧪 Running all tests matching pepita on /Users/palumbon/git/example
🌏 Building environment for /Users/palumbon/git/example...

✓ No problems found building the environment!
✓ No errors or warnings found! 

Running 1 tests...
 testExample
   "group of tests for pepita"
     ✓ "pepita has initial energy"


 ✓ 1 passed   

➜  example git:(master) ✗ wollok test example
🧪 Running all tests matching example on /Users/palumbon/git/example
🌏 Building environment for /Users/palumbon/git/example...

✓ No problems found building the environment!
✓ No errors or warnings found! 

Running 2 tests...
 testExample
   "group of tests for example"
     ⚠️ "1 is 2"
     ✗ "1 divided by 0"


✗ testExample."group of tests for example"."1 is 2"
  wollok.lib.AssertionException: Expected <2> but found <1>
    at testExample."group of tests for example"."1 is 2" [testExample.wtest:15]

✗ testExample."group of tests for example"."1 divided by 0"
  wollok.lang.EvaluationError: RangeError: Message (/): quotient should not be zero
    at testExample."group of tests for example"."1 divided by 0" [testExample.wtest:19]

 ✓ 0 passed ⚠️ 1 failed ✗ 1 errored 
```

## Start Wollok interactive console `wollok repl [options] [file]`

```bash
wollok repl [options] [file]
```

Start an interactive console session to evaluate expressions.

### Example
```zsh
➜  example git:(master) ✗ wollok repl
🖥️  Initializing Wollok REPL on /Users/palumbon/example
✓ No problems found building the environment!
✓ No errors or warnings found! 

🔀 Dynamic diagram available at: http://localhost:3000
wollok> 2 + 3
✓ 5
wollok> const name = 'example'
✓ 
wollok> name
✓ "example"
wollok> name.size()
✓ 7
```

#### Subcommands
- `:quit|:q` Quit Wollok REPL
- `:reload|:r` Reloads all currently imported packages and resets evaluation state
- `:rerun|:rr` Same as "reload" but additionaly reruns all commands written since last reload
- `:diagram|:d` Opens Dynamic Diagram
- `:help|:h` Show Wollok REPL help
 
----

- `[options]` the options are
  - `-p, --project <path>` path to project. Default: _current folder_
  - `-a, --assets [path]` path relative to project for game assets. Default: `resourceFolder` value from `package.json`
  - `--darkMode` dark mode setting for the dynamic diagram. Default: `false`
  - `--host [host]` host to run (bind) the server'. Default: `localhost`
  - `--port [port]` port to run the server. Default: `3000`
  - `--skipValidations` skip code validation. Default: `false`
  - `-v, --verbose` print debugging information. Default: `false`

- `[file]` load all definition in a `.wlk` file.

```zsh
➜  example git:(master) ✗ wollok repl ./example.wlk 
🖥️  Initializing Wollok REPL for file ./example.wlk on /Users/palumbon/example
✓ No problems found building the environment!
✓ No errors or warnings found! 

🔀 Dynamic diagram available at: http://localhost:3000
wollok:example> pepita.energy()
✓ 100
wollok:example> pepita.fly(10)
✓ 
wollok:example> pepita.energy()
✓ 70
```

You can open a browser and see the objects in the dynamic diagram (by default in `http://localhost:3000`):

<img width="669" height="620" alt="image" src="https://github.com/user-attachments/assets/9b73f33a-8a28-4f94-bd66-db85663d2044" />


## Run a Wollok program `wollok run [options] <program>`

```bash
wollok run [options] <program>
```

Run a Wollok program from a `.wpgm` file.

### Example
```wlk
// programExample.wpgm

program example {
    console.println("Running program 👌")
}
```

```zsh
➜  example git:(master) ✗ wollok run programExample.example
🚀 Running program programExample.example on /Users/palumbon/example
🌏 Building environment for programExample.example...

✓ No problems found building the environment!
✓ No errors or warnings found! 

Running program 👌
✓ Program programExample.example finalized successfully
```

- `[options]` the options are
  - `-p, --project <path>` path to project. Default: _current folder_
  - `-a, --assets [path]` path relative to project for game assets. Default: `resourceFolder` value from `package.json`
  - `-d, --startDiagram` activate the dynamic diagram. Default: `false`
  - `--host [host]` host to run (bind) the server'. Default: `localhost`
  - `--port [port]` port to run the server. Default: `3000`
  - `--skipValidations` skip code validation. Default: `false`
  - `-v, --verbose` print debugging information. Default: `false`

- `<program>` fully qualified name of the program to execute (_required_).


## Validate Wollok code `wollok lint [options]`

```bash
wollok lint [options]
```

Run all validations and retort errors and warnings.

### Example
```zsh
➜  example git:(master) ✗ wollok lint
🌏 Building environment for /Users/palumbon/example...
🔦 Linting all files...
[ERROR]: Rule failure: Should initialize singleton attribute at example.wlk:2
[WARNING]: Unused variable at example.wlk:3
❌ 1 Error, ⚠️ 1 Warning 
```

- `[options]` the options are
  - `-p, --project <path>` path to project. Default: _current folder_
  - `-e, --entityFQN [entity]` entity fully qualified name (leave it blank in order to use the whole project). Default: `undefined`

## Show _abstract syntax tree_ `wollok ast [options]`

```bash
wollok ast [options]
```

Prints a _simplified_ version of the [abstract syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) (AST) of the program.

### Example
```zsh
🌏 Building environment for /Users/palumbon/example...
🌲 AST - [[Environment]{42e904} at --:--]...
{
  "nodeType": "Environment",
  "children": [
    {
      "nodeType": "Package",
      "name": "REPL"
    },
    {
      "nodeType": "Package",
      "name": "wollok",
      "children": [ ... ]
    },
    {
      "nodeType": "Package",
      "name": "example",
      "children": [
        {
          "nodeType": "Singleton",
          "name": "pepita",
          "children": [
            {
              "nodeType": "Field",
              "name": "energy",
              "children": [
                {
                  "nodeType": "Literal",
                  "value": 100
                }
              ]
            },
            ...
          ]
        }
      ]
    },
    {
      "nodeType": "Package",
      "name": "testExample",
      "children": [
        {
          "nodeType": "Import",
          "children": [
            {
              "nodeType": "Reference",
              "name": "example.pepita"
            }
          ]
        },
        {
          "nodeType": "Describe",
          "name": "\"group of tests for pepita\"",
          "children": [ ... ]
        }
      ]
    }
  ]
} 
```

- `[options]` the options are
  - `-p, --project <path>` path to project. Default: _current folder_
  - `-e, --entityFQN [entity]` entity fully qualified name (leave it blank in order to use the whole project). Default: `undefined`


## Display help for command `wollok help [command]`

```bash
wollok help [command]
```

Prints information about the commands.

### Example
```zsh
➜  example git:(master) ✗ wollok help
Usage: wollok [options] [command]

Wollok Language command line interpreter tool

Options:
  -V, --version            output the version number
  -h, --help               display help for command

Commands:
  run [options] <program>  Run a Wollok program
  test [options] [filter]  Run Wollok tests
  repl [options] [file]    Start Wollok interactive console
  init [options] [folder]  Create a new Wollok project
  lint [options]           Validate Wollok code
  ast [options]            Show abstract syntax tree
  dependencies             Manage dependencies for a Wollok project
  help [command]           display help for command
```

- `[command]` you can get information about a particular command.

```zsh
➜  example git:(master) ✗ wollok help init
Usage: wollok init [options] [folder]

Create a new Wollok project

Arguments:
  folder                   folder name, if not provided, the current folder will be used

Options:
  -p, --project <path>     path to project (default: "/Users/palumbon/example")
  -n, --name [name]        name of the example
  -g, --game               adds a game program to the project (default: false)
  -t, --noTest             avoids creating a test file (default: false)
  -c, --noCI               avoids creating a file for CI (default: false)
  --noGit                  avoids initializing a git repository (default: false)
  -N, --natives [natives]  folder name for native files (default: root folder).
  -h, --help               display help for command
```

## Manage dependencies for a Wollok project `wollok dependencies [options] [command]`

```bash
wollok dependencies [options] [command]
```

Since `v0.3.1` the Wollok CLI allows the definition of _user natives_. 
Users can have in their Wollok project natives written in `.js` or `.ts`.
You can see some examples: [dolarito](https://github.com/wollok/dolarito) and [pelotas](https://github.com/wollok/pelotas).

Your Wollok project can have [npm](https://www.npmjs.com/) dependencies and use external libraries from your custom natives.
For that, the `wollok dependencies` command works as a _wrapper_ of `npm` commands, to install or uninstall dependencies.

### Example
If you clone [pelotas](https://github.com/wollok/pelotas), then you need to do:
```zsh
➜  pelotas git:(main) wollok dependencies sync

added 2 packages, and audited 3 packages in 964ms

found 0 vulnerabilities
```

#### Subcommands
- `add [options] <package>` Add a dependency to the project
- `remove [options] <package>` Remove a dependency from the project
- `sync [options]` Synchronize all dependencies
- `help [command]` Display help for command

---

- `[options]` the options are
  - `-p, --project <path>` path to project. Default: _current folder_
  - `-v, --verbose` print debugging information. Default: `false`
