# Asymmetric CSS codes and transversal logical gates

> [!NOTE]
> Code rewritten and cleaned up in December 2026. AI assistance was used for code cleanup, debugging, and refinement of the notebook's Markdown documentation.

For cat qubits phase flips dominate (see [cat-qubit-noise-bias](https://github.com/Ata-Azizi/cat-qubit-noise-bias)), so an outer code should spend more distance on $Z$ errors than on $X$ errors. This notebook builds a small GF(2) toolkit for CSS codes, computes the two distances $d_X$ and $d_Z$, compares a square and an asymmetric code under biased noise, and checks transversal Clifford gates and fault propagation.

Notebook: [`asymmetric_css_codes.ipynb`](asymmetric_css_codes.ipynb) (saved with outputs).

## What it does

- GF(2) Gaussian elimination, rank, kernel, span membership, inverse.
- `CSSCode(H_X, H_Z)`: checks $H_X H_Z^T = 0$, gives $k = n - \mathrm{rk}H_X - \mathrm{rk}H_Z$, logical operators with $L_X L_Z^T = I$, and $d_X$, $d_Z$ by enumerating the logical cosets.
- Codes: phase flip repetition, Steane, Shor, and hypergraph products of repetition codes (planar surface codes, square and rectangular).
- Code capacity Monte Carlo with MWPM (PyMatching) under Z biased noise.
- Transversal H and CNOT in the symplectic picture; transversal S on Steane checked on the state vector.
- Pauli propagation through CNOT and H, and hook errors in a weight 4 stabilizer measurement.

## Results

| code | $[[n,k]]$ | $d_X$ | $d_Z$ |
|---|---|---|---|
| phase flip repetition | [[5,1]] | 1 | 5 |
| Steane | [[7,1]] | 3 | 3 |
| Shor | [[9,1]] | 3 | 3 |
| HGP rep3 × rep3 (surface) | [[13,1]] | 3 | 3 |
| HGP rep7 × rep3 | [[33,1]] | 3 | 7 |
| HGP rep5 × rep5 | [[41,1]] | 5 | 5 |
| HGP rep9 × rep3 | [[43,1]] | 3 | 9 |

All known parameters are reproduced; distances are also cross checked by brute force over low weight errors.

Code capacity, $p = 0.03$, $2\times10^5$ shots:

| $\eta$ | 5×5 ($d_X = d_Z = 5$) | 9×3 ($d_X = 3$, $d_Z = 9$) |
|---|---|---|
| 1 | 1.5e-3 | 1.8e-2 |
| 10 | 4.2e-3 | 6.6e-4 |
| 100 | 6.0e-3 | 5.5e-5 |
| 1000 | 5.9e-3 | 1.2e-4 |

With almost the same number of qubits, the asymmetric code is about 50 to 100 times better once $\eta \geq 100$. (The η = 100 and 1000 values of the 9×3 code are 11 and 23 failures, so the same within statistics.)

Transversal gates:
- Transversal H preserves the Steane code but not the surface code.
- Transversal CNOT preserves any CSS code pair and acts as logical CNOT.
- On Steane, $S^{\otimes 7}$ acts as logical $S^\dagger$ (the code is doubly even).
- CNOT never turns a Z error into an X error, while H does: CNOT is compatible with the bias, H is not.

## Running it

```
pip install numpy pymatching matplotlib jupyter
jupyter notebook asymmetric_css_codes.ipynb
```

Under a minute; seed is fixed.

## Limitations

- Code capacity only (perfect syndrome measurement), and X and Z errors are independent (no Y correlations).
- Distance search enumerates cosets, so it is limited to about 20 to 25 independent checks.
- Transversal S is only checked on Steane, by state vector.

## References

- D. Gottesman, *Stabilizer codes and quantum error correction*, PhD thesis, Caltech (1997). [arXiv:quant-ph/9705052](https://arxiv.org/abs/quant-ph/9705052)
- J.-P. Tillich, G. Zémor, *Quantum LDPC codes with positive rate and minimum distance proportional to $n^{1/2}$*, IEEE Trans. Inf. Theory 60, 1193 (2014). [arXiv:0903.0566](https://arxiv.org/abs/0903.0566)
- J. Guillaud, M. Mirrahimi, *Repetition cat qubits for fault-tolerant quantum computation*, Phys. Rev. X 9, 041053 (2019). [arXiv:1904.09474](https://arxiv.org/abs/1904.09474)
