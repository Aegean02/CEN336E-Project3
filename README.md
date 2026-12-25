# P vs NP — CEN336E Project 3

I chose **P = NP** for this project. What interests me is the gap between checking a solution and figuring out whether a solution exists. I’m still working on the argument.

## What I’m trying to prove

In the deterministic Turing machine model, for every language $L \in NP$ there exist a deterministic decider $M$, a constant $c > 0$ and an integer $k \ge 0$ such that for every binary string $x$, $M(x)$ accepts exactly when $x \in L$ and halts within $c(1+|x|)^k$ steps. This states the inclusion $NP \subseteq P$. The reverse inclusion follows because a verifier can ignore its certificate.

## Project files

- [Proof attempt](PROOF_ATTEMPT.md) and [gap analysis](GAP_ANALYSIS.md)
- [Notes on ideas I set aside](attempts/README.md)
- [Experiment notes](experiments/README.md) and the [DPLL solver](experiments/dpll.py) provided with the assignment (Python 3.10+)
- [AI usage log](AI_LOG.md)
