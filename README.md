[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![make.fun rank](https://make.fun/badge/desk-spec-rego-20261211/y7540590-blip/desk-spec-rego-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![make.fun reward](https://make.fun/badge/desk-spec-rego-20261211/y7540590-blip/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

# Rego in JavaScript — desk round entry

This repository is the entry for the make.fun desk round
[desk-spec-rego-20261211](https://make.fun/bounty/desk-spec-rego-20261211).

A desk/v1 entry carries no code of its own: `DESK.json` at the root names the
`spec-rego` campaign, and this tree holds only that file, this README, the
MIT `LICENSE`, and make.fun's `.makefun/` claim file. The actual work — leaves
of the spec-rego design, a plain-JavaScript reimplementation of Rego (the
Open Policy Agent policy language) matching OPA v1.23.0 — is built and checked
on the campaign's desk, one leaf per submission, and credited leaves are what
score points in the round.

## How it runs

There is nothing to run from this repository. The campaign's design, leaves
and public examples live in the campaign repository on the desk; a leaf is
developed there against `tools/run.mjs` and sent to the desk for checking
against the house's hidden cases.
