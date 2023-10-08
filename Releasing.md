
These are the steps in order to publish a new release.

### Pre-requisites

You must be on a x64 machine (not an ARM).

### Upgrade version in package.json

Go to `package.json` file and change the version:

```json
{
  "name": "wollok-ts-cli",
  "version": "0.0.5",
```

Remember to follow [semantic versioning](https://semver.org/). Then **push it to master branch**.

Make sure you have all these targets:

```json
    "targets": [
      "node16-linux-x64",
      "node16-macos-x64",
      "node16-win-x64"
    ],
```

### Build

```bash
npm run build
```

### Package

```bash
npm run pack
```

This will create a `dist/` folder where executable files will be located.

This warning is expected, we don't need to do anything:

```bash
> Warning Failed to make bytecode node16-x64 for file C:\snapshot\wollok-dev\wollok-ts-cli\build\public\diagram\lib\socket.io.esm.min.js
```

### Create new release in Github

- Go to [releases page in Github](https://github.com/uqbar-project/wollok-ts-cli/releases) for this repository.
- Draft a new release
- Target: `master`
- Create a custom tag, name it `vX.Y.Z` where X.Y.Z represent major.minor.patch part of the version. For example: `0.1.0` > Create tag on publish
- Name the release X.Y.Z (same convention as before)

![image](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/f5e1df8e-0320-4247-83d2-7e2ed1db805c)

- In the description, you should put 1. Wollok TS version and 2. Change log

![image](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/a26d0030-b7b5-4b43-9546-efd4a73a2e58)

- Keep `Set as a pre-release` unchecked
- Keep `Set as the latest release` checked
- Hit the `Save Draft` button

### Add ARM package

Anybody else with ARM can run the build & package steps, and generate the executable for ARM. In order to do that, `package.json` should have this target:

```json
    "targets": [
      ...
      "node16-macos-arm64",
    ],
```

### Upload executable files

You must go to `<project folder>/dist` and upload all the executable files to the release in Github:

![image](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/32ba2c77-e989-4646-a718-70e83953c725)

(see the `Attach files by ...` link)

Then you can hit `Publish Release` button.

### And that's it!

From now on it should be downloadable via latest link.
