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
`integration` branch; merging application code into `integration` triggers the
development build through GitHub Actions.

## Getting started

1. Create the private `pipeline-automation` repository and push this repository
   with `master` as its default branch.
2. Create the public `pipeline-automation-node-demo` repository and push the
   sibling demo repository with `master` as its default branch. Push its
   `integration` branch as well.
3. Ensure the private workflow repository is accessible to the public demo
   repository. If GitHub prevents public repositories from using private
   reusable workflows on the selected plan, the reusable workflow must be
   public or the demo must be private. Do not copy secrets into the public repo.
4. Merge a change into `integration` and verify the `Node dev build` workflow
   installs dependencies, runs tests, builds the site, and uploads a workflow
   artifact.

See [docs/architecture.md](docs/architecture.md) for branch policy, dispatch
behavior, security constraints, and the implementation roadmap.
