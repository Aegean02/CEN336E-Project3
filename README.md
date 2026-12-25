# P versus NP · CEN336E Project 3

**Selected position:** P = NP (a conjecture for this project)  
**Status:** The position and formal target are documented. The proof attempt and gap analysis still contain the course templates.

## Question and scope

Does every decision problem with polynomially verifiable certificates also have a deterministic polynomial-time decision procedure? The distinction between checking a supplied certificate and deciding whether one exists motivates the choice of P = NP.

**Formal target.** In the deterministic Turing machine model, for every language $L \in NP$ there exist a deterministic decider $M$, a constant $c > 0$ and an integer $k \ge 0$ such that for every binary string $x$, $M(x)$ accepts exactly when $x \in L$ and halts within $c(1+|x|)^k$ steps. This states the inclusion $NP \subseteq P$. The reverse inclusion follows because a verifier can ignore its certificate.

**Proposed focus for review:** examine the distinction between verification and decision. A specific construction is still pending. No proof or experimental result is claimed.

## Four-day plan (planned tasks)

| Date | Work | Completion check |
| --- | --- | --- |
| 23 Dec | Restore the starter layout, document the position and open the AI log. | All eight starter paths accounted for. |
| 24 Dec | Record the student's chosen route and argument in [the attempt](PROOF_ATTEMPT.md). | Each claim states its assumptions and unresolved steps are marked. |
| 25 Dec | Collect the student's evidence and review [the gap analysis](GAP_ANALYSIS.md). | Each reported measurement has a command and each conclusion states its limits. |
| 26 Dec | Review the AI critique, references and 4–6 page PDF against the handout. | Check the public link on the title page, figure instructions and commit history. |

The handout requires at least ten commits across at least three dates. The initial upload recorded the side in its commit message. The formal target was documented in a later commit. The original history is preserved.

## Repository guide

- [Proof attempt](PROOF_ATTEMPT.md) provides space for the chosen approach, numbered claims and unresolved steps.
- [Gap analysis](GAP_ANALYSIS.md) provides a template for linking each unresolved step to its evidence and limitations.
- [Experiment notes](experiments/README.md) describe the purpose of the experiments directory.
- [Python starter](experiments/dpll.py) is the course-supplied script for Python 3.10 or later.
- [Abandoned ideas](attempts/README.md) records discarded ideas and the reasons for dropping them.
- [AI log](AI_LOG.md) distinguishes AI assistance from independent checks.

Reproduction commands for report figures will be added when results are available.
