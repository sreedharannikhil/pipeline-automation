# AWS webhook relay

The demo repository is public while the pipeline repository is private.
GitHub permits public workflows to call reusable workflows only from public
repositories, so the app repo must not directly invoke
`pipeline-automation/.github/workflows/node-build.yml`.

## Event flow

1. Configure a GitHub `push` webhook on
   `pipeline-automation-node-demo`, filtered to `integration`.
2. Send the webhook over HTTPS to an AWS API Gateway endpoint backed by a
   Lambda relay.
3. Store the webhook secret and GitHub App private key in AWS Secrets Manager.
   The Lambda verifies `X-Hub-Signature-256`, checks the repository and branch,
   and ignores deleted refs or invalid payloads.
4. The Lambda obtains a short-lived installation token from a GitHub App
   installed only on `pipeline-automation`. Grant the App only the repository
   contents permission required to create `repository_dispatch` events.
5. The Lambda dispatches event type `node-dev-build` to the private pipeline
   repository with this payload:

   ```json
   {
     "event_type": "node-dev-build",
     "client_payload": {
       "repository": "sreedharannikhil/pipeline-automation-node-demo",
       "ref": "refs/heads/integration",
       "sha": "<full pushed commit SHA>"
     }
   }
   ```

6. `.github/workflows/node-dispatch.yml` validates the payload and calls the
   reusable Node build workflow from within the private repository.

Do not store a broad personal access token or AWS deployment credentials in
the public demo repository. The webhook relay is not provisioned yet; this
document defines the integration contract for the AWS setup phase.

## Manual smoke test

Until the AWS relay is configured, an authorized maintainer can send the same
`repository_dispatch` payload directly to the private pipeline repository
using an appropriately scoped GitHub credential. Use the current commit SHA
from the demo's `integration` branch. This verifies the private build workflow
but does not test webhook signature validation or AWS.

To test a pipeline debug branch, open **Actions → Node dev webhook → Run
workflow**, select the pipeline branch under **Use workflow from**, and provide
the exact app commit SHA from `integration`. The reusable workflow is resolved
from the selected pipeline branch; the app source remains pinned to the
specified commit.
