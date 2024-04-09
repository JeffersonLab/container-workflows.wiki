Workflows are versioned in semver just as with regular software, however, the GitHub Action workflows convention is to reference a major version number such that backwards compatible minor and patch updates are received automatically.  This means we need a tag similar to the DockerHub "latest" tag that moves with each release.  It actually looks like "v1" or "v2" or "v3", etc.  This should probably be automated, but at the moment it requires manual intervention after each release.

Steps to move it (showing v1 as example):

```
git tag -f v1
git push --tags -f
```

Note: If the latest commit is the VERSION file push, then force pushing a tag update will trigger the release action all over again.  So if we ever update the publish docker image workflow to use latest tag and skip the compose.override.yaml update then we'll need to re-think this.