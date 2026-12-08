# CI

## cloud.gcp_ops Collection

GitHub Actions are used to run the Continuous Integration for redhat-cop/cloud.gcp_ops collection. The workflows used for the CI can be found [here](https://github.com/redhat-cop/cloud.gcp_ops/tree/main/.github/workflows).

The certification, changelog and docs lint checks call the [collections-standards](https://github.com/eco-ansible-content/collections-standards) shared workflows, which are pinned to a specific commit that [Dependabot](https://github.com/redhat-cop/cloud.gcp_ops/blob/main/.github/dependabot.yml) keeps current. The ansible-core and Python version matrices for these checks are maintained centrally in the collections-standards repository.

| Job | Description |
| ------ |-------|
| Certification | Automation Hub certification checks (build/import, ansible-lint and sanity for the ansible-core versions shipped with AAP) plus sanity for the remaining non-AAP ansible-core versions, skipping versions older than `requires_ansible` in `meta/runtime.yml` |
| Changelog | Checks for the presence of changelog fragments (can be bypassed with the `skip-changelog` label) |
| Docs lint | Runs `antsibull-docs lint-collection-docs` with plugin docs and link checks |
| Integration | Runs `ansible-test integration` for the targets under `tests/integration/` against GCP, using the minimum supported ansible-core version |
| Linters | Runs `ansible-lint`, `black`, `flake8` and `isort` |
| Sanity | Runs ansible sanity checks |
| Galaxy import | Runs the galaxy importer checks |

The integration tests require GCP credentials that must be provided as repository secrets:

| Secret | Description |
| ------ |-------|
| `GCP_PROJECT` | The GCP project ID used by the tests |
| `GCP_SERVICE_ACCOUNT_JSON` | The JSON key of a service account with permissions to manage the test resources |

Since the credentials are repository secrets, the integration job only runs for pull requests from this repository, on the nightly schedule, and via manual dispatch. See the [Integration Tests](https://github.com/redhat-cop/cloud.gcp_ops/blob/main/README.md) section of the README for running the tests locally.
