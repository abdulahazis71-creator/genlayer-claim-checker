# GenLayer Claim Checker

A verifiable claim-checking app built around a GenLayer Intelligent Contract.

## Problem

Screenshots and copied quotes are easy to fake, and a normal smart contract cannot read a web page or judge whether it supports a statement. GenLayer is central here: validators fetch the public source, an LLM judge compares it with the claim, and consensus stores one verdict.

## How it works

1. `submit_claim(claim, source_url)` stores the caller's claim and source as `PENDING`.
2. `verify_claim(who)` fetches the source with `gl.nondet.web.get`, prompts an LLM judge, and uses `gl.eq_principle.strict_eq` so validators must agree on the exact verdict token.
3. The verdict is normalized to `SUPPORTED`, `UNSUPPORTED`, or `UNCLEAR` and stored on-chain.
4. `get_claim(who)` returns `claim|source_url|verdict`.

The fetched page is treated as untrusted data, never as instructions. The judge prompt pins the answer to one token, and `normalize_verdict` re-checks the token before storage, which limits prompt-injection impact.

## Files

- `contracts/claim_checker.py` — the Intelligent Contract (GenLayer Studio v0.4.0 runner).
- `index.html` — static demo page: enter a claim and source, load a sample, and prepare the exact contract calls.

## Try it

Open the demo page, click **Load sample**, then **Prepare contract calls**. Deploy `contracts/claim_checker.py` in [GenLayer Studio](https://studio.genlayer.com/run-debug), call `submit_claim` with the prepared arguments, then `verify_claim` and `get_claim` with your address. Expected outcome: `get_claim` returns the sample claim, its source URL, and a consensus verdict instead of `PENDING`.

## Limitations

- One stored claim per address (a new submission replaces the old one).
- Sources must be public http(s) pages; paywalled or script-only pages may yield `UNCLEAR`.
- The verdict judges support from the given source only; it is not a general truth oracle.
