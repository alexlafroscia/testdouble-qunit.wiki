Publishing the packages should be done with `lerna`. Both packages should maintain the same version number at all times<sup>1</sup>. I think that this makes it easier for people to ensure they're using the right version when the Ember add-on wrapper and underlying library have the same version.

To make a "beta" publish, the command looks something like:

```bash
yarn lerna publish --repo-version 2.0.0-beta.0 --npm-tag=next
```

For a "latest" publish, the command would leave off `npm-tag`

```bash
yarn lerna publish --repo-version 2.0.0
```

***

<sup>1</sup>: This is actually not exactly right now, while the `2.0.0` release is still a WIP. The `latest` of the Ember add-on is the beta, since there is no other version, while the `latest` of `testdouble-qunit` is the last non-pre-release version. However, the version numbers of `next` are the same.