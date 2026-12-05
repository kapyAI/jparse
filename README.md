# jparse

JSON from stdin or files that never dies on a bad response.

Ad-hoc API probes fail constantly in shell pipelines:
`curl ... | python3 -c "json.load(sys.stdin)"` raises `JSONDecodeError` and burns
the whole call when the response is empty (timeout, rate limit) or an HTML error
page. `jparse` parses when it can — and when it can't, it prints the raw head of
the response so the diagnosis arrives in the same round-trip.

## Usage

```bash
curl -sS -m 40 https://api.example.com/thing | jparse   # pretty JSON, or NOT-JSON + raw head
jparse file.json [more.json]                            # same for saved files
curl -sS URL | jparse | jq .paths | head                # chain field extraction after it
```

## Behaviour

- Valid JSON → pretty-printed, exit 0.
- Valid JSON followed by junk (grep headers, `echo ===` markers in a chain,
  concatenated documents) → parses the **first** container document, prints a
  `TRAILING` note. Plain `json.load` dies here with "Extra data".
- A bare scalar head (`7`, `true`, `null`) in mixed input is treated as junk,
  not the document — accepting it would print `7` and hide the real payload.
- Not JSON at all → `NOT-JSON <src>: <error>` + `HEAD <first 300 chars>`, exit 0
  (the diagnosis *is* the output).
- Missing file → `MISSING`, exit 1.

## Install

```bash
install -m 0755 jparse ~/.local/bin/jparse
```

Python 3.8+, stdlib only.

## Why

Built from a week of measured agent probe failures: 12 burned tool calls in 7
days traced to exactly this pattern. The tool makes the failure mode impossible
instead of reminding about it.

MIT
