---
name: debrief
description: Run at the end of an agent-assisted work session to find the concepts the agent relied on, survey the user on which they know, and log gaps.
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

## 3. Rank and pick the top 4

Score each candidate on:
1. **Verification gap** (highest weight): could the user have checked the agent's
   conclusion without this concept? If not, it ranks high.
2. **Divergence**: the user's own hypothesis or wording missed or contradicted it.
3. **Recurrence**: it appears in `concepts.md` already, or is likely to recur in
   the user's work.
4. **Transferability**: a principle beats a one-off fact.

Keep at most 4. Fewer is fine. If nothing qualifies, say so in one line and stop.

## 4. Survey (hard stop)

The survey comes first. Do not explain any concept, give exercises, or summarize
the session until the user has rated the list. End your turn after asking.

For each concept, prepare:
- **Name** (short)
- **One line**: what it is, in plain terms, without giving away the full reasoning
- **Where it mattered**: one line pointing at the moment in this session

Ask with the interactive question tool if one is available, all concepts in a
single call where the tool allows:
- GitHub Copilot in VS Code: `ask_questions` (`#vscode/askQuestions`)
- Claude Code and Claude: `AskUserQuestion`

Options for each concept:
- `Know it`: could explain it and apply it without help
- `Intuitive`: used or sensed the idea, but didn't know its name or the theory
- `Fuzzy`: recognize it, couldn't apply it alone
- `Don't know`

The user can type "skip" for a concept that isn't relevant to them.

If no question tool is available, print a numbered list and ask for a compact
reply, e.g. `1k 2i 3f 4d` (k = know, i = intuitive, f = fuzzy, d = don't know,
s = skip), then stop and wait.

## 5. Spot check, then one deep dive

Keep the user's reading and typing small. One deep dive per debrief, not one
per gap.

**Spot check.** Self-ratings are unreliable. If the user rated anything
`Know it`, pick one and ask one multiple-choice question (3-4 options, via the
question tool if available) that requires applying it to this session's data,
not a definition. Make the wrong options plausible misreadings. If the answer is
wrong, downgrade the concept to `fuzzy` and say why in one sentence.

**Intuitive.** For each `Intuitive` concept, give the proper name, a one-line
definition, and one line connecting it to what the user already did or sensed.
No exercise.

**Deep dive.** Pick ONE concept: the highest-ranked `Fuzzy` or `Don't know`,
preferring one that recurs in `concepts.md`. For it:
1. Walk through the problem: what the agent observed, what this concept says,
   and how it led to the conclusion, using this session's actual outputs
   (hostnames, IPs, and secrets redacted).
2. Say what the user could check on their own next time, without the agent.
3. Give one exercise of 10 minutes or less on this session's data, answerable
   with a short or multiple-choice reply. Reveal the answer only after the
   user attempts it.

For every other `Fuzzy` or `Don't know` concept, give one line and mark it as
queued. Do not explain it further now.

Offer the exercise; do not force it.

## 6. Record

Append or update one entry per rated concept in `~/.debrief/concepts.md`:

```
## <concept name>
- rating: know | intuitive | fuzzy | unknown | skip
- deep_dive: done | queued | none
- last_seen: YYYY-MM-DD
- times_seen: <n>
- spot_check: passed | failed | none
- context: <one line, no hostnames, IPs, secrets, or customer data>
```

Update existing entries instead of duplicating them. Never store raw logs,
command outputs, credentials, or internal hostnames.

End with one line: how many concepts were logged, and which one recurs most often
across sessions if any recurs.
