
These are the steps in order to publish a new release.

## Upgrade version in package.json

Go to `package.json` file and change the version:

```json
{
  "name": "wollok-ts-cli",
  "version": "0.2.0",
```

Check also `wollok-ts` version.

Remember to follow [semantic versioning](https://semver.org/). Then **create a PR and merge it to default branch**.

## Create a tag

In a terminal, execute the following command:

```bash
git tag -a v1.1.10 -m "1.1.10" # replace 1.1.10 with the current version
git push origin v1.1.10
```


## Create new release in Github

- Go to [the draft release page in Github](https://github.com/uqbar-project/wollok-ts-cli/releases/tag/draft) for this repository.

![image](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/54e3262f-7fd9-40ab-be55-2eb4d7275ea8)

- Update the release: changelog should have wollok-ts version & important updates
- Create a custom tag, name it `vX.Y.Z` where X.Y.Z represent major.minor.patch part of the version. For example: `0.2.0` > Create tag on publish (it should match the one in `package.json` file)
- Name the release X.Y.Z (same convention as before)

![image](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/cd5fe8cd-64b4-43da-baf8-82dc53de6b54)


- Keep `Set as a pre-release` unchecked
- Keep `Set as the latest release` checked
- Hit the `Save Draft` button

## Publish to npm

Login with a user that is a maintainer in the [npm package](https://www.npmjs.com/package/wollok-ts-cli)

```bash
npm login
```

Then run

```bash
npm publish
```

## And that's it!

From now on it should be downloadable via latest link.
