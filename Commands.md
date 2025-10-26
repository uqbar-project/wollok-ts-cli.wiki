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
  - `'-p, --project [filter]'` path to project. Default: _current folder_
  - `'-n, --name [name]'` name of the example. Default: `'example'`
  - `'-g, --game'` adds a game program to the project. Default: `false`
  - `'-t, --noTest'` avoids creating a test file. Default: `false`
  - `'-c, --noCI'` avoids creating a file for CI. Default: `false`
  - `'--noGit'` avoids initializing a git repository. Default: `false`
  - `'-N, --natives [natives]'` folder name for native files. Default: _current folder_

- `[folder]` you can say a folder where to put the files, it will be created by the command. If not, it will create all the files in the current folder.

```zsh
➜  example wollok init someFolder 
Creating project in /Users/palumbon/example/someFolder...
```



## Run Wollok tests `wollok test [options] [filter]`

## Start Wollok interactive console `wollok repl [options] [file]`

## Run a Wollok program `wollok run [options] <program>`

## Validate Wollok code `wollok lint [options]`

## Show _abstract syntax tree_ `wollok ast [options]`

## Display help for command `wollok help [command]`

## Manage dependencies for a Wollok project
