# Fileman

Sort a messy folder with AI suggestions. Review every move before it happens, and undo it afterwards.

## How it works

1. **`analyze`** reads a folder and writes a manifest: one proposed name and location per file.
2. **You review** the manifest in the browser or in a text editor.
3. **`apply`** moves the files. Add `--dry-run` to preview without touching anything.
4. **`rollback`** uses the manifest to undo the moves. Set `FILEMAN_ROLLBACK_HMAC_KEY` to a secret of your own before `apply`, and keep it: by default `rollback` refuses to run without it.

> [!NOTE]
> `analyze` can send file content to Google Gemini to get suggestions. Add `--offline` to keep it on your machine. `apply` and `rollback` never call Gemini.

## Try it

The sample files are already in the repository, and nothing gets moved. You need Python 3.10 or newer.

```bash
git clone https://github.com/xiaojiou176-open/fileman.git
cd fileman
bash tooling/runtime/bootstrap_env.sh
mkdir -p .runtime-cache/storefront-demo

FILEMAN_ALLOW_HOST_EXECUTION=1 bash tooling/runtime/run_analyze.sh \
  --offline \
  --config ./contracts/runtime/config.example.toml \
  --input ./tests/fixtures/golden_input \
  --manifest ./.runtime-cache/storefront-demo/manifest.jsonl \
  --report ./.runtime-cache/storefront-demo/report.json
```

`FILEMAN_ALLOW_HOST_EXECUTION=1` runs the command directly on your machine. Without it, the script needs Docker.

Then open `manifest.jsonl` to see the plan. The [quickstart](docs/quickstart.md) continues with the dry-run preview.

## Ways to use it

| Interface | Use it to | Start here |
| --- | --- | --- |
| Command line | Run `analyze`, `apply`, `rollback` and `report` | [Operator guide](docs/usage.md) |
| Web app | Review and edit the plan in a browser | [Web app](apps/webui/README.md) |
| MCP server | Let an agent inspect plans and queue dry runs. It cannot move files. | [MCP guide](docs/mcp.md) |

## Documentation

- [docs/usage.md](docs/usage.md): commands in detail
- [docs/architecture.md](docs/architecture.md): how the packages fit together
- [docs/open_source_runbook.md](docs/open_source_runbook.md): releases and repository rules
- [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md)

## Project status

This is limited-maintenance open source: issues and small pull requests are welcome, and replies may take a while.

<details>
<summary>For maintainers: generated release and runtime facts</summary>

## Minimal Truth Routes

Use the documents listed above. Treat repository docs as guidance rather than a live platform dashboard. The delivery-complete receipt comes from the quality gate, not from this page.

<!-- BEGIN GENERATED: root-release-identity -->
> Auto-generated: the current source package version comes from `pyproject.toml`. `current-head release` boundaries depend on local/CI runtime evidence, and a clean checkout does not carry a repo-local release evidence summary by default.

- **Current source package version**: `4.0.5`
- **Current current-head release tag**: `v4.0.5`
- **Current current-head release boundary**: `requires_local_release_evidence`
- **Current release publish status**: `unknown in clean checkout`
- **How to read this**: run `npm run release:truth`, then read `current_head_release_truth.status` before making current-head release claims.
- **Verified published closure**: only `published_release_verified` can be described as a verified published closure.
<!-- END GENERATED: root-release-identity -->

<!-- BEGIN GENERATED: root-web-api-routes -->
> Auto-generated: current Web API facts come from `contracts/api/web_api.openapi.yaml`; the full method/path list lives in [generated reference](docs/reference/web_api_routes.generated.md).

