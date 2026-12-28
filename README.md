# apx-github-actions

apx's pipeline guard for GitHub Actions. Every commit on its way to your default branch is checked on your own
runners (leaked keys now, vulnerable dependencies when you switch that on in apx), and a failed check blocks the merge.
Your build and deploy jobs can also record, signed by apx, what they built and what they deployed where.

Only key values, dependency names and versions, digests and deploy ids leave the runner, never your code. Which checks
run and whether they block is set in apx, not in this workflow, so an ordinary commit cannot weaken them.

## Scan every commit

Add `.github/workflows/apx-github-actions.yml` (apx's dashboard writes it for you with your values and the latest release):

```yaml
name: apx-github-actions
on: [push, pull_request]
jobs:
  apx-github-actions:
    uses: apx-dist/github-actions/.github/workflows/scan.yml@<release commit> # v1.0.0
    with: { org: acme, zone: marsapi.net }
    permissions: { contents: read, id-token: write }
```

Then require the status check **`apx-github-actions / scan`** on your default branch. Keep the job's name `apx-github-actions`: apx looks
for that check name.

| Input | What | Default |
| --- | --- | --- |
| `org` | Your apx organization id | required |
| `zone` | Your apx installation's domain (`marsapi.net`, or your dedicated installation's) | `marsapi.net` |
| `runner` | The runner labels, as a JSON list, e.g. `'["self-hosted","linux"]'` | `'["ubuntu-latest"]'` |

What a run does: asks apx for the plan, scans the commits new to this branch (the whole history once, on the first push
to the default branch), sends the finds to apx and fails when a blocking check finds something. A key found in your
code is printed masked to its first 4 characters. Pull requests from forks get no token from GitHub: they run the keys
check alone, report nothing, and fail on any key of a known provider format. When apx cannot be reached the job fails:
a run apx did not see never passes.

**Self-hosted runners** (Linux or macOS, x64 or arm64; Windows is not supported) need `git` 2.36 or later (the keys check reads merge commits with `--diff-merges=remerge`) and outbound HTTPS to
`admin.<zone>`, `registry.npmjs.org`, `github.com` (the scanning tools' downloads) and, with the dependency check on,
`api.osv.dev`. Every record notes whether a GitHub-hosted or a self-hosted runner ran it.

## Record what a build made

After a build, in your own job (add `id-token: write` to its `permissions`, keeping the ones it has, at least `contents: read`):

```yaml
- uses: apx-dist/github-actions/attest@<release commit> # v1.0.0
  id: provenance
  with: { org: acme, zone: marsapi.net, subjects: 'dist/worker.js ghcr.io/acme/api@sha256:…' }
# steps.provenance.outputs.envelope is the signed statement: attach it to your release
```

apx signs an in-toto statement (SLSA provenance v1) naming each file's SHA-256 or image digest, your repository,
commit, workflow and run, with your organization's provenance key. At most 50 subjects per step.

## Record what a deploy put where

After a deploy, in your own job (add `id-token: write` to its `permissions`, keeping the ones it has, at least `contents: read`):

```yaml
- uses: apx-dist/github-actions/deployed@<release commit> # v1.0.0
  with: { org: acme, zone: marsapi.net, platform: cloudflare, target: api, version: '${{ steps.deploy.outputs.version-id }}' }
```

Inputs: `platform`, `target`, `version` (the platform's version or deployment id) or `digest` (`sha256:<hex>`, for an
image), at least one of the two, and `environment` (default `production`). A note naming neither could match no deploy:
the step fails and says so. Only a note from a workflow running on your default branch counts for production.

Both steps need Node 20 or later on the runner (GitHub-hosted runners have it; on your own, add `actions/setup-node`).

## Tell apx about a rollout and ask how the service is

apx never runs or times your deploy. Your pipeline tells it when a service is deploying, when it is deployed and when it
is in maintenance; apx pauses and reruns the service's probes, keeps alerts quiet meanwhile, and answers how the service
is since the deploy.

**First, once per deploying repository:** an apx admin adds a machine sign-in rule (Settings, machine sign-in, issuer
GitHub Actions) that names this repository and the branch or environment that deploys, for a machine whose role holds
`services.write` on the environment it deploys to. A role reaches no finer than an environment: that machine can send
signals for every service in it, and can read the health of every service in your organization. Two repositories that
must not touch each other's services need environments of their own. These steps sign in with the job's OIDC token
through that rule; a workflow of any other repository, even in your GitHub organization, is refused.

```yaml
- run: npx @marsx-dev/apx-github-actions@<version> deploying --org acme --service acme.dev.ide --require healthy
# … your deploy …
- id: deployed
  run: >-
    npx @marsx-dev/apx-github-actions@<version> deployed --org acme --platform host --target ide --environment dev
    --version "$GITHUB_SHA" --service acme.dev.ide
- run: >-
    npx @marsx-dev/apx-github-actions@<version> health --org acme --service acme.dev.ide
    --deploy "${{ steps.deployed.outputs.deploy-id }}" --require healthy --require new-build --wait 10m
```

`deploying --require healthy` exits 1 (degraded, failing or stopped) or 2 (unknown) and sends nothing unless the service
is healthy; `--maintenance` also turns maintenance on. `maintenance on|off --service <id> [--max-minutes 90]` tells apx
about the service's own maintenance mode.

`deployed` prints the deploy id and writes it to the step output `deploy-id`. `--approval <id>` makes it the deploy of a
deploy approved in apx: apx refuses it (`health_deploy_mismatch`, with the reason `not_found`, `service` or `commit`) unless
that approval names the service at this job's commit, and when a later approval's deploy has taken the service since, the
step exits 2 and sets no deploy id. `health` exits 0 when every `--require` holds, 1 when the service is degraded, failing
or stopped, and 2 when it is unknown, another deploy replaced yours, or the new build was not seen; `--wait` asks again
every 20 s. What to do on a non-zero exit (roll back, stop, page someone) is your pipeline's.

## Check a signed artifact

```sh
npx @marsx-dev/apx-github-actions@<version> verify dist/worker.js --org acme --zone marsapi.net --envelope apx-provenance.dsse.json
npx @marsx-dev/apx-github-actions@<version> verify ghcr.io/acme/api@sha256:… --org acme --envelope apx-provenance.dsse.json
```

It reads your organization's public key from `https://admin.<zone>/.well-known/apx/<org>/provenance.pub` (or a file
given with `--key`), checks the envelope's signature and that the statement names the artifact's digest. cosign checks
the same envelope with that public key.

## License

Proprietary: apx customers may run apx-github-actions as part of their apx service under their agreement with MarsX. See
[LICENSE](LICENSE).
