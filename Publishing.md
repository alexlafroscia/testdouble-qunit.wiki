Publishing the packages should be done with `lerna`. Both packages should maintain the same version number at all times.

To make a "beta" publish, the command looks something like:

```bash
yarn lerna publish --repo-version 2.0.0-beta.0 --npm-tag=next
```

For a "latest" publish, the command would leave off `npm-tag`

```bash
yarn lerna publish --repo-version 2.0.0-beta.0 --npm-tag=next