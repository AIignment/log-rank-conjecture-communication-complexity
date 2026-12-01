---
id: "pm-132-formalize"
type: step
program: "log-rank-conjecture-communication-complexity"
title: "Formalize Log-Rank Conjecture in Communication Complexity in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 3
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/log-rank-conjecture-communication-complexity/#step-pm-132-formalize"
tags:
  - agihome/step
  - agihome/program/log-rank-conjecture-communication-complexity
  - agihome/status/verified
---

# Formalize Log-Rank Conjecture in Communication Complexity in Lean 4

Program: [[programs/log-rank-conjecture-communication-complexity/index|Log-Rank Conjecture in Communication Complexity]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Log-Rank Conjecture in Communication Complexity: Prove that there is a universal constant C >= 1 such that, for every Boolean function f:X x Y -> {-1,1} on finite nonempty sets X,Y, D(f) <= C[log_2 max{2,rank_R(M_f)}]^C, where M_f(x,y)=f(x,y) is its sign communication matrix and D(f) is deterministic two-party communication complexity in bits.

## Dependencies

### Unlocks

- [[programs/log-rank-conjecture-communication-complexity/pm-132-frontier|Map barriers, subcases & attack frontier for Log-Rank Conjecture in Communication Complexity]]
- [[programs/log-rank-conjecture-communication-complexity/frt_e0b8e0092117|Push the frontier: Log-Rank Conjecture in Communication Complexity]]

<!-- agihome:end -->

## Notes
