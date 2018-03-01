This is a how-to for syncing a given tag from service-catalog upstream, updating this repository, and then merging it into the openshift/origin repository. At the bottom are build instructions
and notes on testing.

### 0. Prerequisite setup
- git clone of service-catalog repo from https://github.com/kubernetes-incubator/service-catalog.git
- $ `git remote add openshift git@github.com:openshift/service-catalog.git`
- ensure there aren't any patches in the openshift/origin repo that need to be
  put in the openshift/service-catalog:origin-patches branch.

  Commits made since the last rebase should be verified by executing the following in the origin repository:

  $ `git log cmd/service-catalog`

  If there are commits since the last rebase these will need to be moved over to this repo, described in more detail during step 5.

Because git allows you to set up your remotes as you wish, we'll define the
remotes by name and URL here:

$ `git remote -v` # in the service-catalog repo

```
openshift	git@github.com:openshift/service-catalog.git (fetch)
openshift	git@github.com:openshift/service-catalog.git (push)
origin	https://github.com/kubernetes-incubator/service-catalog.git (fetch)
origin	https://github.com/kubernetes-incubator/service-catalog.git (push)
```

$ `git remote -v` # in the Origin repo

```
origin	git@github.com:openshift/origin.git (fetch)
origin	git@github.com:openshift/origin.git (push)
sc	https://github.com/openshift/service-catalog (fetch)
sc	https://github.com/openshift/service-catalog (push)
```

The "sc" remote is required for a later step when the service-catalog repo is merged into origin as a subtree.

### 1. Begin work in the Service Catalog repo by downloading git updates.

```
$ git fetch origin
$ git fetch openshift
```

### 2. In the openshift/service-catalog repo, sync with the upstream tag.

```
$ TAG=v0.0.10
$ git pull origin master
$ git push openshift $TAG
```

### 3. Update master branch in the service-catalog repo (even though it is unused, the master branch is the first thing people see).

```
$ git checkout openshift/master -b openshift-master (alternatively, if the branch already exists do git pull)
$ git merge --ff-only $TAG
$ git push openshift openshift-master:master
```

### 4. Update the origin-patches branch in the service-catalog repo.

```
$ git checkout origin-patches
$ git reset --hard openshift/origin-patches # this ensures local branch from previous rebases is updated
$ git rebase $TAG
$ git push openshift --force-with-lease
```

At this point, the service catalog origin remote is no longer needed.

***

### 5. Generate patches for commits after the last rebase in the cmd/service-catalog directory.

If git log cmd/service-catalog in the origin repo is showing commits not in origin-patches, they must be brought over to the service-catalog origin-patches branch. Otherwise, skip this section and proceed to step #7.

(in the origin repo):

```
$ git pull
$ git log cmd/service-catalog
```

If there are commits since the last rebase, these need to be applied to the service-catalog repo. The way to create the patches is to descend in the catalog directories to the point that matches upstream, which in this case is go/src/github.com/kubernetes-incubator/service-catalog. Next, use the commit SHA from the last rebase with git-format.

```
$ cd go/src/github.com/kubernetes-incubator/service-catalog
$ git format-patch dc92bcfd2346ca7ade0e2a355968326718d9d6d2 --relative
```

Here's an example repository with some commits that were done after the last rebase:

```
$ git log --oneline cmd/service-catalog/
d09188f636 (HEAD -> catalog-ldflags) a test
0d55d15c8a catalog: add build time version info
dc92bcfd23 Merge version v0.0.17 of Service Catalog from https://github.com/openshift/service-catalog:v0.0.17+origin
4cf8f8e04e Rename pkg/deploy -> pkg/apps
2617823364 Merge pull request #15202 from adelton/drop-oadm
```

### 6. Apply patches generated in the origin repo to the service-catalog repo.

```
$ mv *.patch to /path/to/catalog/repo # moves patches to service-catalog repo checkout
$ git checkout origin-patches # in origin-patches branch of service catalog
$ git am *.patch
$ git push openshift origin-patches
```

At this point, the origin-patches branch requires no further changes.

***

### 7. Squash origin patches in the service-catalog repo.

Create a new branch based off the rebased origin-patches branch:

`$ git checkout -b $TAG+origin` # if this branch already exists, delete and repeat

Squash all origin patches into one commit. The command below should produce a commit list with the earliest origin tooling commit, "origin build: add origin tooling":

`$ git rebase -i $TAG`

Toggle all the origin commits to be squashed.

Note that if any patches need to be applied to the service-catalog code (have to be carried forward), do the work here on the $TAG+origin branch.

$ git push openshift

Now the openshift/service-catalog repo is fully up to date.

***

### 8. Merge the service-catalog repo into the origin repo via subtree merge.

Take care to not change the wording of the merge commit! The wording is used to set version information during the build.

```
$ git pull
$ git fetch sc
$ git subtree pull --prefix cmd/service-catalog/go/src/github.com/kubernetes-incubator/service-catalog https://github.com/openshift/service-catalog $TAG+origin --squash -m "Merge version $TAG of Service Catalog from https://github.com/openshift/service-catalog:$TAG+origin"
```

