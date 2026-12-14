# sealint: a case study

**Pre-deploy security checks for Solana programs.**

sealint reads a Solana program's source code, Anchor or native, and flags the
documented mistakes that keep costing users money, before the program goes
live. This page explains why it exists, what it covers, how it was built and
how it was tested. The source code is private; see [Access](#access).

## The problem

Most money lost on Solana has gone through bugs in individual programs, not in
the chain itself, and the same few kinds of mistake keep coming back. Two
public examples:

- **Wormhole, February 2022, about $320M.** The bridge trusted a system
  account without checking its address, so an attacker passed a fake one and
  skipped signature verification.
- **Cashio, March 2022, about $48M.** The program accepted collateral accounts
  without checking how they related to the real collateral, so worthless
  look-alikes passed.

Neither bug was exotic. Both belong to well-documented classes that a reviewer
can spot in source code. The gap is timing: audits are expensive and happen
late, while developers push changes every day.

## The goal

1. Catch documented, recurring mistakes in source code, on every change, before deploy.
2. Fit into the checks developers already run, including GitHub code scanning on pull requests.
3. Help defenders only. Nothing in the tool should make it easier to attack a program that is already live.

## What it covers

sealint has 17 rules across eight areas:

| Area | The question it asks |
|---|---|
| Authority | Is the account that approves an action actually required to sign, and is it tied to the state it controls? |
| Account trust | Before the program reads an account, does it check who owns it, what type it is and where it came from? |
| Program calls | When the program calls another program, can the caller swap in a different one? |
| System data | Are system accounts and signature-verification results read from the genuine source? |
| Account lifecycle | Can an account be set up twice, or come back after it was closed? |
| Derived addresses | Are program-derived addresses built so they cannot be forged or made to collide? |
| Token-2022 | Does the program handle tokens whose issuers keep powers over them (transfer hooks, freezes, permanent delegates)? This matters for tokenized stocks and other real-world assets. |
| Build settings | Does the deployed program check its own arithmetic for overflow? |

## How it works

```mermaid
flowchart LR
    A[Program source] --> B[Parser]
    B --> C[Facts about accounts,<br/>checks and calls]
    C --> D[Rules]
    D --> E[Report: text, JSON, SARIF]
    E --> F[CI and GitHub<br/>code scanning]
```

Design choices that shaped it:

- **Facts first, rules second.** The code is parsed once into a model of each
  instruction. Rules are small checks over that model, which keeps them easy to
  review and lets new rules be added without touching the rest.
- **Precision over volume.** A noisy linter gets switched off. A check only
  counts when it sits where it actually protects the risky step, so a check of
  the same name somewhere else cannot hide a real gap.
- **Every rule proves itself.** Each rule ships with a broken example program
  and a fixed one. The broken one must trigger exactly that rule, and the fixed
  one must trigger nothing.
- **Built to be extended.** The engine is a library, so a private set of rules
  can run on it without being published.
- **Small footprint.** A security tool should not drag in a large supply chain:
  four direct dependencies, all standard Rust crates (the usual source parser
  and a JSON writer).

## How it was tested

- **Example programs.** 17 rules, each with a broken and a fixed example, and
  35 automated tests in all. The examples compile against Anchor 1.2.2 and
  solana-program 2.3. The one exception uses a legacy function those versions
  removed, because that old code is exactly what its rule is for.
- **A real program.** sealint was run on an independent native payment-vault
  program of about 1,100 lines that verifies card signatures on chain. It
  reported nothing. Then nine mistakes were planted, one at a time, in copies
  of that program: missing signer, owner and address checks, broken
  signature-verification checks, a deprecated system-data loader and disabled
  overflow checks. sealint reported eight. The ninth removed a check that
  another check in the same function already made redundant, so staying quiet
  was the right answer.
- **What the real program taught.** Several gaps only showed up on real code.
  A common account name checked in one function could hide a missing check in
  another, so a check now has to sit in the same function as the risky step
  (or in a helper that is given the account). Signature offsets that were read
  but never compared looked fine, so they must now be compared. Helpers named
  after system accounts, and Solana's newer split libraries, also had to be
  recognized. With those fixes in, the eight results above held.
- **Continuous checks.** Every push runs formatting, linting with warnings as
  errors, and the full test suite.

## Responsible publication

sealint is built for developers and reviewers checking their own code. The
source stays private for now, and some things will never be published:

- exploit code or attack transactions;
- anything that scans deployed programs or on-chain bytecode for weaknesses;
- lists of vulnerable live programs or tokens.

## Limits

- It is a linter, not an audit. A clean run means none of these patterns were
  found. It says nothing about business logic, pricing or economic attacks.
- It reads code; it does not run it. It follows accounts within an
  instruction and into the helpers they are passed to, not across a whole
  program.
- Anchor 2, currently a release candidate with a new account system, is not
  covered yet.

## What's next

- Support for Anchor 2 once it is released.
- sealint is the first piece of a series on security for tokenized assets on
  Solana. It covers the "before deploy" stage.

## Access

The source is in a private repository. If you are reviewing this work, for a
role or an engagement, open an issue here or contact
[@FrontirBishop](https://github.com/FrontirBishop) to request access.

---

© 2026 FrontirBishop. All rights reserved.
