# Multi-hazard flood surrogate

We build one fast flood model for five flood types: river, rain, coastal, flash and dam-break. It joins a simple, fast water solver with a small learned correction. Our main test is to hide one flood type and one region during training, and then test on them.

## Notebooks

| Name | Question | State |
|---|---|---|
| [S1.1_simple_1D_solver](S1_solver_setup/S1.1_simple_1D_solver.ipynb) | How does a small flood solver work? | done |
| [S1.2_first_gpu_flood](S1_solver_setup/S1.2_first_gpu_flood.ipynb) | Is the reference flood solver correct, and how long does one flood take? | done |
| [S2.1_grid_check](S2_training_floods/S2.1_grid_check.ipynb) | How fine does the reference grid need to be? | done |

Each name is S + stage + step + short title. For example, S2.1 is stage 2, step 1.
