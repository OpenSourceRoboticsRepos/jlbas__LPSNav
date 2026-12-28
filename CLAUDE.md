# CLAUDE.md

## What it is
LPSNav (Bastarache, Nielsen, Smith, ICRA 2023): a local planner that chooses motion primitives by their legibility and
predictability with respect to the passing side. The repository is a small 2D Python simulator with six policies:
`orca`, `sfm`, `social_momentum`, `sa_cadrl`, `ga3c_cadrl` (the last two with bundled weights, inference only), `lpsnav`.

## Run (upstream)
From the folder `lpsnav/` (all paths are relative to it): `python sim.py [-c config.toml]`. Needs the submodule
`lpsnav/policies/Python-RVO2` built and installed. There are no tests.

## Architecture
- `sim.py`: loop over the scenario configurations; the random generator is seeded with the iteration number.
- `env/scenario_factory.py`: basic (`predefined`), `random`, `circle` and `custom` scenarios. The ego agent (first one) runs the
  policy; the others run `human_model` unless `homogeneous = true`.
- `env/env.py`: 20 Hz simulation, collision check, trajectory logs.
- `policies/agent.py`: second-order unicycle and motion primitives; one module per policy.
- `utils/eval.py`: metrics. With `only_valid`, a configuration where any policy failed is dropped for all policies.
- `config/config.toml`: all settings. The tracked values are not the evaluation's: `iters` is 1 or 3 and `uniform_bnd` is 0.

## Docker (replication)
- `Dockerfile`: Python 3.10, December 2022 package versions, Python-RVO2 fetched at the submodule's commit.
- `docker/run_demo.py`: default command, 90 short runs, ends with `[demo] RESULT: PASS|FAIL`.
- `docker/run_eval.py`: full evaluation, resumable. `docker/analyse.py`: independent metrics and comparison with the thesis.
- `docker/calibrate_bnd.py`: shows why `uniform_bnd` is 0.5. `docker/criterion.txt`: criterion written before the scored runs.
