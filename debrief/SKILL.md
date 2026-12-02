---
name: debrief
description: Run at the end of an agent-assisted work session (debugging, incident, design, coding) to find the concepts and principles the agent relied on, survey the user on which ones they actually know, and log the gaps. Use when the user types /debrief or asks "what should I learn from this session".
---

# Debrief

Turn the session that just happened into a short, honest skill check for the user.
The goal is not to summarize the session. It is to find what the agent knew that
the user may not, and let the user say which of those they actually understand.

## 1. Load prior state

Read `~/.debrief/concepts.md` if it exists. It lists concepts the user has already
rated. Skip any concept rated `know` in the last 60 days. Concepts rated `fuzzy` or
`unknown` before may come back; note that they are recurring.

If the file does not exist, create it on first write (format in step 6).

## 2. Extract candidate concepts

Read the whole session: the user's messages, your reasoning, commands run, and
their outputs. List concepts and principles that were **load-bearing**: the
conclusion or fix depended on them.

Include:
- Metrics, counters, protocol behaviors, and their interpretation
  (e.g. "rising TcpExtTCPOFOQueue means packets arrive out of order")
- Diagnostic techniques and why they work (e.g. reading traceroute hops,
  isolating a network path with an ephemeral debug container)
- Design principles and trade-offs that decided between options
- Rules of thumb the agent applied to rule hypotheses in or out

Exclude:
- Command syntax, flags, and API trivia that a lookup answers
- Concepts the user explained or used correctly themselves in this session
- Anything not actually used to reach a conclusion

## 3. Rank and pick the top 5

Score each candidate on:
1. **Verification gap** (highest weight): could the user have checked the agent's
   conclusion without this concept? If not, it ranks high.
2. **Divergence**: the user's own hypothesis or wording missed or contradicted it.
3. **Recurrence**: it appears in `concepts.md` already, or is likely to recur in
   the user's work.
4. **Transferability**: a principle beats a one-off fact.

Keep at most 5. Fewer is fine. If nothing qualifies, say so in one line and stop.

## 4. Survey

For each concept, prepare:
- **Name** (short)
- **One line**: what it is, in plain terms, without giving away the full reasoning
- **Where it mattered**: one line pointing at the moment in this session

Ask the user to rate each one. If an interactive question tool is available
(such as AskUserQuestion), use it, one question per concept, with these options:
- `Know it`: could explain it and apply it without help
- `Fuzzy`: recognize it, couldn't apply it alone
- `Don't know`
- `Skip`: not relevant to me

If no such tool is available, print a numbered list and ask for a compact reply,
e.g. `1k 2f 3d 4s 5k` (k = know, f = fuzzy, d = don't know, s = skip).

## 5. Spot check and follow-up

Self-ratings are unreliable. If the user rated anything `Know it`, pick one of
those and ask one short question that requires applying it to this session's
data (not a definition). Judge the answer briefly and honestly. If the answer is
wrong or vague, downgrade it to `fuzzy` and say why in one sentence.

For each `Fuzzy` or `Don't know` concept, give:
- A 2–4 sentence explanation grounded in this session's actual outputs
- One exercise of 10 minutes or less that uses this session's data where possible
  (e.g. "here is hop 4–9 of the traceroute; what does the latency jump tell you?")

Offer the exercises; do not force them.

## 6. Record

Append or update one entry per rated concept in `~/.debrief/concepts.md`:

```
## <concept name>
- rating: know | fuzzy | unknown | skip
- last_seen: YYYY-MM-DD
- times_seen: <n>
- spot_check: passed | failed | none
- context: <one line, no hostnames, IPs, secrets, or customer data>
```

Update existing entries instead of duplicating them. Never store raw logs,
command outputs, credentials, or internal hostnames.

End with one line: how many concepts were logged, and which one recurs most often
across sessions if any recurs.
