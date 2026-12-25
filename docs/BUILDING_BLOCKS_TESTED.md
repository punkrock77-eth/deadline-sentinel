# Building blocks tested

Environment: Ubuntu 24.04, Python 3.12, openminion 0.1.27, local Ollama model.

- **Tools + forced_tools** — worked. Forced `urgency_report` ran before the
  first model sentence; brief numbers matched tool output.
- **Permissions / action policy** — worked. READ_ONLY tool ran unprompted;
  write tool `mark_done` triggered the approval callback and was denied
  without `--approve`, allowed with it.
- **Sessions** — worked. Same `session_id` across processes kept continuity.
- **Provider presets** — `setup --list-providers` and Ollama preset worked.
  An OpenAI-compatible custom `base_url` also worked after fixing the
  environment issue below.
- **Diagnostics** — `ProviderError` carries `code`/`message`; auth vs
  provider errors were distinguishable in output.

## Rough edges found

1. **httpx + NO_PROXY IPv6**: with `NO_PROXY` containing bracketed IPv6
   entries (`[fd8b:...::1]`), every provider call failed with
   `InvalidURL: Invalid port: ':1]'` before any request was sent. Root cause
   is httpx's proxy-pattern parsing of the environment, but OpenMinion
   surfaces it as a generic provider failure with no hint that the proxy
   environment is at fault. Workaround: `NO_PROXY=localhost,127.0.0.1`.
   Repro: `NO_PROXY='[::1]' python -c "import httpx; httpx.get('https://example.com')"`.
2. **`FileTodoStore` LRU order not persisted** (session todo module):
   after reopen, the most-recently-used session is evicted instead of the
   least-recently-used. Issue: https://github.com/openminion/openminion/issues/1299
   Fix PR: https://github.com/openminion/openminion/pull/1300
   (36 todo-store tests pass; the maintainer checkpoint on 21 Dec 2026
   independently verified the revised controls, all 36 passing).
   (Not used by this app directly; found while auditing
   session persistence for the sentinel's continuity story.)

3. **Retention hold cannot be re-added after release** (session retention):
   double-add raises a raw `IntegrityError` instead of a domain error, and a
   released hold cannot be re-added. Issue:
   https://github.com/openminion/openminion/issues/1301
   Fix PR: https://github.com/openminion/openminion/pull/1302

## Upstream status (checked 25 Dec 2026)

- Issues #1299 and #1301 and fix PRs #1300 and #1302 are open and not
  merged. Both PRs currently report a dirty mergeable state against the
  advanced `dev` branch; they are left as-is pending the maintainer's
  session/core decision (#1300) and retention-lifecycle decision (#1302),
  coordinated in https://github.com/openminion/openminion/issues/1306
- A separate private security report was filed through the repository's
  private vulnerability reporting. Details stay in that private channel;
  public tracking is https://github.com/openminion/openminion/issues/1308
  with a sanitized summary only.
