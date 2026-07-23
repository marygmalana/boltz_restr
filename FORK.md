# Fork: template-path fixes for the paper-code-5 (Boltz 2.2.0) snapshot

This fork builds on the reviewed **paper-code-5** snapshot (`72ae28e`) of
`cddlab/boltz_restr` — Boltz **2.2.0** plus the in-tree Restraint-Guided
Inference engine (per-ligand conformer/chiral restraints) — and backports two
template-path fixes from upstream Boltz **2.2.1**.

## Why

paper-code-5 was never exercised with **protein templates** (the upstream
examples have no `templates:` block), so its template code path is broken in two
places that Boltz 2.2.1 fixes. Any fold that supplies a template crashes:

1. **`parse_mmcif` / `mmcif_with_constraints`** build 5-field atom tuples, but
   this branch extended `AtomV2` with a 6th `conformer_restraint` field, so
   template parsing dies with `ValueError: could not assign tuple of length 5 to
   structure with 6 fields`. Fix: emit the 6th field (`0` for real,
   non-restrained mmCIF atoms).
2. **`featurizerv2.process`** applies template features during the affinity pass,
   whose token set is cropped, so the template `q_idx` overruns `num_tokens`
   (`IndexError: index N out of bounds for size N`). Fix (from 2.2.1): guard with
   `if data.templates and not compute_affinity:`.

## What changed vs `72ae28e`

Branch `template-cofold-fix` — three one-line changes:
- `src/boltz/data/parse/mmcif.py` — add the 6th `conformer_restraint` atom field.
- `src/boltz/data/parse/mmcif_with_constraints.py` — same.
- `src/boltz/data/feature/featurizerv2.py` — skip template features in the affinity pass.

The restraint engine is untouched.

## Not adopting `rgi-integration`

The upstream `rgi-integration` branch (Boltz 2.2.1 + the restraints re-extracted
into a separate `rgi_utils` package) requires **Python ≥ 3.12** and pins
`rgi_utils` to a branch inconsistent with its own code at HEAD. Keeping the engine
in-tree on 2.2.0 with this small template patch avoids both problems and stays on
Python 3.11.

## Runtime dependencies not declared upstream

The engine imports `torch_cluster` and (on GPU) NVIDIA cuEquivariance kernels,
which the `pyproject` does not declare. Install alongside: a prebuilt PyG
`torch_cluster` wheel matching your torch build, and
`cuequivariance-torch` / `cuequivariance-ops-torch-cu12` / `cuequivariance-ops-cu12`.
