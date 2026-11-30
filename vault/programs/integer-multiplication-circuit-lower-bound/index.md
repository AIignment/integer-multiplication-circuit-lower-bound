---
id: "prog:integer-multiplication-circuit-lower-bound"
type: program
slug: "integer-multiplication-circuit-lower-bound"
title: "Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/integer-multiplication-circuit-lower-bound/"
repo: "https://github.com/AIignment/agiathome"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:ded17df0f7e16dc1e55a493ea1d18bcf78e8093fc1fdc76dcec56d005ecde480"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/integer-multiplication-circuit-lower-bound/)

Let C_mult(n) be the least gate count of an acyclic Boolean circuit with 2n input bits, all 2n output bits of the product of the two nonnegative n-bit inputs, arbitrary binary Boolean gates, unrestricted fan-out and depth, and no uniformity requirement. There exist constants c>0 and N such that C_mult(n)>=c*n*log2(n) for every n>=N.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/integer-multiplication-circuit-lower-bound/pm-159-formalize|Formalize Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication in Lean 4]] `verified` · w20
- [[programs/integer-multiplication-circuit-lower-bound/pm-159-frontier|Map barriers, subcases & attack frontier for Omega(n log n) Boolean Circuit Lower Bound for Integer Multiplication]] `verified` · w30
- [[programs/integer-multiplication-circuit-lower-bound/task_035bcc7c0f86e4cd|Small-n minimum circuits for shift]] `open` · w10
- [[programs/integer-multiplication-circuit-lower-bound/task_9ae472f930125f91|Does AFKL survive unbounded fan-out?]] `verified` · w10
- [[programs/integer-multiplication-circuit-lower-bound/task_9b254f9cba34ee49|Do O(n log n) multiplication circuits exist?]] `verified` · w10

<!-- agihome:end -->

## Notes
