Service Catalog CI is configured [here in openshift/release/ci-operator/config](https://github.com/openshift/release/blob/master/ci-operator/config/openshift/service-catalog/openshift-service-catalog-master.yaml).  Of specific note, the `binary_build_commands` specifies how to build Service Catalog.  The sections around `test as: unit` and `test as: e2e-aws-operator` specify how unit tests and e2e is run.  Pretty straight forward, but a little explanation may jump start you.

Note that the upstream Service Catalog `Makefile` is renamed to `Makefile.sc` and a custom OpenShift `Makefile` replaces it.  It is used to build the rpms for Service Catalog.

Reviewing the [e2e test configuration](https://github.com/openshift/release/blob/master/ci-operator/config/openshift/service-catalog/openshift-service-catalog-master.yaml):

```yaml
- artifact_dir: /tmp/artifacts
  as: e2e-aws-operator
  commands: make build-e2e && hack/create-subscription.sh && hack/run-e2e.sh
  openshift_installer_src:
    cluster_profile: aws
```

[hack/create-subscription.sh](https://github.com/openshift/service-catalog/blob/master/hack/create-subscription.sh) actually toggles the two Service Catalog cluster operator resources to "Managed" to cause installation of Service Catalog.  [hack/run-e2e.sh](https://github.com/openshift/service-catalog/blob/master/hack/run-e2e.sh)   waits until Service Catalog is installed and the API is ready and then kicks off running the upstream e2e tests.  Excuse the poor script naming, it's a carry over from when we had first planned on installing Service Catalog via OLM and subscriptions were required to configure the installation source.