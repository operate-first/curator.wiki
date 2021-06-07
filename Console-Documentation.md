The console directory is a fork of the [openshift/console](https://github.com/openshift/console) repository, using `git subtree`. To update the local copy from the upstream repository, run this command:

`git subtree pull --prefix console https://github.com/openshift/console.git master --squash`

This will pull the latest changes from the upstream and merge them into the local copy. If merge conflicts occur between the local copy and the upstream changes, they can be resolved in the same way that merge conflicts between two branches are resolved.