# Pipeline Automation

Public reusable GitHub Actions workflows for building application repositories
and deploying their artifacts through development and production environments.

The initial implementation establishes a Node.js build-and-test workflow and a
public demo application. Java, Python, Artifactory, AWS, production deployment,
notifications, and promotion workflows are planned but not enabled until their
credentials and deployment contracts are configured.

## Repositories

- `pipeline-automation`: public workflow library and implementation.
- `pipeline-automation-node-demo`: public Node.js application used to exercise
  the reusable workflow.

Both repositories use `master` as their default branch. The demo also has an
`integration` branch; pushes there trigger its caller workflow, which invokes
the reusable Node workflow from this repository's `master` branch.

## Current flow

Merge application changes into the demo's `integration` branch. GitHub's push
event triggers the app workflow, which checks out this workflow library at
`master`, then checks out the exact app commit, scans, tests, builds, and
uploads a short-lived artifact.

See [docs/architecture.md](docs/architecture.md) and
[docs/triggers.md](docs/triggers.md) for branch policy, debug workflow refs,
security constraints, and the implementation roadmap.
