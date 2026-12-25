# Pipeline triggers

## Development

The demo caller workflow triggers on a push to `integration`. A merge into
that branch produces GitHub's push event, which starts the app workflow and
calls the public reusable workflow in `pipeline-automation`.

The app's `workflow_dispatch` input is for manual testing. To test a pipeline
debug branch, create or update a caller workflow on a temporary app branch and
change its static `uses:` reference from `@master` to the desired pipeline
branch. Run that caller from the test branch; keep the production caller on
`@master`.

The called workflow checks out the app repository at the supplied commit/ref.
Its `GITHUB_TOKEN` permissions are read-only; it does not need a token secret
to check out the public repositories.

## Future promotion and deployment triggers

Use explicit GitHub events for each operation:

- Integration push: build, scan, and publish the dev artifact.
- A promotion event: copy the exact immutable artifact from dev Artifactory to
  release Artifactory.
- An approved production deployment event: deploy from release Artifactory,
  then fast-forward the deployed commit from `integration` to `master` only
  after successful deployment.

Configure any webhook or external dispatcher with narrowly scoped credentials.
Do not store a broad personal access token or AWS deployment credentials in
the public demo repository.
