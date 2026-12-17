# CLAUDE.md

## What this is

TMTDyn (S. M. H. Sadati et al., IJRR 2020; this snapshot dates from 2021 and is the code release listed for a
RAL 2022 paper): a MATLAB package for modelling and simulating hybrid rigid-continuum robots with
discretized lumped systems (Series Rigid Links, Euler-Bernoulli beams with relative/absolute states) and
reduced-order models (polynomial / Bishop-frame / spline shape functions). A domain-specific language
(method-chained builder classes in `hll/`) describes the world, bodies, joints, springs/dampers, ROMs and
external loads; `tmtdyn/tmt_eom_derive.m` derives the equations of motion with the TMT (virtual-power) method
using the MATLAB Symbolic Math Toolbox and writes them as `matlabFunction` m-files (optionally MATLAB Coder mex);
`hll/pipeline.m` then solves the static equilibrium (`tmtdyn/equil.m`, `fsolve`), integrates the dynamics
(`tmtdyn/dyn_sim.m`: `ode15s`, SUNDIALS CVODE/IDA, or the bundled Radau IIA in `tmtdyn/radau/`), animates
(`tmtdyn/anim.m`) and post-processes against motion-capture data. Single commit `d4b5ef0`, no tests.

## Layout

- `exp1_SRL.m` ... `exp6_ROM_spline.m` - the six examples (STIFF-FLOP pneumatic continuum manipulator),
  each a DSL script; `sample_exp_data.m` loads/conditions `exp/NoLoad.mat`, `Load1.mat`, `Load2.mat`
  (pressure inputs, tip pose, tip force) and uses `smooth` (Curve Fitting Toolbox).
- `hll/` - DSL builder classes (`tmtdyn.m`, `simulation_builder.m`, `robot_builder.m`, ... `pipeline.m`);
  `Reference.m` lists the DSL calls. They rely on overloaded `subsref` + `builtin('subsref')` chaining.
- `tmtdyn/` - derivation (`tmt_eom_derive.m`, `check.m`, `spline_fit.m`, `save_func.m`, `save_eom_mex.m`),
  numerics (`equil.m`, `dyn_sim.m`, `modal.m`, `radau/`), plotting (`anim.m`, `tubeplot/`), SUNDIALS
  wrappers, an IGES toolbox.
- `eom/` - working folder the pipeline writes generated EOM files to (only templates tracked).
- `eom - expN_... (...)/` - generated EOM m-files saved by the authors for each example (`EOM.m`, `EOM_eq.m`,
  `massF*.m`, `sprdmpF*.m`, `loadsF1.m`, `rjtipF.m`, `nqF.m`, ...; plus Windows `.mexw64`). Note: the
  `exp1_SRL (2n_l)` folder was derived with **3** links (18 states, `l_s/3`), not the `n_l = 2` in `exp1_SRL.m`.
- `results/expN_.../` - the authors' run: `Err.txt` (console log incl. tip error), `results_sys.mat`
  (workspace: `t_all`, `z_all`, `rjtip_all`, `par`), `results_post_proc.mat`, `video.mp4`.

## Build / run (upstream)

MATLAB with Symbolic Math Toolbox (+ MATLAB Coder for mex, Curve Fitting Toolbox for `smooth`); optional
SUNDIALS. Run an example script from the repo root, e.g. `exp1_SRL`. Outputs go to `./results/` and `./eom/`.

## Docker (replication)

- `Dockerfile` (`gnuoctave/octave:9.4.0`, CPU only, runs as uid 1000): default command
  `octave-cli docker/run_demo.m`.
- `docker/run_demo.m` - replays the numeric part of `hll/pipeline.m` for exp1_SRL (case 1, NoLoad) with the
  bundled EOMs in `eom - exp1_SRL (2n_l)`: `sample_exp_data`, static equilibrium (`fsolve` on `EOM_eq`),
  dynamics with `radau_edit` on `EOM` (RelTol 1e-3, AbsTol 1e-4, 100 Hz output, as in the authors' run), tip
  position via `rjtipF`, error metric of `post_proc.m`, and comparison with `results/exp1_SRL (2n_l)/results_sys.mat`.
  Prints `[demo] RESULT: PASS|FAIL`. Env: `TMTDYN_T_FINAL` (default 10 s; authors' run 7 -> 54.65 s),
  `TMTDYN_OUT` (output dir for `tip_trajectory.txt`, `tip_compare.png`; default a temp dir).
- `docker/octave_compat/smooth.m` - Octave stand-in for the Curve Fitting Toolbox `smooth(x, span, 'moving')`.
- Speed: the generated EOM files are interpreted (~60 ms per `EOM` call in Octave), so 1 s of simulated time
  takes ~4-5 min on one core (default 3 s window: ~15 min); the authors used MATLAB Coder mex files.
- Not covered: the symbolic derivation / DSL front end (needs MATLAB Symbolic Math Toolbox; Octave's
  `symbolic` package lacks `symengine`, `matlabFunction` optimisation and `codegen`) and examples 2-6.

```bash
docker build -t tmtdyn:demo .
docker run --rm tmtdyn:demo
docker run --rm -e TMTDYN_T_FINAL=20 -e TMTDYN_OUT=/out -v "$PWD/out":/out tmtdyn:demo
```
