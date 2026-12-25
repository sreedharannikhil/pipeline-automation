# Pipeline Automation

Reusable GitHub Actions workflows for building application repositories and
deploying their artifacts through development and production environments.

The initial implementation establishes a Node.js build-and-test workflow and a
public demo application. Java, Python, Artifactory, AWS, production deployment,
notifications, and promotion workflows are planned but not enabled until their
credentials and deployment contracts are configured.

## Repositories

- `pipeline-automation`: private workflow library and implementation.
- `pipeline-automation-node-demo`: public Node.js application used to exercise
  the reusable workflow.

Both repositories use `master` as their default branch. The demo also has an
`integration` branch. A secured AWS webhook relay will forward integration
pushes to the private pipeline repository.

## Getting started

1. Create the private `pipeline-automation` repository and push this repository
   with `master` as its default branch.
2. Create the public `pipeline-automation-node-demo` repository and push the
   sibling demo repository with `master` as its default branch. Push its
   `integration` branch as well.
3. Configure the AWS webhook relay described in
   [docs/webhook-relay.md](docs/webhook-relay.md). A push to the demo app's
   `integration` branch then triggers the private `Node dev webhook` workflow,
   which installs dependencies, runs tests, builds the site, and uploads a
   workflow artifact.
4. Until the relay is configured, use the manual `repository_dispatch` smoke
   test documented in [docs/webhook-relay.md](docs/webhook-relay.md).

See [docs/architecture.md](docs/architecture.md) for branch policy, dispatch
behavior, security constraints, and the implementation roadmap.
