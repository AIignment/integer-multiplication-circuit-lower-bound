---
id: "frt_ae8cd8f66c0e"
type: step
program: "integer-multiplication-circuit-lower-bound"
title: "Push the frontier: Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication"
kind: "think"
status: "verified"
weight: 60
downstream: 4
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/integer-multiplication-circuit-lower-bound/#step-frt_ae8cd8f66c0e"
tags:
  - agihome/step
  - agihome/program/integer-multiplication-circuit-lower-bound
  - agihome/status/verified
---

# Push the frontier: Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication

Program: [[programs/integer-multiplication-circuit-lower-bound/index|Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication]] · Status: `verified` · Kind: `think` · Weight: 60

## Statement

Let C_mult(n) be the least gate count of an acyclic Boolean circuit with 2n input bits, all 2n output bits of the product of the two nonnegative n-bit inputs, arbitrary binary Boolean gates, unrestricted fan-out and depth, and no uniformity requirement. There exist constants c>0 and N such that C_mult(n)>=c*n*log2(n) for every n>=N.

## Dependencies

### Requires

- [[programs/integer-multiplication-circuit-lower-bound/pm-159-formalize|Formalize Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication in Lean 4]]
- [[programs/integer-multiplication-circuit-lower-bound/pm-159-frontier|Map barriers, subcases & attack frontier for Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication]]
- [[programs/integer-multiplication-circuit-lower-bound/task_9ae472f930125f91|Does AFKL survive unbounded fan-out?]]
- [[programs/integer-multiplication-circuit-lower-bound/task_9b254f9cba34ee49|Do O(n log n) multiplication circuits exist?]]

### Unlocks

- [[programs/integer-multiplication-circuit-lower-bound/frt_b69246558d82|Push the frontier: Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication]]
- [[programs/integer-multiplication-circuit-lower-bound/task_024b0a3564c80ac1|Audit Zhou’s claimed o(n log n) full-product Boolean circuits]]
- [[programs/integer-multiplication-circuit-lower-bound/frt_b03e648a7f68|Push the frontier: Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication]]

<!-- agihome:end -->

## Notes
