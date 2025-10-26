Here, we detail all the _commands_ supported by the CLI.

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
  - `-p, --project [filter]` path to project. Default: _current folder_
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

## Start Wollok interactive console `wollok repl [options] [file]`

## Run a Wollok program `wollok run [options] <program>`

## Validate Wollok code `wollok lint [options]`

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
  - `-p, --project [filter]` path to project. Default: _current folder_
  - `-e, --entityFQN [entity]` entity fully qualified name (leave it blank in order to use the whole project). Default: `undefined`

## Show _abstract syntax tree_ `wollok ast [options]`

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
  - `-p, --project [filter]` path to project. Default: _current folder_
  - `-e, --entityFQN [entity]` entity fully qualified name (leave it blank in order to use the whole project). Default: `undefined`


## Display help for command `wollok help [command]`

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
  -p, --project [filter]   path to project (default: "/Users/palumbon/git/example")
  -n, --name [name]        name of the example
  -g, --game               adds a game program to the project (default: false)
  -t, --noTest             avoids creating a test file (default: false)
  -c, --noCI               avoids creating a file for CI (default: false)
  --noGit                  avoids initializing a git repository (default: false)
  -N, --natives [natives]  folder name for native files (default: root folder).
  -h, --help               display help for command
```

## Manage dependencies for a Wollok project