- **Jobs / history**: `/api/jobs`, `/api/jobs/history`, `/api/jobs/stream`, `/api/jobs/{job_id}`, `/api/jobs/{job_id}/review-queue`, `/api/jobs/{job_id}/review-queue/batch-triage`, `/api/jobs/{job_id}/review-rules/apply`, `/api/jobs/{job_id}/review-rules/from-examples`, `/api/jobs/{job_id}/review-rules/preview`
- **Job events**: `/api/jobs/{job_id}/events`, `/api/jobs/{job_id}/events/stream`, `/api/jobs/{job_id}/stream`
- **Manifest operations**: `/api/jobs/{job_id}/manifest`, `/api/jobs/{job_id}/manifest/batch`, `/api/jobs/{job_id}/manifest/conflicts`, `/api/jobs/{job_id}/manifest/conflicts/resolve`, `/api/jobs/{job_id}/manifest/rows/{row_id}`, `/api/jobs/{job_id}/manifest/view`, `/api/jobs/{job_id}/manifest/{row_id}/preview`
- **Job actions**: `/api/jobs/analyze`, `/api/jobs/apply`, `/api/jobs/rollback`, `/api/jobs/{job_id}/cancel`, `/api/jobs/{job_id}/retry`
- **Report / audit**: `/api/jobs/{job_id}/audit`, `/api/jobs/{job_id}/report`
- **Preferences**: `/api/preferences/learned-rules`, `/api/preferences/naming-templates`, `/api/preferences/review-rules`, `/api/preferences/runtime`, `/api/preferences/runtime/validate`, `/api/preferences/strategy-packs`, `/api/preferences/views`, `/api/preferences/watch-sources`
- `overlay` / `resolved snapshot` are internal model and file-output concepts, not stable public HTTP routes.
<!-- END GENERATED: root-web-api-routes -->

<!-- BEGIN GENERATED: root-runtime-topology -->
> Auto-generated: runtime services, default ports, runtime paths, and entrypoint facts live in [generated runtime topology](docs/reference/runtime_topology.generated.md).

- **Compose services**: `fileman-ci`, `fileman-web-api`, `fileman-webui`
- **Web API bind**: `loopback:18080`
- **WebUI bind**: `loopback:5173`
- **Persistent workspace docs alias**: `<workspace-root>`
- **Repo-local cache docs alias**: `<repo-runtime-cache>`
<!-- END GENERATED: root-runtime-topology -->

<!-- BEGIN GENERATED: root-ci-governance-summary -->
> Auto-generated: CI truth-chain, failure-domain policy, navigation entrypoints, and executable gate facts come from [required checks matrix](docs/required_checks_matrix.md), [runner contract](docs/runner_contract.md), and [ci.yml](.github/workflows/ci.yml).

- **Canonical truth path**: `build-ci-image -> change-detection -> {webui-build-test, quality-gate-full} -> functional-gate -> test`
- **Canonical gate**: `quality-gate-full`
- **Supplemental gates**: `webui-build-test` (frontend correctness), `functional-gate` (critical smoke), `test` (Python version parity)
- **Dual failure-domain required jobs**: None
- **Shared-pool-only required jobs**: None
- **Side workflows**: `pre-commit` bootstraps directly on hosted runners, while `live-integration` and `mutation-manual` reuse `reusable-build-runtime-image.yml`; runtime image build keeps provenance artifact wiring when the platform supports attestations.
- **Drift / evidence surfaces**: `nightly-drift-audit.yml`, `collect_ci_run_metrics.py`, `generate_ci_evidence_bundle.py`.
- **Local auxiliary evidence**: `npm run ci:local` writes repo-local CI metrics, a repo-local evidence bundle, and governed upstream receipts under the repo-local runtime cache directory; these are local derived reports, not Branch Protection truth. Read `truth.truth_class`, `truth.remote_traceability`, and `truth.authoritative_terminal_receipt` before treating the bundle as anything stronger. Older pass receipts remain historical audit evidence only; current closeout wording must follow the latest canonical terminal receipt.
- **Developer fallback**: use `bash tooling/gates/pre_push_gate.sh` (`standard/strict/full`) for fast local feedback before remote CI.
<!-- END GENERATED: root-ci-governance-summary -->

</details>

## Related projects

- [notebackup](https://github.com/xiaojiou176-open/notebackup): back up Apple Notes on macOS
- [notes-recover](https://github.com/xiaojiou176-open/notes-recover): recover Apple Notes from a copy
- [notebooklab](https://github.com/xiaojiou176-open/notebooklab): turn long context into structured notes

## License

[MIT](LICENSE)
