# Reusable container release

The [deployment workflow](../.github/workflows/deploy-job.yml) in
`QuantStrategyLab/.github` supports Cloud Run Jobs and Services. Call it at
an immutable commit from a manual workflow. The caller grants only
`id-token: write`.

Create one GitHub Environment per target. Allow releases only from the
reviewed caller branch. Bind cloud trust to the repository, environment,
caller workflow and pinned reusable workflow. For Google Cloud, match the
immutable repository and owner IDs and the manual event.

| Environment setting | Purpose |
| --- | --- |
| `DEPLOY_RESOURCE` | Cloud Run Job name or Cloud Run Service name |
| `DEPLOY_PREVIOUS_IMAGE`, `DEPLOY_CANDIDATE_IMAGE` | Previous and candidate images from the same registry repository, each pinned by digest |
| `DEPLOY_WIF_PROVIDER`, `DEPLOY_SERVICE_ACCOUNT` | Google federation identifiers |

To keep resource identifiers and image digests out of public run logs, store
the resource, images, and Google federation identifiers as protected Environment
secrets. Pass the corresponding names explicitly in the caller's `secrets`
map. Do not set same-named variables for a target that uses masked values.
Existing variable-based callers remain supported.

Use the `verify` operation to check OIDC and the expected current image
without changing the resource. Set `DEPLOY_PREVIOUS_IMAGE` to the expected
current image. On a Service, verify checks the serving revision, including
when the template already holds a zero-traffic candidate. A Service deploy
requires both the serving revision and the configured template to match the
expected source image. A candidate image is required only for deploy or rollback.
Verify checks access to read the target. Test image updates on a separate
isolated environment before enabling production releases.

## Jobs

Select `gcp` as the provider and `verify`, `deploy` or `rollback` as the
operation. An update requires one container and the expected current digest.
The workflow reads back the new digest and the job settings after the update.
If the update result is uncertain, inspect the cloud job before dispatching a
second operation. The caller checks any external schedule or state binding
separately. Provisioning, schedule changes, smoke execution and registry access
are managed outside this workflow. Keep the job's runtime identity separate
from the GitHub release identity.

## Cloud Run Services

Select `gcp-service` as the provider and `verify` or `deploy` as the operation. Use a resource
name of the form `projects/<project>/locations/<region>/services/<service>`. The
service must have internal ingress, invoker IAM enabled, one container with the
expected image, and one revision serving 100% of traffic without tags.

The workflow pins 100% traffic to the currently serving revision and updates
the image in the same request. It checks the new revision's digest and image
import directly, since a revision without traffic or a tag may be retired
without becoming the service's latest ready revision. The result verifies
staging and routing, with HTTP acceptance handled separately. Traffic promotion
and routing rollback are outside this workflow.

Scope the release identity to the target service and its revisions with
`run.services.get`, `run.services.update`, and `run.revisions.get`. Grant
permission to act as its runtime identity and to read the specified image
repository where required. If a run reports an uncertain result, inspect the
service and candidate revision before dispatching another release.

## Check CI before artifact publication

Call `QuantStrategyLab/.github/actions/verify-main-ci` at an immutable commit
before a publish step. Grant the job `actions: read` and provide its GitHub
token as `GH_TOKEN`. The action requires the latest run of `ci.yml` on
`main` to have completed successfully. Set `CI_WORKFLOW` or `VERIFY_BRANCH`
when the repository uses a different CI workflow or branch.

The caller selects when to run the check and owns the market-specific
validation, storage credentials and write plan.

## Live deployment boundary

Merging source is never deployment authority. Deployment to live trading, changes
to secrets or IAM and destructive deletions need the owner's explicit approval.
Live trading stays off by default. A label or a green check authorizes none of it.

- Deploy only from a `workflow_dispatch` run on `refs/heads/main`, in a protected
  GitHub Environment, with `cancel-in-progress: false`.
- Accept only fixed targets and an immutable digest or full commit SHA. Show the
  exact target, revision and artifact before approval. Any change needs a new one.
- Use a short-lived OIDC identity bound to repository, environment and workflow.
  No other job or repository may hold an equivalent production credential.
- Read back the target afterwards. Never retry blindly after an unknown result.
- The approval covers one deployment, not each paper trade.

## Cloudflare isolation and credential hygiene

- Keep `QuantStrategyLab` edge Workers, KV namespaces, and R2 archive buckets in a
  dedicated Cloudflare Account isolated from personal or campus projects.
- Scope Cloudflare API tokens strictly to the target account and required resources
  (avoid account-wide or global keys), and enforce a 90-180 day expiration.
- Never create non-expiring Google Cloud service account JSON keys; use Workload
  Identity Federation (WIF) for CI/CD and short-lived impersonation for local ops.
- Keep smoke-test Workers ephemeral: delete temporary smoke Workers and KV
  namespaces immediately after validation.
