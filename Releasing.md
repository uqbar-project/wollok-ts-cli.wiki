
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

Remember to follow [semantic versioning](https://semver.org/).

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