At this point the origin repository has an updated cmd/service-catalog directory with the code from $TAG. A `git log` should reveal only one reverted (shown as REVERT) commit, otherwise something has gone wrong. (Somehow there are now two, but I don't understand why.)

***

### General flow of code from upstream, to staging repo (this one), to origin.

```
 Start here when there's a new upstream release.
                     +
                     |
+--------------------v--------------------+
| GIT:kubernetes-incubator/service-catalog|
| 1                                       |
+--------------------+--------------------+
                     |
                     |  rebase and push new tag
                     |
                     |
     +---------------v---------------+         +--------------------+
     |GIT:openshift/service-catalog  <---------+GIT:openshift/origin|  commits made in cmd/service-catalog
     |2                              |         |3                   |  are put in origin-patches branch in (2)
     +---------------+---------------+         +--------------------+
                     |
                     |  vendor into origin via subtree merge
                     |
                     |
         +-----------v---------+
         | GIT:openshift/origin|
         | 4                   |
         +---------------------+
```

### How the image is set and used within "oc cluster up"

Upon code landing in the openshift/origin repo, hack/build-release.sh is
called. This script calls hack/build-images.sh, which contains a list of
images and the directories containing the required Dockerfiles. Eventually,
hack/push-release.sh is called which pushes the origin-service-catalog image
to dockerhub.

When "oc cluster up --service-catalog" is executed, the template in
examples/service-catalog/service-catalog.yaml is used. (Technically it's not
used directly, generated "bindata" is.  There are several bindata golang
sources that are created/updated  via hack/update-generated-bindata.sh) The
template has a variable for the service catalog image to use named
SERVICE_CATALOG_IMAGE. The variable is currently set to
openshift/origin-service-catalog:latest.

### Testing notes

Changes to look for include:
- new Admission Controllers or image argument changes (check if charts/catalog/templates/apiserver-deployment.yaml has been changed upstream)
- RBAC changes that would need to be reflected in service-catalog.yaml as well.

If examples/service-catalog/service-catalog.yaml was updated in origin, you must regenerate bindata by running hack/update-generated-bindata.sh and adding the updated files (pkg/oc/bootstrap/bindata.go) to a new commit.

Double check for any necessary Origin SC deployment changes that should be made to 
the yaml deployment file (examples/service-catalog/service-catalog.yaml).  Role changes?
New Admission Controllers?  Change in arguments?  Review the commit for Service Catalog,
specifically all changes in the charts sub directory.

Note that catalog renames may impact you here.  In Origin, take a look at
pkg/oc/bootstrap/docker/openshift/servicecatalog.go  which is used to install Service
Catalog.  It creates Cluster Roles enabling admin to interact
with Service Instance & Bindings, creates the Catalog namespace, instantiates
the catalog services and registers the catalog API Server with the API
Aggregator.

The Template Service Broker is registered with Service Catalog, API renaming could
impact install/service-catalog-broker-resources/template-service-broker-registration.yaml

if you made changes to service-catalog.yaml or template-service-broker-registration.yaml
you must run update-generated-bindata.sh


Update bindata

`$ hack/update-generated-bindata.sh`

This may result in changes to bindata.go, if so, include this in your commit.

### Performing rebase testing

In order to best test the rebase, rebuilding everything is best to ensure that
openshift is in sync with service catalog. You can probably get away with just updating cmd/oc:

`$ make build WHAT=cmd/oc`

The purpose here is to ensure you pick up RBAC changes.

`$ make`

Create openshift/origin image with latest code & push to docker

`$ hack/build-local-images.py`

Build Service Catalog binary

`$ cmd/service-catalog/go/src/github.com/kubernetes-incubator/service-catalog/hack/build-go.sh`

Create openshift/origin-service-catalog image and push to docker

`$ hack/build-local-images.py service-catalog`

Run oc cluster up with latest images

`$ oc cluster up --version=latest --service-catalog`

Set the security context to admin for running e2e

`$ oc login -u system:admin`

Build the Service Catalog E2E test

```
$ cd $HOME/go/src/github.com/openshift/origin/cmd/service-catalog/go/src/github.com/kubernetes-incubator/service-catalog
$ make bin/e2e.test
```

Setup environment and run E2E

```
$ export KUBECONFIG=$HOME/go/src/github.com/openshift/origin/.kubeconfig
$ export SERVICECATALOGCONFIG=$HOME/go/src/github.com/openshift/origin/.kubeconfig
$ make test-e2e
```

You can also manually execute the e2e and add additional options:

   \* enable verbose output:   -v 10 -alsologtostderr

   \* specify specific tests:  -ginkgo.focus=<test>   where <test> is either walkthrough, ServiceBroker or ServiceInstance

`$ bin/e2e.test  -v 10 -alsologtostderr -ginkgo.focus=ServiceBroker`


Once testing is complete, push your commits to Origin and create a PR

`$ git push <your-remote-origin-fork>`