At the moment the release process is quite lightweight

# Decide on new version

Typically something like X.Y.Z

# Update Version in source code

Currently we have hard coded version number only for Python packages. You can update version with a script, like

```
./prepare_release.sh 0.3.0
```

There is also a script [release-prepare](https://github.com/eclipse/kuksa.val.services/actions/workflows/release_prepare.yml) that does it and creates a PR for you if you prefer that.

# Perform Testing

At the moment not that well defined what tests to perform.
Minimum requirements:

* Make sure all docker container builds successfully. Merge/push the version update and make sure build succeeds for `main` for all of them
* Make sure Docker containers can be started.

# Create and push a tag

Use the form `X.Y.Z`

# Trigger docker containers for that version (currently 4 builds)

# Create pre-relase

Run the [release action](https://github.com/eclipse/kuksa.val.services/actions/workflows/release.yml).

## Check content

Check that content is similar to:

![image](https://github.com/eclipse/kuksa.val.services/assets/30996601/8c7d5aeb-5cd1-4efb-9294-afb4ea87decf)

## Update Release notes

* Generate automated release notes (select previous release as reference)
* Add short summary on top
* Set as "pre-release" and publish

# Contact project manager and ask for approval to publish the release
