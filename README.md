# Reducing Qubit Requirements for Quantum Optimization of the Redundancy Allocation Problem

Code and data for the course project *"Reducing Qubit Requirements for Quantum
Optimization of the Redundancy Allocation Problem"*.

The project reimplements the QUBO formulation of Lins et al. (2025), which
published no code, and compares it with two qubit-reduced encodings. Each
encoding is solved with QAOA (Qiskit Aer simulator), simulated annealing and a
random-sampling baseline. No quantum hardware or D-Wave account is needed.

## Main results

| | Paper encoding | Compact encoding | Unbalanced encoding |
| --- | --- | --- | --- |
| Logical qubits | 15–19 | 6–12 | 4–9 |
| Estimated physical qubits (Pegasus P16) | 28–49 | 7–24 | 4–14 |
| Ground state = optimum | 15 / 15 | 15 / 15 | 13 / 15 (λ₁ = λ₂ = 0.75) |
| QAOA, optimal runs (of 450) | 70 (16%) | 333 (74%) | 364 (81%) |
| Random sampling, optimal runs (of 450) | 56 (12%) | 360 (80%) | 380 (84%) |
| Simulated annealing, optimal reads (of 15,000) | 2,764 (18%) | 3,553 (24%) | 5,875 (39%) |

- **Compact encoding (exact):** tighter variable bounds, bounded-binary
  coefficients, and one merged cardinality constraint. Same optimum, about half
  the qubits.
- **Unbalanced encoding:** replaces the budget slack with −λ₁h + λ₂h²
  (Montañez-Barrera et al., 2024). λ₁ = λ₂ = 0.75 was tuned on 50 generated
  training instances, not on the 15 test instances.
- **What drives the success rates:** random sampling with the same "best of 1000"
  rule matches QAOA in every encoding. Per sample, depth-1 QAOA produces the
  optimal design about as often as uniform guessing (median 1.1×), while
  simulated annealing does so 2–237× more often. The gain therefore comes from
  the smaller search space, not from QAOA.

## Requirements

- **Python 3.12.** Python 3.14 has no prebuilt wheels for `qiskit-aer`.
- **Qiskit 1.x**, not 2.x (`qiskit-algorithms` 0.3 needs 1.x).

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt` lists the exact package versions used for the results.

## Files

| File | Purpose |
| --- | --- |
| `instances.py` | The 15 benchmark instances (Table 4 of Lins et al., 2025) |
| `instance_generator.py` | Random instances with the paper's rules, for λ tuning |
| `classical.py` | Exact solutions: exhaustive search and Pyomo + HiGHS (branch-and-cut) |
| `qubo_builder.py` | QUBO construction (`paper`, `compact`, `unbalanced`), decoding, qubit counts, Pegasus embedding, brute-force ground-state check, Qiskit export |
| `check_models.py` | Qubit counts, physical qubits and ground-state check for every instance and encoding |
| `tune_lambdas.py` | Grid search for λ₁, λ₂ on 50 training instances, then test on the 15 |
| `run_gate.py` | QAOA (and VQE) on the Qiskit Aer simulator; records P(opt) per run |
| `run_annealing.py` | Simulated annealing (dwave-neal); optional real D-Wave QPU |
| `run_random.py` | Random-sampling baseline with the same best-of-N rule as QAOA |
| `results/` | CSV result files used in the report |
| `log_*.txt` | Printed summaries of each run (see *Logs* below) |

## Reproducing the results

Each script writes its per-run results as a CSV to `results/`, or to the folder
given with `--out`.

```bash
# Exact optima of all 15 instances
python classical.py

# Qubit requirements and ground-state check
python check_models.py --lambda_1 0.75 --lambda_2 0.75

# Penalty tuning (50 training instances, seed 2026)
python tune_lambdas.py

# QAOA, 30 runs per instance (includes P(opt))
python run_gate.py --algo qaoa --opt cobyla --encoding paper   --instances 1-15 --reps 30 --out results/popt
python run_gate.py --algo qaoa --opt cobyla --encoding compact --instances 1-15 --reps 30 --out results/popt
python run_gate.py --algo qaoa --opt cobyla --encoding unbalanced --lambda_1 0.75 --lambda_2 0.75 --instances 1-15 --reps 30 --out results/popt

# Simulated annealing, 1000 reads per instance
python run_annealing.py --sampler sa --encoding paper   --instances 1-15
python run_annealing.py --sampler sa --encoding compact --instances 1-15
python run_annealing.py --sampler sa --encoding unbalanced --lambda_1 0.75 --lambda_2 0.75 --instances 1-15 --out results/lam_0.75

# Random-sampling baseline
python run_random.py --encoding paper   --instances 1-15 --reps 30 --out results/random
python run_random.py --encoding compact --instances 1-15 --reps 30 --out results/random
python run_random.py --encoding unbalanced --lambda_1 0.75 --lambda_2 0.75 --instances 1-15 --reps 30 --out results/random
```

For the λ-sensitivity tables, repeat the unbalanced QAOA and SA runs with
`--lambda_1 1 --lambda_2 1`, `1.5` and `2`, with output folders `results/lam_1`,
`results/lam_1.5` and `results/lam_2`.

## Logs

The `log_*.txt` files are not written by the code. The scripts print a one-line
summary per instance, and each command's output was saved by shell redirection:

```bash
python run_gate.py --algo qaoa --opt cobyla --encoding paper --instances 1-15 --reps 30 > log_qaoa_paper.txt
```

The full per-run data is in the CSV files in `results/`.

## Status labels

- **optimal**: the decoded design equals the exact optimum
- **feasible**: the design meets the budget and count limits, but is not optimal
- **infeasible**: the design breaks a constraint
- **slack errors** (paper and compact only): the design is feasible, but an
  auxiliary bit is wrong, so the energy is above the objective value G
- **P(opt)**: the share of QAOA's final samples that decode to the optimal design

## Settings and seeds

| Setting | Value |
| --- | --- |
| QAOA | depth p = 1, COBYLA, initial angles uniform in [0, 2π] |
| Sampling | Aer sampler, 1000 shots |
| Penalty weight γ | 1.5 (all encodings) |
| Unbalanced λ₁ = λ₂ | 0.75 (also 1, 1.5 and 2 for sensitivity) |
| Simulated annealing | dwave-neal, 1000 reads |
| Embedding | Pegasus P16 (`dwave_networkx.pegasus_graph(16)`), minorminer, seeds 1–10 |
| Seeds | runs 10598 · training instances 2026 · embeddings 1–10 |

## Results folder

| Path | Content |
| --- | --- |
| `results/check_model_results.csv` | Qubits, auxiliary share, physical qubits, ground-state check |
| `results/lambda_grid_train.csv` | λ grid: correct ground states out of 50 training instances |
| `results/qaoa_cobyla_p1_{paper,compact}.csv` | QAOA runs |
| `results/popt/` | QAOA runs with P(opt) |
| `results/lam_*/` | Unbalanced QAOA and SA runs for each λ pair |
| `results/anneal_sa_{paper,compact}.csv` | Simulated annealing |
| `results/random/` | Random-sampling baseline |

## Reference

Lins, I.D., Araújo, L.M.M., Souto Maior, C.B., Teixeira, E.S., Bezerra, P.T.L.,
Moura, M.J.C., Droguett, E.L. (2025). Quantum-based optimization methods for the
linear redundancy allocation problem: A comparative analysis. *Reliability
Engineering & System Safety*, 262, 111153.
https://doi.org/10.1016/j.ress.2025.111153

## License

MIT. See `LICENSE`.