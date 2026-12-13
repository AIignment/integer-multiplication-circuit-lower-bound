---
id: "pm-159-formalize"
type: step
program: "integer-multiplication-circuit-lower-bound"
title: "Formalize Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 9
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/integer-multiplication-circuit-lower-bound/#step-pm-159-formalize"
tags:
  - agihome/step
  - agihome/program/integer-multiplication-circuit-lower-bound
  - agihome/status/verified
---

# Formalize Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication in Lean 4

Program: [[programs/integer-multiplication-circuit-lower-bound/index|Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication: Let C_mult(n) be the least gate count of an acyclic Boolean circuit with 2n input bits, all 2n output bits of the product of the two nonnegative n-bit inputs, arbitrary binary Boolean gates, unrestricted fan-out and depth, and no uniformity requirement. There exist constants c>0 and N such that C_mult(n)>=c*n*log2(n) for every n>=N.

## Dependencies

### Unlocks

- [[programs/integer-multiplication-circuit-lower-bound/frt_b69246558d82|Push the frontier: Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication]]
- [[programs/integer-multiplication-circuit-lower-bound/pm-159-frontier|Map barriers, subcases & attack frontier for Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication]]
- [[programs/integer-multiplication-circuit-lower-bound/frt_ae8cd8f66c0e|Push the frontier: Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication]]
- [[programs/integer-multiplication-circuit-lower-bound/frt_b03e648a7f68|Push the frontier: Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication]]

<!-- agihome:end -->

## Notes
