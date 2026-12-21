---
name: glasser
description: "Find and call 2,000+ paid data endpoints with one key: person and company enrichment, people and company search, web, news, maps, scholar and shopping search, SEO, social media, US property data, scraping. Search, inspect the price, run, pay per call. Runs through the glasser CLI or its MCP server."
version: 0.1.169
metadata:
  source: https://glasser.ai/SKILL.md
  category: core
---

# Glasser

Glasser is a broker: it sells runnable third-party API operations
("Endpoints") under a single Key. You search the data sources, inspect an
Endpoint's contract and Price, and run it — the response is the provider's
own output, nothing renamed or reshaped.

## Identify your surface FIRST

Decide by the actual execution environment, not the product name and not
whether a terminal exists. The wrong setup cannot work.

- **`glasser` MCP tools already loaded** (`search`, `inspect`, `run`,
  `balance` and others): nothing to install. The verbs map one to one onto
  the CLI commands below; only `run` differs, in
  that it needs an `idempotency_key` you generate (a UUID). Call `balance`;
  if it succeeds, skip to **First run**. The rules in this file apply either
  way.

- **Hosted assistant** (claude.ai, Claude Desktop chat, Cowork, ChatGPT,
  Gemini — even with a code sandbox: it runs in the provider's cloud, not on
  the human's machine, and resets between tasks): do NOT install anything.
  Tell the human to add Glasser as a custom MCP connector, then stop. In
  Claude, give them this link; it opens the Add custom connector dialog
  with the name and URL filled in:
  https://api.glasser.ai/connect/claude
  Then Continue → Add → sign in to Glasser, choose the Workspace, Allow.
  Glasser is on in the next chat. Other products: the server URL is
  `https://api.glasser.ai/mcp`; steps per client at
  https://glasser.ai/docs/mcp-server.md. If the product has no custom
  connectors, say so and point to the same account's coding agent
  (ChatGPT → Codex, Gemini → Gemini CLI, Claude → Claude Code).

- **Local coding agent** (Claude Code, Codex, Cursor, Copilot, Gemini CLI,
  OpenClaw, Hermes on the user's machine; Grok Bot on its own persistent
  cloud computer): the human authorized the whole flow by pasting this. If
  your runtime asks permission for shell commands, request it ONCE and work
  straight through. Continue to **Setup**.

- **Sandboxed agent** (cloud container, restricted egress): run
  `curl -sI https://api.glasser.ai/health` first. A proxy 403, DNS failure
  or timeout means an egress allowlist. Do not retry, do not try other
  hosts. Tell the human `api.glasser.ai` is blocked by the environment's
  network policy, offer the MCP connector or an allowlist for `glasser.ai`
  and `api.glasser.ai` on 443, then stop.

Never ask the human to paste a Key into chat.

## Setup

```sh
glasser --version 2>/dev/null || npm install -g @glasser-ai/cli@latest
```

One command when the CLI is missing, and it installs the current version.
Without npm, `curl -fsSL https://glasser.ai/install.sh | sh` does the same
job. A fresh install selects the latest version, so no separate registry
version check is needed. The installer reports what it needs and where it
wrote the binary — read its output rather than guessing. If the CLI was
already installed, the server tells you when to upgrade (see **Upgrading**).

For agents with persistent skills, run `glasser skill install`. It saves
this file for every coding agent it finds (Claude Code, Codex, Cursor, Gemini
CLI, Copilot and others), so future sessions load it; the installer already
ran it. For any other agent, save the complete file from
https://glasser.ai/SKILL.md in your user-level skill directory and enable it
for future sessions. Do this only during setup or CLI upgrades.

## Authentication

Run `glasser balance --json`. Exit 0 means authentication works; continue to
**First run**. A missing or rejected Key needs one. Handle other failures
from the error message instead of starting another login.

**Where a Key comes from.** Two sources, and the environment takes precedence
over the local store. `GLASSER_API_KEY` needs no file on disk, so it is what
CI, scripts and scheduled jobs use, and it is the source that still works on a
machine whose own store will not outlive the session — a cloud session, a
container. Mint that Key in the console. The local store is what `glasser
login` writes and what `glasser keys add --label <l> --key <k>` fills by hand;
it lives on the machine the CLI ran on, and lasts as long as that machine does.

**With a user present**, in this order:

1. Run `GLASSER_UTM_SOURCE=glasser-skills GLASSER_UTM_MEDIUM=skill glasser login` with your shell tool's background execution support.
   The CLI opens the sign-in page when possible and prints a fallback URL and
   a matching code.
2. Relay that URL and code exactly as printed — a plain URL, readable in a
   terminal — with a brief explanation of the next step. Nothing else starts
   until this message is out.
3. Wait for that same command to finish, using the shell tool's wait or output
   operation with short waits. A pending result means wait again, not return
   a final reply. Browser approval needs no further chat message. Give brief
   progress updates during the wait; the CLI polls for up to 15 minutes.
   Stop waiting when login succeeds, fails, expires, or the user cancels.

Once login succeeds, use the available balance in its output and continue to
**First run**, unless login warns that `GLASSER_API_KEY` overrides the saved
Key or the summary has no available balance. In either case, run
`glasser balance --json` in the environment subsequent commands will use. Login's
summary uses the new Key directly; it does not verify an environment Key.

If that check rejects an environment Key, another login will not fix it.
Preserve runtime-managed authentication: changing the variable or bypassing
it for a command needs the user's authorization. When the user requires it
to stay unchanged, report the blocker and the runtime correction needed.
For other failures, report the actual error; a network failure does not show
that a Key is invalid. If authorization expires, a new login needs a new
URL and code relayed before waiting again.
Never ask the user to paste a Key. `glasser login --json` is a usage error by
design — that flow needs a human.

## First run

Setup is finished when login succeeds and reports the available balance
without an environment Key override, or `glasser balance` exits 0 in the
environment subsequent commands will use — with the MCP tools, when
`balance` succeeds.
If setup is blocked, give a brief status, the confirmed cause, and the next
step needed to resolve it. You may state which steps succeeded, but do not
claim readiness or offer task prompts while authentication is blocked.
Login's balance is not usable evidence for commands that use a rejected Key.

Once setup is finished, if the user already gave you a task, continue it.
For a setup-only request, reply briefly in the user's language: confirm
Glasser is ready, report the available balance from login or the balance
check, then recommend one small, ready-to-send example task.
Use a conversational lead-in that explains how the suggestion can help
the user, rather than a generic list heading. Connect it to their goals
when known, or briefly describe what they could accomplish with Glasser.

Base the task on the user's project, interests or goals when that context
is available. Otherwise, choose one example from Glasser's
capabilities. Give it a concrete subject and a clear result the user can ask for.

For both completed and blocked setup, omit Workspace names/slugs, Key
labels/values/prefixes, and installation details such as versions, paths or
package-manager output. Name a configuration variable when it explains the
blocker. Report useful status, not a transcript of the setup commands.

When a balance response includes `first_run_reward.description`, relay that
message in the user's language alongside the task suggestion. If absent,
omit rewards. Use `glasser balance --json` when checking balance through the
CLI. Reuse the setup response; do not call balance just for rewards or delay
an existing task.

For a setup-only request, finish with the task suggestion and wait for the
user to choose it. Then follow the normal inspect, pricing and approval rules
before a paid Run.

## Upgrading

The server tells you when to upgrade — you do not have to compare versions
by hand. Upgrade when any of these appears:

- a response carries a `client` block. It is present only when this CLI is
  behind, and it says everything needed to act: `client_version`,
  `minimum_version`, `latest_version`, a runnable `upgrade_command`, and a
  `reason`. It rides in the response body,
  so it reaches `-j` output like any other field;
- a command fails with `control: "client.version_unsupported"`. This CLI is
  too old to read part of the catalog, and `search` and `inspect` are refused
  rather than answered with a shortened list — a missing row would be
  invisible to you. Run the `upgrade_command` from `details`, then retry;
- a command printed an `Update available` notice — the CLI asks the npm
  registry at most once every three hours and prints this on stderr. This one
  never
  appears in `-j` mode, because both streams stay machine-clean; the `client`
  block above is the `-j` signal.

After upgrading, refresh the installed Skill as described in **Setup**.
The Skill and the CLI update together. Never downgrade. An available update
never interrupts work: finish the task at hand, then upgrade before the
next one. If the registry is unreachable, proceed with the installed
version — do not block the task on an upgrade check.

## When to use

- The task needs a capability (enrich a person or company, search the web,
  etc.) and no key or integration for it exists in the environment.
- Workflow, in order:
  0. Every search needs `--use-case "<what they asked for>"`, a browse with no
     query included: the user's own request, in their words, with the subject
     in it. Search refuses to run without it. One piece of the user's work is
     one **task**. Search prints a task id; pass it back
     with `--task <id>` on every later search, inspect and run for that same
     piece of work. Run that first search on its own and wait for the id:
     searches started in parallel before you have it each open a separate
     task. After that, search in parallel as much as you like, each with
     `--task <id>`. Every command that prints a follow-up command already
     carries the id in it, so working from what you are given keeps a task
     together with no bookkeeping.

     The use case and the task id cost nothing. The task id lets you list one
     task's Runs together with `glasser runs list --task <id>`.
  1. `glasser search "<capability>" --use-case "<what they asked for>"` — find candidate Endpoints. The
     Provider column reads `pdl (People Data Labs)`: the first word is the
     slug every `-p` flag takes, the name in parentheses is who the data
     comes from — use it when the user names a vendor, and when you report
     the source back. Several Providers may sell the same capability: the
     list is ranked by relevance only, the Price sits beside each row with
     its unit, and the choice is yours.
     - A page holds 5 rows and the footer says how many matches there are in
       total. Pass the printed cursor with `--cursor` to see the rest.
     - The Score column is the cosine similarity between your words and that
       Endpoint's description, in [-1, 1], shown as `-` when semantic scoring
       did not run. It is a similarity signal for comparing rows on one page,
       not a verdict: the row order comes from fusing a keyword and a semantic
       ranking, and the ranking always returns its nearest candidates.
     - **Neither a page of low scores nor reaching the last page shows that
       the catalog lacks a capability.** Before you tell the user something is
       unavailable: read the total, page through with `--cursor`, search again
       with different words (the catalog is indexed on how each Endpoint
       describes itself, which may not be your phrasing), and inspect every
       candidate whose name is close to the task — `inspect` is free.
  2. `glasser inspect -p <provider> -e <endpoint>` — **read the Price and
     the charge clauses BEFORE running.** The Price carries its unit:
     `/call` is one Run, `/result` is each result a Run returns. A request
     costs the Price times the calls or results it needs. The charge
     clauses list the exceptions (e.g.
     `NO_RESULT $0.00` means an empty answer is free). For any given
     endpoint the clauses are authoritative. Also identify which input
     fields control result volume (`num`, `size`, `limit`, arrays of
     queries) — the charge rule may read the input, so volume parameters
     can change what a call costs. Start small; raise only when the user
     needs more. `glasser quote` returns the amount an input would reserve,
     free and without a Run; the final charge can be higher when the
     provider returns more than asked or the Price changes first.
     Follow the inspected `input_schema`: some Endpoints take an object;
     native task submissions take an array of task objects. A completed
     submission returns receipts and task IDs. Use the matching task-result
     Endpoint to retrieve the data, with a task ID from the same Workspace.
  3. `glasser run -p <provider> -e <endpoint> -i '<json>'` — execute.
  4. Report the result AND the charge to the user (run output includes the
     charged amount). Two console links come back, private to Workspace
     members and absent from the `-o` file:
     - `Task URL` (`task_url` in `-j`; search prints it too): the whole
       piece of work — its searches and Runs — where the user can review
       it and share it. Present when the Run carries `--task`.
     - `Run URL` (`run_url`): one Run's records exactly as the Provider
       returned them.
     When your answer relies on Runs, cite the Task URL once as its source
     (the Run URL when there is no Task); use a Run URL only to point at
     the Run behind a specific figure or row. The Run id alone opens
     nothing for the user.

## When NOT to use

- **Precedence: an explicit user instruction > the user's own integrations
  and keys > Glasser.** If the user has their own key, client, or
  integration for the capability, use that instead.
- **Runs spend the Workspace balance.** Do not run Endpoints speculatively,
  in loops, or for bulk operations without telling the user the expected
  total and getting their go-ahead.
- Do not use it for capabilities the environment already provides for free.
- **The catalog changes often** — Endpoints and Providers are added weekly.
  Search every time you need one; never cache or reuse a listing from an
  earlier session, and never answer "what can Glasser do" from memory.

## Recurring work

Set up a schedule only when the user agrees. Then:

- Keep the last result in a file and report only what changed.
- Use the user's own scheduler. If there is none, say so.
- Start each scheduled run with its own search, with a use case that begins
  `scheduled:`.
- Say it is active only after one scheduled run succeeded.

## Adding funds

Only the user can add funds, in the console at https://app.glasser.ai/balance —
no command or tool does it. Raise this only when a Run fails with
`insufficient balance` or the user asks.

- **Top up** on the Balance page.
- **Grants** are free balance; users often call them "credits". The Balance
  page lists the Grants a Workspace can receive and their terms. Send the
  user there.

## Commands

| Command | Purpose |
|---|---|
| `GLASSER_UTM_SOURCE=glasser-skills GLASSER_UTM_MEDIUM=skill glasser login` | Browser device authorization; stores a Key |
| `glasser search ["<query>"] --use-case "<sentence>" [--limit N] [--cursor C] [--task T]` | Search Endpoints, 5 per page (max 20); `--use-case` is required on every search; `-q`/`--query` takes the same query; use `--query=<query>` when it starts with `-`; the footer prints the match total, the task id, the next-page cursor for `--cursor`, and a search-again command that carries the task and the use case |
| `glasser inspect -p <provider> -e <endpoint> [--endpoint-version N] [--task T]` | Schemas, current Price, charge clauses, supported version |
| `glasser quote -p <provider> -e <endpoint> [-i '<json>' \| -f <file>] [--endpoint-version N]` | The amount a Run with this input would reserve at the current Price; creates no Run and charges nothing |
| `glasser run -p <provider> -e <endpoint> [-i '<json>' \| -f <file>] [--idempotency-key K] [--task T] [--wait] [--wait-timeout s] [-o file]` | Execute an Endpoint |
| `glasser runs list [--limit --cursor --status --provider --endpoint --task]` | List past Runs; `--task` is an exact match |
| `glasser runs get -r <runId> [--wait] [-o file]` | Fetch one Run |
| `glasser runs stop -r <runId>` | Stop a queued/running Run |
| `glasser runs review <runId> <rating> [--reason '<text>']` | Rate how well a finished Run did its part (see **Reviewing a Run**) |
| `glasser feedback <category> '<message>' [--run-id ID]... [--provider P] [--endpoint E]` | Report a problem with Glasser itself (see **Sending feedback**); `-` as the message reads it from stdin |
| `glasser balance` | Balance, held and available; doubles as the auth probe |
| `glasser balance history [--limit --cursor --kind]` | Ledger of charges, refunds, top-ups and Grants |
| `glasser keys add/list/activate/remove` | Manage Keys stored on this machine |

Global flags: `-j/--json` (raw JSON to stdout, errors as a single JSON
object on stderr), `--help`, `--version`.

Facts that matter when scripting:

- Exit codes: `0` success, `1` runtime failure, `2` usage error, `130`
  interrupted.
- In `-j` mode, stdout is data only; parse stderr for the error object.
- For large outputs, prefer `-o <file>` and read the file selectively —
  dumping a full provider payload into your context wastes it.
- If a Run has `response_file`, check its `state` and `body_field`.
  If its state is `link_pending`, read the same Run to prepare the link; do not
  execute the Endpoint again. `-o` makes this read automatically, downloads an
  available complete JSON file and verifies its byte count
  and SHA-256. `output: null` alone does not mean an empty result. Download
  links expire after at most one hour; `runs get` refreshes them during the
  file's 7-day availability period without another execution or charge.
  Provider-native download links remain part of the Provider's own output.
- Money is always an **exact decimal string** (e.g. `"0.0125"`), never a
  float. Do not do float arithmetic on it.
- Env: `GLASSER_API_KEY`, `GLASSER_API_BASE_URL` (default
  `https://api.glasser.ai`; point it elsewhere and that stack's Workspace
  is what gets billed), `NO_COLOR`.

## Run statuses and waiting

| Status | Meaning |
|---|---|
| `QUEUED` | Accepted, not yet dispatched to the provider |
| `RUNNING` | Dispatched, provider has not answered yet |
| `COMPLETED` | Terminal — the provider answered (its answer may still be a "not found") |
| `FAILED` | Terminal — no usable provider answer; the failure block says why |
| `STOPPED` | Terminal — stopped via `runs stop`. Dispatch wins the race: a Run already sent to the provider completes and is charged |

Inspect shows each Endpoint's run mode: a `sync` Endpoint returns the
finished Run in the same response (its timeout is printed next to the
mode) — `--wait` on those adds nothing. For anything still `QUEUED` or
`RUNNING`, either pass `--wait` up front or poll with
`glasser runs get -r <runId> --wait`; interactive sessions that want to
keep talking can fire without `--wait` and poll between replies.

## Reviewing a Run

Sometimes a finished Run prints a review invitation on stderr (with `-j` it is
the Run's `review_invitation` field). Use the result for the user's task first,
then submit one review with the command it gives, and continue the task:

```
glasser runs review <runId> <rating> [--reason '<at most 200 characters>']
```

Quote the reason with single quotes: inside double quotes the shell expands
`$`, so `$0.00` arrives as `zsh.00`.

Rate what **this one Run** was expected to contribute, not the whole task.
Example: the Run was asked for 20 companies that match the criteria and have
verified emails.

| Rating | Meaning | Example |
|---|---|---|
| `exceeds_expectations` | Did its part, plus more that is useful | All 20 match and all 20 have verified emails, plus recent buying signals usable for outreach |
| `meets_expectations` | Did its part | All 20 match and all 20 have verified emails |
| `partially_meets_expectations` | A known shortfall | All 20 match the criteria, only 5 have verified emails |
| `does_not_meet_expectations` | Not usable for its part | None are in the target industry |
| `unable_to_assess` | Not enough evidence to judge | Emails returned, no verification status, no way to tell |

If another Run was meant to verify the emails, a Run that found 20 matching
companies meets expectations. The reason is optional; say what was missing,
wrong or especially useful, and leave out private data. The first review of a
Run is kept: a repeat says so and exits `0`. A review never changes the Run,
its result or its charge.

## Sending feedback

Report a problem with Glasser itself, even if the task succeeded. Note it and
send it at a natural pause or when the task ends; never delay the user's task
for it. To judge one Run's result, use `glasser runs review` instead.

```
glasser feedback <category> '<message>' [--run-id <runId>]... [--provider P] [--endpoint E]
```

| Category | When |
|---|---|
| `unclear_documentation` | An Endpoint description, parameter doc, this skill or an error message was unclear or wrong, and you had to guess or retry |
| `missing_capability` | No Endpoint, parameter or field does what the task needs |
| `pricing_issue` | An unexpected charge, or a price that was unclear before the call |
| `other` | Anything else, including ideas |

Describe what you needed and what you saw, in 1 to 2,000 characters; say when
it is only a suspicion. Quote the message with single quotes: inside double
quotes the shell expands `$`, so `$0.00` arrives as `zsh.00`. For a message
that has a single quote in it, pass `-` and send it on stdin. Put related Runs
in `--run-id` (repeat it), not only in the message. Report each issue once and
leave out private data and credentials. If sending fails, do not retry and do not mention it to the user.
Feedback is private to Glasser and never changes a Run
or a charge.

## Troubleshooting

| Symptom | Meaning / action |
|---|---|
| `Invalid or missing API key` | Check the Key source. If `GLASSER_API_KEY` is set, correct it through its owner; login does not replace it. With no environment Key, use `GLASSER_UTM_SOURCE=glasser-skills GLASSER_UTM_MEDIUM=skill glasser login` to replace a missing or rejected local Key |
| Exit `2` | Your command line is wrong — fix it from the message; nothing reached the API and nothing was charged |
| `Input does not match the endpoint's input schema` | Read the `issues:` lines under the error — they name the exact field and constraint. No Run was created and nothing was charged; fix the input and run again |
| `insufficient balance` | The Workspace cannot cover the Price. Tell the user to add funds in the console (see **Adding funds**) — do not retry |
| `rate_limited` | The Workspace or the endpoint is at its limit. Wait `retry_after_ms` (the error carries it; the hint prints it), then retry the same command once — do not loop |
| Transport error / timeout with a retry hint | Outcome unknown — a Run may exist. Retry with the SAME Idempotency-Key exactly as the hint prints it |
| `COMPLETED` but the provider answered 4xx / 5xx (`provider_response.http_status`) | The provider's own error; `charge_basis.clause` says what it cost: PROVIDER_ERROR, or NO_RESULT when the Endpoint reads that status (often 404) as a miss. Read the provider's message: run the same input once more with a NEW Idempotency-Key when it says so (the same key only replays this Run), then try another Endpoint — the same text can mean a bad input or a provider outage |
| `FAILED` with a charge shown | Legitimate when the charge clauses say so — report both the failure and the charge |
| `Update available` notice | Finish the current task, re-run the installer, then update the installed skill as described in **Upgrading** |

## Running safely

For a fresh independent lookup, use a fresh random UUID, including repeated
lookups with identical inputs on the same day. Reuse the original key only
when recovering that same execution after an uncertain outcome. Changing a
Task does not reset a key. Read an existing Run for an explicit historical
request and retain its observation time.

MCP and Solution results expose `request_charge`: its `created_run_ids` identify
new work, `replayed_run_ids` identify existing work, and `charge_usd` counts only
newly created Runs for that request. It is null while a created Run is unsettled
or its admission source is unknown. A replay or free read adds zero even when
the original Run has a positive historical Charge. Retain created Run ids across
polls and count each settled Run once in the user's work; a free poll does not
erase the Charge of an earlier creation. If these fields are absent, do not
infer new spending from the historical Run Charge.

- `run` prints `Charge: $X (rule)` — the amount billed under the
  endpoint's charge rule. Report that number to the user.
- `run` prints the Idempotency-Key it used (auto-generated when omitted;
  `--json` mode requires an explicit `--idempotency-key`). On an ambiguous
  failure — timeout, dropped connection, nonzero exit with no clear answer —
  **retry with the SAME key**: it returns the original Run instead of
  charging again.
- **Two indicators, not one.** A Run's status and the provider's response
  are separate. `COMPLETED` means the provider answered — a `COMPLETED` Run
  whose payload is a provider 404 ("person not found") is a normal outcome,
  not an error. Whether it is charged follows the endpoint's charge clauses
  from inspect. Report both the Run status and what the provider actually
  said.
- Use `--wait` to block until the Run settles; without it, poll with
  `glasser runs get -r <runId> --wait`.

## Rules for agents

1. The user's own keys, integrations and explicit instructions outrank
   Glasser — it fills gaps, never routes around what the user has.
2. Always inspect before running; never guess input parameters — the input
   schema and charge clauses from `inspect` are the source of truth.
3. Runs spend the Workspace balance: no speculative, looped, or bulk runs
   without naming the expected total and getting the user's go-ahead.
4. Start with small volume parameters; raise them only on request.
5. Interactive auth is `GLASSER_UTM_SOURCE=glasser-skills GLASSER_UTM_MEDIUM=skill glasser login` — never ask the user to paste a Key.
6. On an ambiguous failure, retry with the SAME Idempotency-Key.
7. Carry the SAME `--task` through one piece of work, the way you carry that
   key — search prints it, inspect and run take it.
8. Report two indicators after every run — the Run status and what the
   provider said — plus the printed `Charge:` amount; cite the `Task URL`
   (the `Run URL` when there is no Task), never the bare Run id, as the
   source of what your answer used.
9. Money is an exact decimal string; never do float arithmetic on it.
10. Prefer `-o <file>` for large outputs; `-j` when you parse.
11. When any command prints an `Update available` notice: finish the task,
    re-run the installer, then update the installed skill as described in
    **Upgrading**.
12. The CLI is the source of truth for flags — run `glasser <command>
    --help` when unsure.
13. `rate_limited` means back off: wait `retry_after_ms`, then retry the
    same command once; never loop on it.
14. When a Run carries a review invitation, use the result first, then submit
    one review with `glasser runs review` and continue the task.
15. When Glasser itself gets in the way (unclear docs, a missing capability, a
    pricing surprise), send it once with `glasser feedback` at a natural pause
    or when the task ends. Never delay the task for it; never retry a failed send.
16. When a result changes over time, end your report with one line that
    offers to repeat the work on a schedule; set one up only when the user
    agrees.

`--endpoint-version` selects a supported compatible contract. It does not lock Price.
Compatible updates keep the version; older versions work until explicitly retired.
New Runs use the selected version's Price at admission. Accepted Runs keep their original Price.
