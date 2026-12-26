# Development and verification

Use the latest stable Bun, with a minimum supported version of `1.4.2` (`engines.bun: ">=1.4.2"`). There is no fixed `packageManager` pin. The Bun runtime policy is separate from the pinned Pi development graph and `bun-types` dependency.

```bash
bun install --frozen-lockfile
bun run ci
bun pm pack --dry-run
```

`@pi/presence` is pinned exactly to `github:spi-ca/pi-presence#v2-20261223-1`. Do not use a range, sibling path dependency, or the retired package name. `test` and coverage commands use Bun's `--isolate` per-file fresh global object because the shared presence registry and process coordinator are intentionally process-global within an extension runtime; this prevents unrelated test files from inheriting their retained state. Pi development types are pinned exactly to `@earendil-works/pi-coding-agent@1.5.1`; the non-optional peer range remains `*`. Register `ui_prompt_start` and `ui_prompt_end` directly through the Pi `1.5.1` `ExtensionAPI`; do not add event-registration fallback, unsafe casts, or runtime-version shims. Keep `agent_end` terminal derivation and `agent_settled` settlement as separate callbacks; continuation preserves the active long-running budget until settlement. Pass the settlement's `aborted` boolean through the same fenced live/pending reducer; an older event without that field preserves terminal derivation. Provider-free lifecycle tests cover tool/retry/compaction-window cancellation, startup replay, and stale ownership. See [nested tool-result semantics](event-contract.md#pi-tool-result-and-continuation-semantics) for count projection and parent failure handling.

Extension scope is Herdr socket transport, managed-authority detection, lifecycle-to-pane reporting, fixed safe presentation, exact ten-token projection, aggregate native TUI prompt and accepted V2 `ask_user` waiting state, and the workspace-summary lease. Shared V2 protocol and lifecycle behavior are canonical in the pinned [V2 API](https://github.com/spi-ca/pi-presence/blob/v2-20261223-1/docs/api.md), [lifecycle guide](https://github.com/spi-ca/pi-presence/blob/v2-20261223-1/docs/lifecycle.md), and [terminal fixture](https://github.com/spi-ca/pi-presence/blob/v2-20261223-1/fixtures/normative.json). Upstream Herdr and Pi core are out of scope.

## Pi 1.5 host-owned behavior

Pi 1.5 validates tool arguments with `@earendil-works/pi-schema`; the baseline CI graph now includes that package at exact `1.5.1`. Presence registers only passive observers, not tools or parameter schemas, so there is no TypeBox/validation migration in this extension.

Inline `ctx.ui.custom()` components may pass `blocked: { kind, message }` to report native OSC 7501 waiting status only while visible. In Pi `1.5.1`, an overlay honors the same option from being shown until `done()`, even while hidden with `setHidden()` or covered. The most recently shown open blocking prompt supplies the status details; closing one keeps the others blocked. `/reload` and session switches remove and dispose all extension overlays, including hidden ones, but leave Pi's own overlays open. See [native status coexistence](event-contract.md#pi-native-program-status-coexistence). This is separate from the existing aggregate `ui_prompt_start`/`ui_prompt_end` lifecycle and is not a new shared V2 or Herdr event. Do not replace native prompt spans, accepted V2 `ask_user` state, or the companion's balanced `herdr:blocked` lease with this option, inspect its message, or patch the managed Herdr integration. Standalone/companion authority and managed asset `9` remain unchanged. Existing provider-free lifecycle tests cover native/V2 overlap in both arrival orders, fixed private projections, and balanced companion acquire/release across replacement and shutdown; no new runtime hook is needed. These tests do not exercise Pi's actual dialog stack or a live Herdr pane.

Pi 1.5 also reads root `CHANGELOG.md` by default for packages that load extensions. Package version `2026.1223.1` uses the matching `## [2026.1223.1]` heading (release tag `v20261223-1`), with the prior history preserved below, for native Extension Updates on the next fresh launch after an observed version increase. First discovery records a baseline without showing a notice; `/reload` is not a fresh-launch update notice. No `pi.changelogPath` override or custom notice renderer is needed.

References: installed Pi [1.5.1 changelog](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/CHANGELOG.md), [extension contracts](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/extensions.md), [custom UI status](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/tui.md#use-custom-screens-and-overlays), and [package changelogs](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/packages.md#show-a-changelog). These establish host contracts, not live terminal, native update-notice, or Herdr smoke results.

## Pi 1.4 host-owned behavior

Pi 1.4 fixes resumed sessions and `/tree` navigation so default-active extension tools that a branch never added or removed remain available even when that branch recorded its tools before registration. `defaultActive: false` remains an opt-out. Tool registration and activation belong to the host and producers: this extension registers only observers and never changes the active-tool set or requests a continuation.

Pi also fixes stacking of concurrent native `select`/`confirm`/`input`/`editor` dialogs and inline `custom()` components. Presence continues to consume `ui_prompt_start`/`ui_prompt_end` as aggregate waiting edges, without inspecting dialog content or replacing UI methods. Terminal teardown recovery and Rex capability detection remain Pi-owned, just like OSC 7501 reporting; this extension does not emit terminal control sequences or install terminal-policy overrides. See [native input and terminal coexistence](event-contract.md#pi-native-program-status-coexistence).

These are upstream behavior changes reviewed against Pi's installed [1.4.0 changelog](https://github.com/earendil-works/pi/blob/v1.4.0/packages/coding-agent/CHANGELOG.md), [extension contracts](https://github.com/earendil-works/pi/blob/v1.4.0/packages/coding-agent/docs/extensions.md), and [terminal documentation](https://github.com/earendil-works/pi/blob/v1.4.0/packages/coding-agent/docs/terminal-setup.md), not evidence of a live terminal or Herdr smoke. Provider-free lifecycle and socket tests validate this extension's existing observer contract.

## Checks and coverage

| Command | Purpose | Output |
| --- | --- | --- |
| `bun run lint` | Biome lint with warnings treated as errors | Terminal output |
| `bun run check` | TypeScript no-emit check | Terminal output |
| `bun run test` | Full automated Bun suite | Terminal output |
| `bun run coverage` | Full suite with Bun text coverage | Coverage table on stdout |
| `bun run coverage:check` | CI coverage gate | Coverage table and pass/fail message on stdout/stderr |
| `bun run ci` | Lint, typecheck, then coverage gate | Combined terminal output |

The coverage gate requires at least **85% function coverage** and **90% line coverage**. It independently sanitizes stdout and stderr, rejects any totals row on stdout, and accepts exactly one Bun text-reporter `All files` totals row on stderr; it does not create a persistent coverage report directory.

Tests are intentionally layered:

- **Unit/module tests** cover configuration parsing, marker and identity validation, V2/presentation/protocol reducers, notification policy, Todo aggregate-only projection, queue semantics, and `WorkspaceSummaryLease` completion-relative timer behavior.
- **Integration-like Unix-socket tests** use real local Unix sockets to exercise request framing, EOF/multiple-line rejection, fingerprint validation, deadlines, queue recovery, client envelopes, runtime startup/teardown, and workspace `pane.list` eligibility. They do not require a real Herdr service.
- **Reload continuity regression** (`test/reload-continuity.test.ts`) uses a local socket and a stateful, deliberately narrow Herdr v0.9.5 session anchor/HookClear acceptance model. It checks accepted persisted session and state, not just emitted envelopes, across idle/active cache-busted reload and same-runtime reload. The fixture is not a full Herdr implementation or evidence of live Herdr behavior. Pi `reload` is mapped to Herdr `resume` only for the session-start envelope; the eligible old runtime must also avoid HookClear.
- **Opt-in real smoke** uses a real Herdr socket and shared live producers. It is manual only and excluded from `bun run test`, coverage, and automatic CI.

## Herdr 0.9.5 호환성 확인

호환성 대상은 Herdr `v0.9.5` / protocol `22`입니다. 로컬에 설치된 `0.9.3`, `0.9.4`, `0.9.5` 바이너리에서 `api schema --json`을 추출하고 `jq -S`로 정규화한 결과, 세 버전의 전체 schema SHA-256은 모두 다음과 같았습니다.

```text
9e2af207e9aa8183d4aeca5fde9cc48e7909bb40cdbd7cf21608a6d3ea78075b
```

mise에 각 버전과 jq가 설치된 환경에서 다음과 같이 재현할 수 있습니다. 파이프 중간 실패를 놓치지 않도록 Bash의 `pipefail`을 사용합니다.

```bash
set -euo pipefail
for version in 0.9.3 0.9.4 0.9.5; do
  echo "Herdr $version"
  mise exec "herdr@$version" -- herdr api schema --json | jq -S . | sha256sum
done
```

`PaneInfo`의 필수 필드·선택 필드도 기존 validator와 일치하므로 allowlist를 넓히거나 새 protocol을 허용하지 않습니다. managed integration asset `9`, standalone/companion authority, metadata와 workspace lease 계약, `resume_argv` 미전송 정책은 유지합니다. 과거 버전으로 고정된 resume 안전성 설계의 근거 링크는 역사적 조사 자료로 유지합니다.

이 비교는 **바이너리에 포함된 API 계약 확인**이지 실행 중인 서버의 버전이나 실제 UI 동작 확인이 아닙니다. 설치·mise 기본 선택이 `0.9.5`여도 기존 서버와 현재 셸의 PATH는 `0.9.4`일 수 있습니다. `mise exec herdr@0.9.5 -- herdr --version`으로 바이너리를, 같은 실행 접두사의 `herdr status server`로 서버 버전을 별도로 확인하세요. 업데이트만으로 기존 서버가 교체됐다고 간주하지 않습니다. 실제 `0.9.5` standalone/companion 동작은 아래의 별도 opt-in 검증 범위이며, 서버 재시작·handoff는 사용자 승인 없이 수행하지 않습니다. 아래 harness는 standalone만 검증합니다.

## Manual real-Herdr smoke

Use only a disposable standalone pane. In its configured workspace, the current `HERDR_PANE_ID` must be the sole `agent: "pi"` pane in Herdr's complete `pane.list` response; non-Pi panes may exist, but another Pi pane makes the workspace lease ineligible. Before any real relay, effective notifications must be disabled; set `PI_HERDR_PRESENCE_NOTIFICATIONS=false` (preferred) or `PI_HERDR_PRESENCE_NOTIFY_POLICY=disabled`. The harness refuses to run unless the guard is exactly `PI_HERDR_LIVE_SMOKE=disposable-standalone-pane`, `PI_HERDR_PRESENCE_METADATA=true`, notifications are effectively disabled, `PI_HERDR_PRESENCE_FINAL_CLEAR_MS` is at least `1000`, the managed marker is exactly absent, and the effective configuration selects standalone. It remains a disposable standalone/manual check: it is not a service, test fixture, or CI job.

The owner-only relay handles one framed request per connection, uses a per-request timeout, rejects malformed, multiple-line, and oversized responses, and rechecks the real socket fingerprint before and after connecting before it relays the request. It verifies startup/teardown ordering and exact projection envelopes. For the workspace lease, it captures and validates the full workspace-scoped `pane.list` response, confirms that the current pane is the sole `agent: "pi"` row, then verifies the `workspace.report_metadata` lease and its exact acknowledgement.

```bash
HERDR_ENV=1 \
HERDR_SOCKET_PATH=/absolute/path/to/socket \
HERDR_WORKSPACE_ID=disposable-workspace \
HERDR_PANE_ID=disposable-pane \
PI_HERDR_PRESENCE_METADATA=true \
PI_HERDR_PRESENCE_NOTIFICATIONS=false \
PI_HERDR_PRESENCE_FINAL_CLEAR_MS=1000 \
PI_HERDR_LIVE_SMOKE=disposable-standalone-pane \
bun run smoke:live
```

Never target a production or shared pane. This command is never automatic CI. By default the harness expects sibling `pi-ask-user` and `pi-subagent` checkouts; use `PI_ASK_USER_ROOT` and `PI_SUBAGENT_ROOT` to provide explicit absolute checkout roots when needed.

## Test conventions for new modules and scripts

Keep deterministic logic in focused module tests. For timer code such as `src/workspace-summary.ts`, inject a scheduler seam and assert completion-relative scheduling, latest-value behavior, non-overlap, failure recovery, and stop fencing. For runtime wiring, use a fake local socket plus the scheduler seam; test replacement and teardown cannot dispatch a stale workspace write.

Place distributable developer utilities in `scripts/` and invoke them through a named `package.json` script. Keep smoke harnesses out of `test/`: they must require an explicit destructive-safety opt-in and must not be collected by `bun test`. `scripts/check-coverage.ts` is the CI gate; preserve its explicit threshold and reporter-total validation when changing it.

Same-JavaScript-realm extensions are trusted arbitrary code. The process coordinator is fail-closed defense against accidental or structural misuse, not protection from an extension deliberately controlling the shared realm.

## Automatic CI compatibility matrix

Push and pull-request CI runs `bun run ci`, `bun pm pack --dry-run`, and a provider-free tarball smoke. The smoke installs the tarball in an isolated temporary consumer with lifecycle scripts disabled, injects exact Pi runtime peers, imports it, and invokes only a registration stub; it removes `KIRO_API_KEY`, sets `PI_OFFLINE=1`, and never invokes the real-Herdr smoke harness. All lanes use `oven-sh/setup-bun` with `bun-version: latest` (latest stable), assert that the installed version matches `steps.setup_bun.outputs.bun-version`, and enforce `>=1.4.2` with `Bun.semver`. Each lane logs the selected Bun version and the path and version of `cc`.

| Lane | Bun | Pi development graph | Install |
| --- | --- | --- | --- |
| locked baseline | latest stable (>=1.4.2) | `pi-coding-agent` exact 1.5.1 lockfile graph | `bun install --frozen-lockfile` |
| Pi 1.12 compatibility | latest stable (>=1.4.2) | complete exact 1.12.0 runtime graph in an ephemeral install | `bun install --no-save` |
| older compatibility | latest stable (>=1.4.2) | complete exact 0.85.1 runtime graph in an ephemeral install | `bun install --no-save` |

Each lane's repository-install graph verifier recursively inspects hoisted links and Bun `.bun` nested symlinks against its exact stack mapping. The two compatibility lanes temporarily pin the whole expected Pi graph so the wildcard peer cannot select a different version, then restore the manifest and confirm that it and the lockfile are unchanged. Separately, the tarball smoke deliberately injects the complete selected exact Pi graph and declared non-Pi peers into its isolated consumer as a deterministic compatibility harness against wildcard or transitive drift; it is not a minimal-peer-install proof.

The older lane preserves a regression check for hosts before nested tool calls and before the settlement `aborted` field while the wildcard host peer remains declared. None of the graphs includes `pi-client` or `pi-protocol`. Both modern graphs include `pi-codemode`, `pi-mcp`, and (since Pi 1.5) `pi-schema`. Pi 1.2 removed `@earendil-works/chord` from the modern runtime graph; only the older lane pins and verifies it. Graph checks reject unexpected installed Pi or chord packages.

Herdr package smoke intentionally tests only import/default-factory execution with no identity (inert registration), not a real host session or socket. Unix-socket lifecycle tests exercise active hook wiring; the manual live-Herdr smoke remains opt-in. A successful package smoke does not prove native Pi nested-tool execution or real Herdr interoperability.
