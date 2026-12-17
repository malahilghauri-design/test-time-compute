# PRD: Test-Time Compute: Small Model, Longer Thinking

Author: Malahil Ghauri, BS Artificial Intelligence, The Islamia University of Bahawalpur.

## Problem
Can a small model gain accuracy by spending more compute at inference
time? This repo tests the core idea of Snell et al. 2024
(arXiv:2408.03314) on GSM8K maths problems: sample more, vote, revise,
and spend compute where the problem is hard, then measure accuracy
against tokens spent.

## Users
Students, researchers and judges evaluating this work. Primary user is named in README.

## Scope
In scope: code, evaluation, figures, demo and documentation in this folder.
Out of scope: paid services, private data, unapproved public claims.

## Success criteria
Measured results, not claims: n=10, self-revision 0.500 best. Not pushed, Manifest push failed 403 twice.

## Requirements
- Frozen evaluation protocol, baselines and oracle where possible
- Accuracy tables, graphs, cost and latency where relevant
- Claims ledger, reproducibility, citation
- Speakable brief before any interview, pitch or submission
