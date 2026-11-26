# Data added with the revised manuscript (November 2026)

These archives contain the calculations added or repeated for the revised version of
*DEGAUSS in AMBER: GPU Molecular Dynamics and Alchemical Free-Energy Calculations*.
Each archive holds simulation inputs, topologies, starting configurations, the energy samples
used in the analysis, the results, and a script that recomputes the results from the samples.
Trajectories, AMBER source code and executables are not included.

| Archive | Contents | Manuscript |
|---|---|---|
| `hydration_common_volume.tar.xz` | Decharging and van der Waals decoupling of methanol, ethanol and benzene with direct scaling, the exponential-prefactor path and the classical softcore reference; three replicas at one common volume per solute | Table 5, Figure 2; SI Section S7 |
| `ibuprofen_common_volume.tar.xz` | Van der Waals decoupling of neutral ibuprofen with the same three paths; torsion statistics | Section 5.9, Figure 3; SI Section S8 |
| `gpu_decharged_benzene.tar.xz` | GPU direct scaling and GTI softcore for decharged benzene: timing records and energy samples | Section 5.4; SI Section S5.5 |
| `numerical_controls.tar.xz` | NVE simulations near the decoupled endpoint and with hydrogen mass repartitioning; analytical comparison of direct scaling with the Beutler and smoothstep softcore pair functions; the three NPT trajectories that complete the CPU-GPU density comparison | Section 5.2; SI Sections S2.3, S5.6 and S6 |
| `benzene_density_control.tar.gz` | Benzene transformation of Section S8 of the originally submitted SI, repeated at liquid density | not part of the revised SI |

`archives.json` lists the size and SHA-256 checksum of each archive, and `results/` holds a copy of the result files.

## Reanalysis

Install numpy, scipy and pymbar (versions in `../requirements-analysis.txt`), then for example

```sh
tar xf archives/hydration_common_volume.tar.xz
python hydration_common_volume/analyze_cycles.py hydration_common_volume/methanol hydration_common_volume/ethanol hydration_common_volume/benzene
tar xf archives/ibuprofen_common_volume.tar.xz
python ibuprofen_common_volume/analyze_cycles.py ibuprofen_common_volume/ibuprofen
tar xf archives/gpu_decharged_benzene.tar.xz
python gpu_decharged_benzene/analyze_gpu_benzene.py gpu_decharged_benzene
```

Each script recomputes the MBAR free energies and compares them with the deposited `results.json`.

## Relation to the other datasets

The AMBER `hydration_*` datasets and `neutral_paths` in the top-level `archives/` belong to the originally
submitted manuscript. The hydration free energies of the revised manuscript are those in
`hydration_common_volume.tar.xz`; Section S8 of the original SI is not part of the revised SI. The other
top-level datasets are unchanged.
