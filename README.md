# Coin Flips Matter in Games, and Averaging Replaces Them

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/coin-flips-matter-in-games-averaging-replaces-them.html) | [DOI](https://doi.org/10.5281/zenodo.25770797)

Is random communication essential for federated minimax optimization with local steps?

For the usual method yes, but averaging can replace it. For strongly monotone and Lipschitz operators with condition number κ, ProxSkip communicates at random times and needs O(κ log(1/ε)) rounds. The paper proves that the same method with a fixed number of local steps needs Ω(κ^(4/3)) rounds in the worst case, for every step size and number of steps, already for quadratic games with at most three clients. The fixed schedule can even diverge exponentially, because the local rotation resonates with the update of the control variates. If each client sends a geometrically weighted average of its local iterates, a deterministic method needs only O(κ log(1/ε)) rounds for all such operators.

Keywords: federated learning, minimax optimization, variational inequalities, ProxSkip, SCAFFOLD, local steps, communication complexity, saddle point problems, lower bounds, derandomization

[Programs](supplement.zip)

The [first release](main_old_2026-12-29.pdf) of December 29, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25770025)).
