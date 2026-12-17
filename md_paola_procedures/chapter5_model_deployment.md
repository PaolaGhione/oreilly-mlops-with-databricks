# Chapter 5 - Machine Learning Model Deployment: notes from reading the code

Study notes by Paola Ghione, prepared with the support of Claude on 16 and 17 December 2026, for the book "MLOps with Databricks: Machine Learning and GenAI Applications End to End" by Maria Vechtomova. The chapter has no notebooks, so **this is not a procedure**: the files were read and nothing was deployed. The unit tests were run afterwards, on 17 December 2026. Code checked at commit `11ea435`.

## 1. The ML pipeline (`mlops/resources/ml_pipeline.yml`)

One Lakeflow job on serverless compute, scheduled on Mondays at 06:00 (Europe/Amsterdam).

| Task | Script | Runs when |
|---|---|---|
| `preprocessing` | `scripts/preprocess_data.py` | always |
| `train_model` | `scripts/train_register_model.py` | after preprocessing |
| `model_updated` | condition task, no script | after training |
| `deploy_model` | `scripts/deploy_model.py` | only if `model_updated` is 1 |

- The pause status comes from the bundle variable `schedule_pause_status`: `UNPAUSED` in `prd`, `PAUSED` by default.
- The scripts read their arguments with `create_parser()` (`src/hotel_booking/utils/common.py`): subcommand `common` or `train_deploy_model`.
- A change to the wrapper logic alone does not necessarily reach the endpoint: `deploy_model` runs only when the new model beats the previous one.

## 2. CI/CD (`.github/workflows`)

| File | Trigger | What it does |
|---|---|---|
| `ci_mlops.yml` | pull request to `main`, paths `mlops/**` | `uv sync`, pre-commit, pytest |
| `cd_mlops.yml` | push to `main`, paths `mlops/**` | `databricks bundle deploy` to `acc` and `prd` |

Findings:

- **The commands run from the repository root**, while `pyproject.toml`, `.pre-commit-config.yaml` and `databricks.yml` are in `mlops/` and no `working-directory` is set. As written, both workflows would fail.
- **`acc` and `prd` are two jobs of one matrix**, with no order between them: `prd` does not wait for `acc`.
- **No automated acceptance step** is defined in the workflows. Manual approvals can be configured in the GitHub settings, which the files do not show.
- CD overrides only `git_sha`; the `branch` variable keeps its default (`main`).
- The `contents: write` permission is meant to push a tag, but no step does it.
- On a fork, workflows are disabled until they are enabled in the Actions tab (observed on 16 December 2026).

Possible fix for the working directory (not tested, not applied):

```yaml
defaults:
  run:
    working-directory: mlops
```

The CI also needs `--config` to point pre-commit to its configuration file.

## 3. Tests (`mlops/tests`)

46 test functions, all unit tests, some with `pytest-mock`. From the `mlops` folder: `uv run pytest`.

| File | Tests |
|---|---|
| `test_common.py` | 8 |
| `test_config.py` | 7 |
| `test_data_loader.py` | 4 |
| `test_data_processor.py` | 8 |
| `test_exceptions.py` | 1 |
| `test_lightgbm_model.py` | 5 |
| `test_monitoring.py` | 8 |
| `test_pyfunc_wrapper.py` | 3 |
| `test_serving.py` | 2 |

- No integration test runs in CI and no task writes a commit status back to GitHub.
- `resources/testing.yml` defines jobs that run the notebooks, to be started by hand.

Run locally on 17 December 2026, in PowerShell, from the `mlops` folder:

```powershell
uv run pytest -v -o addopts=""
```

`-v` lists each test; `-o addopts=""` clears the options in `pyproject.toml`, including `--no-summary`, which would hide error details.

| Item | Result |
|---|---|
| Tests | 47 of 47 passed (46 functions, one parametrized over two cases) |
| Time | 9.81 s |
| Warnings | 5, non-blocking (pydantic `schema` field name, MLflow type hint, sklearn feature names) |
| Environment | Windows, Python 3.12.8, pytest 8.4.2 |

The tests use mocks: they do not show that the code works on Databricks.

## 4. Limits on Databricks Free Edition

| Point | Effect |
|---|---|
| Serverless compute only | the classic cluster in `ml_monitoring.yml` is not available |
| One workspace per account | `acc` and `prd` cannot be separate workspaces |
| Inference table not supported | `serve_model` always enables it, so it cannot be used as it is |

Reference: [Free Edition limitations](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations).
