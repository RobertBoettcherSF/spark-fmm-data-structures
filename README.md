# spark-fmm-data-structures

Ada SPARK implementation of spatial data structures for Fast Multipole Methods (FMM), translating the fixed-grid pseudo-sort and prefix-sum algorithms from Hu et al. (arXiv:1301.1704) into verifiable, high-integrity code.

## What is in it

`Fmm_Data_Structures` (`fmm_data_structures.ads`, `.adb`, version 0.08):

- Up to 1,000,000 particles (`Vector_3D` positions) on a grid of up to 8 levels (8⁸ boxes).
- `Pseudo_Sort`: algorithm 1 of the paper (parallel pseudo-sort, fixed-grid method). It assigns each particle a box and a rank and fills the per-box histogram.
- `Compute_Bookmarks`: algorithm 3 (GET-BOOKMARK-AND-BOX-INDEX), a prefix sum over the histogram that gives each box its start and lists the non-empty boxes.
- `Compute_Morton_Index`: the 3D bit-interleaved Morton index of a point at a given level.

The procedures have `Global => null` and `Depends` contracts, and `Pseudo_Sort` requires non-negative coordinates.

## Build

```sh
gprbuild -c -P fmm_project.gpr -u fmm_data_structures.adb
```

This compiles the package. The `Prove` package in `fmm_project.gpr` sets the GNATprove switches (`--level=4`, `--no-inlining`).

## License

See `LICENSE`.
