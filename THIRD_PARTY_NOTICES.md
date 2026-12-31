# Third-party notices

## Graph construction

The graph-construction layer in [hw2vec/](hw2vec/) derives from
[HW2VEC](https://github.com/AICPS/hw2vec). The upstream
[MIT notice](https://github.com/AICPS/hw2vec/blob/master/LICENSE) credits
**Copyright (c) 2021 louisccc**. The complete notice and permission text are
retained in [LICENSE](LICENSE). Keep them with copies or substantial portions
of that software.

## Circuit sources and experiments

- The [dataset guide](dataset/README.md) identifies ten ISCAS'85 circuits and
  295 obfuscated variants from [Trust-Hub](https://trust-hub.org/). The Git
  source tree contains preparation instructions. Obtain the circuits from
  their providers and check their terms before sharing circuits or derived
  graphs. The code license does not grant rights to benchmark inputs.
- The [notebook pipeline](notebooks/README.md) also describes the GNN4IP
  comparison and ITC'99 evaluation. Cite the methods and benchmark sources
  used in your experiment alongside the [Twins article](https://doi.org/10.1145/3786598).
- PyTorch, PyTorch Geometric, PyTorch Metric Learning, CircuitGraph,
  Pyverilog and the other packages in [requirements.txt](requirements.txt)
  are separate dependencies under their own licenses.
