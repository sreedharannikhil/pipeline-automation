# Pipeline architecture

## Repository responsibilities

`pipeline-automation` owns reusable workflow definitions. Application
repositories own a small caller workflow and a non-secret `pipeline.json`
configuration file. A caller pins the workflow repository ref in its `uses:`
line; production callers should use `master`, while a temporary test caller may
use a pipeline debug branch.

The initial demo calls the reusable Node workflow from
`.github/workflows/node-dev.yml`. The reusable workflow explicitly checks out
the application repository at the event commit/ref instead of building the
pipeline repository.

## Branch and promotion policy

- `master` is the default branch in both repositories.
- A push to, or merge into, an application's `integration` branch triggers its
  development build. GitHub's repository event is the webhook-backed trigger.
- External systems may also invoke the app workflow using a GitHub
  `repository_dispatch` event with event type `node-dev-build`. Its
  `client_payload.ref` selects the app ref to build; callers must restrict who
  can send dispatch requests.
- Artifact promotion from dev Artifactory to release Artifactory is a separate
  future workflow. It should promote the exact immutable artifact produced by
  the integration build, not rebuild the source.
- A production deployment must deploy an artifact from release Artifactory.
  Only after deployment reports success should its post-action promote the
  exact deployed integration commit to the app repository's `master`.
- That post-action must verify the deployed commit is an ancestor of the
  current `integration` tip and update `master` with a fast-forward only. If
  `master` has diverged, stop and report the failure rather than force-pushing
  or silently moving either branch. The deployment identity needs narrowly
  scoped contents-write permission for the application repo.

The final production-to-master operation is a required design contract, not
implemented in the starter build workflow: there is no production deployment
yet, and a build-only success must never advance `master`.

## Workflow stages

The intended shared pipeline stages are:

1. Validate configuration and required inputs; explain each skipped optional
   stage.
2. Check out the exact application commit and scan it for leaked secrets.
3. Install dependencies from Artifactory, build, and run tests.
4. Run Sonar and Xray; create and publish an immutable artifact to dev
   Artifactory.
5. Optionally publish build/web assets to the standardized S3 path.
6. Invoke AWS CodeBuild and report CodeBuild/Step Functions status.
7. Deploy production artifacts from release Artifactory and, only on success,
   fast-forward the deployed app commit to `master`.
8. Run declarative post-actions and notifications. Failure diagnostics should
   include a sanitized stage/error summary and run URL; AI analysis must be
   opt-in and must never receive secrets.

The current Node workflow implements the application checkout, Gitleaks scan,
dependency installation, unit tests, static-site build, and GitHub Actions
artifact upload. AWS and enterprise integrations are intentionally not
simulated.

## Security and plan constraints

- Keep all credentials out of `pipeline.json`; use GitHub secrets or AWS OIDC.
- Give each workflow the minimum token permissions. Pin third-party Actions to
  full commit SHAs.
- Never pass broad inherited secrets to reusable workflows. Add each required
  secret explicitly when an integration is implemented.
- GitHub Free has limited environment features for private repositories.
  Confirm plan and repo visibility before relying on environment secrets or
  required reviewers for private production deployments.
- A private reusable workflow may not be callable from a public demo repo on
  the selected GitHub plan/settings. Check the repository access settings
  before using the demo; making the central workflow public is an alternative
  only if its contents and future workflow code are safe to expose.
- Workflow artifacts are for this initial build demonstration, not a
  substitute for durable dev/release Artifactory storage.

## Roadmap

1. Stabilize the Node integration build and demo repository.
2. Add artifact metadata and dev Artifactory upload.
3. Add AWS OIDC, CodeBuild/Step Functions deployment, and S3 support.
4. Add explicit production deployment and guarded integration-to-master
   post-action.
5. Add Java/Maven and Python workflows, then support mixed-language repos.
6. Add Sonar, Xray, notification adapters, and structured failure reporting.
