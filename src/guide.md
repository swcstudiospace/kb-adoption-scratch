# Guide

Adoption sequence: seed, merge without the stub variable (production
failure surfaces), enable the stub, bootstrap, merge again (apply).

Update two: this paragraph arrives via the second merged PR. The
pointer is at generation 0, so this merge must APPLY incrementally
and publish generation 1 — no hand wiring, trigger only.
