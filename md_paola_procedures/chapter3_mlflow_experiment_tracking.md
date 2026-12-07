# MLOps with Databricks: Machine Learning and GenAI Applications End to End
## Chapter 3 - ML for traditional ML: MLflow experiment tracking (part 1)

Book author: Maria Vechtomova.

**Procedure followed by Paola Ghione with the support of Claude** on 6 and 7 December 2026, on Windows, with Databricks Free Edition. It continues the chapter 2 setup (document `chapter2_project_setup.md`).

**Placeholders:** `<repo>` (project folder, as in chapter 2), `<email>`, `<workspace-host>`. The real values (usage policy id, host, email, token) are not written here, so the file can be shared.

---

## 1. Evaluation metrics for LLMs

Typical metrics for RAG and LLM systems, almost always computed with an "LLM as a judge".

| Metric | Question | Required inputs | What it catches |
|---|---|---|---|
| **Faithfulness** | Is the answer supported by the retrieved context? | answer + context | hallucinations |
| **Answer relevance** | Does the answer address the question? | question + answer | off-topic or evasive answers |
| **Answer correctness** | Is the answer right compared with the ground truth? | answer + ground truth | factual errors |

- Faithfulness and relevance do not need ground truth: they can be computed in production too.
- Correctness needs an annotated dataset: it is used in offline testing.
- They are read together: an answer can be faithful but wrong (the retriever fetches the wrong context), or relevant but hallucinated.

## 2. Tracking URI and registry URI

By default MLflow saves everything locally (`./mlruns`). With MLflow managed by Databricks, when the code runs locally:

| Setting | Value |
|---|---|
| Tracking URI | `databricks://<profile>` |
| Registry URI | `databricks-uc://<profile>` (required since MLflow 3, even if tracking does not use it) |

In the book the example profile is `mlops-book`; here it is **`free-edition`**. The profile name is not written in the code: it lives in a `.env` file, excluded from Git, so each developer uses their own.

The function `set_mlflow_tracking_uri()` (in `mlops\src\hotel_booking\utils\common.py`):

- if `DATABRICKS_RUNTIME_VERSION` is **not** set (code running locally): loads `.env` with `python-dotenv`, reads `PROFILE` and sets the two URIs;
- if it is set (code running in the workspace): does nothing, MLflow is already configured.

`DATABRICKS_CONFIG_PROFILE` (step 8 of chapter 2) is used for authentication but does not set the MLflow URI: without `set_tracking_uri` MLflow would use `./mlruns`. This is why the function must be called at the start of every script.

## 3. The `.env` file

**Where:** PowerShell, in `<repo>\mlops` (next to `pyproject.toml`, from there `load_dotenv()` finds it).

```powershell
Set-Content -Path .env -Value "PROFILE=free-edition"
```

Check that it exists and that Git ignores it:

```powershell
Test-Path .env
git check-ignore -v .env
```

Result: `True` and `.gitignore:12:*.env`. The fork is **public**: `.env` must never reach GitHub. Since it is ignored, `databricks bundle sync` does not upload it to the workspace either.

Profile check:

```powershell
databricks auth profiles
```

Result: `free-edition (Default)`, Valid `YES`.

## 4. Running `chapter3_1.experiment_tracking_demo.py`

**Locally.** Where: PowerShell. The script paths are relative (`../demo_artifacts`), so it is launched from `notebooks`.

```powershell
cd mlops\notebooks
uv run python chapter3_1.experiment_tracking_demo.py
```

There is no need to set the URI by hand: `set_mlflow_tracking_uri()` does it. In a `.py` file, `mlflow.get_tracking_uri()` alone prints nothing: you need `print(...)`.

**In the workspace.** First, in `<repo>\mlops`, `databricks bundle sync` (if code in `src` changed, run `uv build` first). Then:

| Step | What |
|---|---|
| 1 | Open `/Workspace/Users/<email>/Courses_on_Books/oreilly-mlops-with-databricks/mlops/files/notebooks/chapter3_1.experiment_tracking_demo` |
| 2 | **General compute > Serverless**, usage policy `mlops-book` > **Start and attach** |
| 3 | **Environment** > **Base environment** > **More** > **Standard v4** (for every notebook) |
| 4 | **Dependencies** > **Added** tab: the wheel `.../files/dist/hotel_booking-0.1.0-py3-none-any.whl` |
| 5 | **Apply** (about 3 minutes), then **Run all** |

In the workspace the function sets nothing and `get_tracking_uri()` returns `databricks`. If an `ImportError` on `set_mlflow_tracking_uri` appears, the wheel in `dist` is older than the function: run `uv build`, sync, and reinstall the wheel in the notebook.

## 5. Where tracking can be seen

Locally and in the workspace, tracking goes to the **same place**: the Databricks workspace.

| Where | What you see |
|---|---|
| **Workspace > Shared** | the Experiment object (created at the first run) |
| **Experiments** (side menu) | all experiments; opening the script's one shows one row per run |
| Notebook, **Experiment** icon | the runs of that notebook |
| Script output | link `View run ... at: <URL>` |

Runs are not files in the folder: they live inside the experiment. Local and workspace executions go to the same experiment and are told apart by the **Source** column. `/Shared` exists in the Free Edition workspace (verified in the UI).

## 6. Adapting to your own fork

In the script (`notebooks\chapter3_1.experiment_tracking_demo.py`):

```python
exp_name = "/Shared/demo_mlops_tracking"
experiment = mlflow.set_experiment(experiment_name=exp_name)
mlflow.set_experiment_tags(
    {"repository_name": "PaolaGhione/oreilly-mlops-with-databricks"}
)
```

- Experiment name: `/Shared/demo_mlops_tracking` (in the book `/Shared/demo`). It must be an absolute workspace path with an existing parent folder.
- `repository_name` tag: the fork (in the book, the author's repository). The value is case-sensitive and must match the one used in the `search_experiments` filter.
- Search for other occurrences (tracked files only; `-i` ignores case):

```powershell
git grep -n -i "mvechtomova" -- .
git grep -n "Shared/demo" -- .
```

Only the JSON files generated in `demo_artifacts` remain (see point 7). References to the author in credits and bundle resources should not be changed blindly.

**Propagating a change** (three separate steps):

| Step | Command | Effect |
|---|---|---|
| Commit | `git add <file>` + `git commit -m "..."` | local repository only |
| GitHub | `git push origin main` | publishes to the fork |
| Databricks | `databricks bundle sync` | copies the files to the workspace; it does not go through Git |

Commit messages are always in English. The file is always added by name, never with `git add .` or `git commit -a`. Check: `git log -1 --oneline` and `git status -sb`.

Done for the tag: commit `Set experiment repository tag to my fork`, push and sync verified (the fork's tag appears in the workspace).

## 7. Files generated in `demo_artifacts`

The script writes `mlflow_experiment.json` (line 23) and `run_info.json` (line 52); `book_cover.pdf` is only uploaded as an artifact. The committed JSON files contain the author's execution data (experiment name, tags, user).

- They are not edited by hand: they are outputs.
- After a run they are rewritten with **the user's data** (user, host, id): with a public fork they **must not be committed**.
- To go back to the committed version, after inspecting them (`git diff demo_artifacts`):

```powershell
git restore demo_artifacts
```

## 8. Experiments and runs: main functions

**Experiment**

| Function | What it does |
|---|---|
| `mlflow.set_experiment(name)` | activates the experiment, creates it if it does not exist |
| `mlflow.create_experiment(...)` | creates it explicitly, with tags |
| `mlflow.set_experiment_tags({...})` | adds tags to an active experiment |
| `mlflow.get_experiment(id)` | retrieves it by id |
| `mlflow.search_experiments(filter_string=...)` | search by name or tag |

`experiment.__dict__` saved as JSON can be viewed with the VS Code extension **JSON Lens**.

**Run**

| Function | What it does |
|---|---|
| `mlflow.start_run(run_name, tags, description)` | opens a run; with `with` it closes by itself, otherwise `mlflow.end_run()` |
| `log_params`, `log_metrics`, `log_metric(key, value, step)` | parameters and metrics (metrics with `step` form a series) |
| `mlflow.get_run(run_id)` + `.to_dictionary()` | reads the run; `["data"]["metrics"]` and `["data"]["params"]` |
| `mlflow.search_runs(filter_string, order_by, ...)` | DataFrame with filters on status, time (ms), name (`LIKE`), metrics, tags |
| `mlflow.start_run(run_id=...)` | resumes an existing run |

A run's **parameters** are not overwritten; **metrics** are series of points (a new value with a different `step` is added to the history).

**Artifacts**

| Function | What it does |
|---|---|
| `log_artifact(path)` / `log_artifacts(dir, artifact_path=...)` | one file / one folder |
| `log_text`, `log_dict` | text or dictionary without going through a file |
| `log_figure(fig, name)`, `log_image(array, key, step)` | figures and images, even one per epoch |
| `mlflow.artifacts.load_dict / load_text / load_image` | read an artifact into memory (from `artifact_uri`) |
| `mlflow.artifacts.download_artifacts(artifact_uri, dst_path)` | downloads the files (here to `../downloaded_artifacts`) |
| `mlflow.log_input(...)` | links the training data to the run (traceability); used with model logging |
| `mlflow.<flavor>.autolog()` | records metrics and parameters without explicit code, for some frameworks |

## 9. Points verified in the code

1. **The `metrics.metric3>0` filter of `search_runs`** (line 74 of the script): with an empty experiment, at the first execution the search returned an empty DataFrame and `runs.artifact_uri[0]` raised `KeyError: 0` (line 105). The reason: `search_runs` (line 68) runs **before** the run is resumed and `metric3` is created (`mlflow.log_metric(key="metric3", value=3.0)`, line 79). With `metric3` the filter only works from the second execution, when a previous run already exists. **Fixed to `metrics.metric1>0`**, which exists from the first phase and also works at the first execution.
2. **Logged file:** the book logs `mlflow_meme.jpeg`, the repository has `book_cover.pdf` (line 82).
3. **`log_artifacts("../demo_artifacts", artifact_path="demo_artifacts")`** (line 85) uploads the **whole local folder**, including the author's `logged_model.json` (data from her run: user, path, cluster). In the workspace it stays private and is replaced when the `chapter3_3` notebook is run, which rewrites it. To track only the wanted files, a dedicated folder is better.
4. **`downloaded_artifacts/`** was not ignored by `.gitignore` (it showed up among untracked files). Excluded on the PC only, without modifying the repository, from the `<repo>\mlops` folder:

```powershell
Add-Content ..\.git\info\exclude "mlops/downloaded_artifacts/"
```

The Databricks CLI respects the same file, so the folder is not even synced to the workspace.

## 10. Status

| Item | Status |
|---|---|
| `.env` with `PROFILE=free-edition`, ignored by Git | done |
| `repository_name` tag on the fork: commit, push, sync | done |
| Experiment name `/Shared/demo_mlops_tracking` and `metric1` filter: commit `Rename demo experiment and fix run search filter to use metric1`, push, sync | done |
| `chapter3_1` locally | executed: runs `demo-run`, `subrun_1`...`subrun_4` and `top_level_run` in the experiment |
| `chapter3_1` in the workspace (Run all) | executed: runs with **Source** = notebook |
| `git restore demo_artifacts` after every run | to be done every time: the rewritten JSON files must not be committed |
| `chapter3_2.model_finetuning` | works in the workspace; locally 401 with Ray Tune, cause unknown (section 12) |
| `chapter3_3.model_logging_registering_demo` | executed locally (all cells) with the `_paola` copy (section 13); model registered as `mlops_dev.hotel_booking.hotel_booking_basic`, version 1 |
| `chapter3_4.model_evaluation` | executed locally with the `_paola` copy (section 15); the new model did not beat the registered one, no new version |
| `chapter3_3` and `chapter3_4` in the workspace | to do, in this order, after the local execution |

## 11. Note: `CatToIntTransformer` and categorical variables in LightGBM

**What the book and the repo say:** `CatToIntTransformer` (defined inside `LightGBMModel.train`, `mlops/src/hotel_booking/models/lightgbm_model.py`) encodes categorical columns as integers and converts them to pandas `category` dtype, so that LightGBM treats them as categorical. Categories never seen in training get `-1`.

**What really happens (verified on 6 December 2026):**

- The `ColumnTransformer` containing `CatToIntTransformer` returns a `numpy.ndarray` by default. In that step the `category` dtype is lost.
- As a result LightGBM treats the integer codes as ordinary ordinal numbers. This is shown by `pandas_categorical: None` in the booster, and by `feature_name` with anonymous names (`Column_0`, `Column_1`, ...).
- The class's `.astype("category")` conversion therefore has no effect on the trained model.
- The part about unseen categories works: `-1` is assigned and prediction does not fail.

**How to make categoricals reach LightGBM:**

- `ColumnTransformer.set_output(transform="pandas")` does not work on the current code. It raises `ValueError: Unable to configure output for CatToIntTransformer ... because set_output is not available`, because the class has no `get_feature_names_out`.
- Adding `get_feature_names_out` to `CatToIntTransformer`, `set_output(transform="pandas")` works. The DataFrame reaches LightGBM with `cat__meal` of `category` dtype, and `pandas_categorical` contains the list of codes. Column names become `cat__<name>` and `remainder__<name>`.
- `sklearn.set_config(transform_output="pandas")` works in training, but it is a global process configuration. It is not saved with the model in MLflow, so at serving time the output would go back to an array. It is not a solution.

**Metrics comparison** (real `hotel_booking` data, 12 months of training, 1 month of validation, parameters from `project_config.yml`, four validation months: August-November 2018):

| | rmse | mae | r2 |
|---|---|---|---|
| Pandas output (true categoricals) | 31.710 | 25.883 | 0.238 |
| Current (numeric codes) | 31.695 | 25.785 | 0.229 |

- Negligible difference, and the sign changes from one month to another (August better with pandas, October and November better with the current one). It is noise.
- Probable reason: few categories per column (meal type, room type, month, market segment) and shallow trees (`max_depth=3`).
- Limits of the test: only four months, fixed hyperparameters, no tuning.

**Decision:** the code stays as in the book. The model works and the metrics are equivalent. One point remains to flag in the book: the statement that integer features are treated as categorical does not match the real behavior with this pipeline.

The test was done with a script passed through stdin (no file created or modified in the repo).

## 12. Note: `chapter3_2.model_finetuning` (Ray Tune + Optuna): 401 locally, works in the workspace

**Situation:** the notebook optimizes LightGBM hyperparameters with Ray Tune and Optuna (5 trials). Each trial writes a nested run to MLflow, under a parent run, in the experiment `/Shared/hotel-booking-finetuning`.

**Locally (Windows, `uv run python`, Databricks Connect serverless, OAuth profile `free-edition`) all trials fail:**

- Each trial stops immediately, "after 0 iterations", on `mlflow.start_run(..., parent_run_id=...)`, which calls `client.get_run(parent_run_id)`.
- Error: `RestException: 401: Credential was not sent or was of an unsupported type for this API`.
- The final `RuntimeError: No best trial found for the given metric: rmse` is only a consequence.
- The main process works: it creates the experiment and the parent run, and reads `get_run` without problems.

**What was ruled out (with minimal, read-only tests):**

- PATs are allowed in the workspace: `databricks tokens list` responds (empty list) and `w.tokens.create` raises no error.
- The token cell (lines 90-94: `WorkspaceClient`, `DATABRICKS_HOST`, `DATABRICKS_TOKEN`) is not the cause. With all four lines commented out, the 401 appears identically.
- A Ray process launched on its own, with the same environment variables, calls `get_experiment` and `get_run` without problems (same tracking URI `databricks://free-edition`, `MLFLOW_TRACKING_URI` inherited by the worker).
- **The cause locally remains unknown.** The real script differs from the tests (for example it creates the `DatabricksSession` and starts from Tune), but what exactly was not identified.

**In the workspace it works (serverless, Standard v4, `hotel_booking` wheel in the Dependencies, project budget policy):**

- Here `SparkSession` applies, `set_mlflow_tracking_uri()` does nothing, and the book's token block is the intended one.
- Ray runs locally on the serverless node (2 CPUs). Warnings appear about `/dev/shm` and the metrics exporter: harmless.
- Result: `{'n_estimators': 150, 'learning_rate': 0.0177, 'max_depth': 3}`, with rmse 27.15, mae 20.53, r2 0.363.

| n_estimators | learning_rate | max_depth | rmse | r2 |
|---|---|---|---|---|
| 150 | 0.0177 | 3 | 27.15 | 0.363 |
| 250 | 0.0213 | 5 | 28.75 | 0.286 |
| 650 | 0.0598 | 15 | 29.92 | 0.226 |
| 450 | 0.1229 | 3 | 30.25 | 0.209 |
| 50 | 0.0150 | 10 | 30.70 | 0.185 |

- Trials with deep trees (`max_depth` 10 and 15) are among the worst.
- The config hyperparameters (0.05, 200, `max_depth` 3) gave rmse 28.49 and r2 0.30 on the same validation month (November 2018). Tuning improves by about 5%.
- The improvement is probably optimistic: the configuration is chosen and measured on the same month, with only 5 random trials.

**For the book / for next time:**

- This notebook should be run in the workspace. Locally the rest of the chapter can still be run with `uv run`.
- To start the code locally I used a copy `chapter3_2.model_finetuning_paola.py`, with `DatabricksSession.builder.serverless().getOrCreate()` instead of `SparkSession`. The copy is excluded from git and from sync by the pattern `mlops/notebooks/*_paola.*` in `.git/info/exclude`, so the change reaches neither GitHub nor the workspace. `skip-worktree` alone is not enough: it hides the file from git only, while `bundle sync` would upload it anyway.
- Huge output: the `[LightGBM] [Warning] No further splits with positive gain` messages fill the Databricks output, to the point of truncating it. They are harmless.
- Unexplained observation: the workspace log created the experiment `/Shared/hotel-booking-finetuning` with a different ID (`<workspace-experiment-id>`) from the one used by the local attempts (`<local-experiment-id>`). To be checked on the Experiments page.

## 13. `chapter3_3.model_logging_registering_demo`: local execution and model registration

### 13.1 Local cell-by-cell execution

Same logic as section 12: a local `_paola` copy, excluded from git and from sync with the pattern `mlops/notebooks/*_paola.*`.

**Where:** PowerShell, from the `<repo>` folder. `Copy-Item` copies the original file under a new name, in the same folder; the original is untouched.

```powershell
cd .\mlops\notebooks\
Copy-Item chapter3_3.model_logging_registering_demo.py chapter3_3.model_logging_registering_demo_paola.py
```

**Where:** VS Code, in the `_paola` copy. The only change compared with the original is how the Spark session is created:

```python
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.serverless().getOrCreate()
```

- The cells (`# COMMAND ----------`) are run in the VS Code **Interactive** window; at the first cell the Databricks extension panel also opens, which is normal.
- **Harmless warnings** seen during execution: sklearn warnings about feature names, and MLflow's hint about integer columns in `infer_signature` (missing values not handled by the signature). They block nothing.
- The training of `LightGBMModel` prints `[LightGBM] [Warning]` messages: as in section 12, they are noise.

### 13.2 Notebook flow (up to registration)

| Step | What it does |
|---|---|
| `set_mlflow_tracking_uri()` | sets the two URIs (section 2) |
| `ProjectConfig.from_yaml(...)`, `data_loader.split()` | config and data split |
| `LightGBMModel(config=cfg).train(...)` | trains the sklearn pipeline with LightGBM |
| `mlflow.set_experiment("/Shared/hotel-booking-training")` | training experiment |
| `Tags(git_sha=..., branch=...)` | traceability tags; here `git_sha` is a fixed example value (see the note on `git_sha` below) |
| `mlflow.start_run(...)` (without `with`) | the run stays open between cells, useful in a notebook |
| `mlflow.log_params(cfg.parameters.model_dump())` | parameters from the config |
| `infer_signature(model_input=X_test, model_output=model.pipeline.predict(X_test))` | the **signature** describes the types and names of the model's expected input and output |

The fixed `git_sha` is a limitation: the right value should be computed dynamically (CI/CD or the `GIT_SHA` environment variable) and it does not capture uncommitted changes. Locally MLflow already records `mlflow.source.git.commit` by itself.

### 13.3 The registration cell

```python
model_name = f"{cfg.catalog}.{cfg.schema}.hotel_booking_basic"
registered_model = mlflow.register_model(
    model_uri=logged_model.model_uri,
    name=model_name,
    tags=tags.to_dict(),
)
```

| Line | What it does |
|---|---|
| `model_name = f"{cfg.catalog}.{cfg.schema}.hotel_booking_basic"` | three-level name read from `project_config.yml`: `mlops_dev.hotel_booking.hotel_booking_basic` |
| `model_uri=logged_model.model_uri` | **which** model to register: the one already logged in the run (a reference to the artifact, not the in-memory model) |
| `name=model_name` | **where** to register it in Unity Catalog |
| `tags=tags.to_dict()` | applies `git_sha` and `branch` |

What happens in Unity Catalog:

1. If the registered model does not exist, it is created (this is the moment of the `creation_timestamp`).
2. **Version 1** is created, linked to the run that logged the model (the `last_updated_timestamp`, about 22 seconds later, seems to correspond to this step: a deduction from the timestamps). Re-running the cell creates version 2 under the same name, without a new model.

**Tags are on the version, not on the registered model.** The `get_registered_model` check in fact shows `tags={}`: `git_sha` and `branch` are on version 1.

| Level | What it represents | In our case |
|---|---|---|
| Registered model | the "container" with the name | `hotel_booking_basic` (empty tags) |
| Model version | a single registration | version 1 (with `git_sha` and `branch`) |

### 13.4 Claude Code note: the "Function" in Unity Catalog next to the model

**Observation:** in Catalog Explorer, in the `hotel_booking` schema, both *Functions (1)* and *Models (1)* appear, with the same name `hotel_booking_basic`.

**Claude Code note:** the Function is not an extra object, it is the model itself. In Unity Catalog a registered model is a subtype of the FUNCTION object: that is why it shares the `EXECUTE` permission with functions, and appears in `information_schema.routines` with `routine_type = FUNCTION` and `data_type = UNKNOWN_COLUMN_TYPE_NAME`.

**Check against the documentation (Databricks / Microsoft):**

| Point | Outcome |
|---|---|
| Same object, not two distinct objects | confirmed: registered models are a subtype of FUNCTION |
| Shared permissions | confirmed: they are granted with `GRANT ... ON FUNCTION`, `EXECUTE` allows loading a model for inference |
| Privileges to create a model | `CREATE MODEL` or `CREATE FUNCTION` on the schema |
| `routine_type = FUNCTION` in `information_schema.routines` | consistent (the view lists the catalog's routines) |
| `data_type = UNKNOWN_COLUMN_TYPE_NAME` | **not documented**: probably a placeholder, because a model has no return type like a SQL function |
| Double listing of *Functions* and *Models* in the interface | **not explicitly documented**: the documentation lists models separately |
| Deleting the model also removes the entry in Functions | plausible (same object), **not verified** |

**Checks run in the notebook (two cells):**

```python
from mlflow import MlflowClient
MlflowClient().get_registered_model(model_name)
```

```python
spark.sql("""
    SELECT routine_name, routine_type, data_type, created
    FROM mlops_dev.information_schema.routines
    WHERE routine_schema = 'hotel_booking'
""").show(truncate=False)
```

Main results:

| Field | Value | Meaning |
|---|---|---|
| `creation_timestamp` (model) | 1796661589500 ms | 2026-12-07 16:39:49.5 UTC |
| `created` (`routines`) | 2026-12-07 16:39:49.5 | **identical** to the previous one |
| `aliases` | `{}` | no alias set yet at the time of the check |
| `latest_versions` | `None` | in Unity Catalog this field is not populated; for versions, aliases or `search_model_versions` are used |
| `last_updated_timestamp` | about 22 s after creation | registration of version 1 |
| `description`, `tags` | empty | not set on the registered model |
| `routine_name`, `routine_type` | `hotel_booking_basic`, `FUNCTION` | a single row: no second Function |

The times are in UTC: in Rome time (UTC+1) the creation is at 17:39.

**Main evidence:** the two timestamps match to the tenth of a second. If the Function were a separate object created later, the times would differ.

**Conclusion:** there is nothing to do about the Function. It is how Unity Catalog represents the model in its metadata. The double entry in the interface is the same object seen from two sections.

## 14. `chapter3_3`: the pyfunc wrapper (`HotelBookingModelWrapper`)

### 14.1 What it is for

`mlflow.pyfunc` is MLflow's generic flavor: it packages any Python code behind the `predict` interface. In the book it is used when `model.predict` alone is not enough:

- custom output, as here (dict with price + 5% commission, rounded to 2 decimals);
- ensembles of separately trained models;
- context files needed for serving;
- access to external systems, for example a vector database.

### 14.2 How the code works

File: `mlops/src/hotel_booking/models/pyfunc_model_wrapper.py`.

| Piece | Role |
|---|---|
| `adjust_price` | module-level function: `round(price * 1.05, 2)` |
| `load_context` | called when you **load** the model; loads the sklearn pipeline from `context.artifacts["lightgbm-pipeline"]` |
| `predict` | predicts with the pipeline and applies `adjust_price`; returns `{"Total price per night": [...]}` |
| `log_register_model` | logs the wrapper, registers it in Unity Catalog as `hotel_booking_pyfunc` and sets the `latest-model` alias |

**What `log_register_model` does, in order**

1. Rebuilds the input example from the sklearn model's `input_example.json`.
2. Builds `conda_env`, with the wheel as a pip dependency.
3. Opens a run in `/Shared/hotel-booking-wrapper` and calls `pyfunc.log_model` with:
   - `artifacts={"lightgbm-pipeline": <sklearn model URI>}`;
   - `code_paths` (the wheel), `conda_env` and the signature;
   - the signature declares the output as a dict.
4. Registers the model and assigns the alias.

### 14.3 Key points

| Topic | Summary |
|---|---|
| `artifacts` dict | maps `logical name → URI`. MLflow downloads and copies the files into the pyfunc model. In `load_context`, `context.artifacts[name]` gives the local path. |
| When `load_context` runs | at `load_model`, not at `log_model`. Found by reading MLflow's code and running it. |
| `code_paths` + `conda_env` | needed because `adjust_price` is module-level. Without the wheel inside the model, serving raises `ModuleNotFoundError`, not at logging time but afterwards. |
| `uv build` | only needs to be redone if `src/` or the version changes. If `dist/` is ready and nothing changed, it is not needed. |
| `load_model` | returns a `PyFuncModel`, a generic wrapper. To predict, use `predict(X)`, with context and signature validation already built in. |
| `unwrap_python_model()` | gives back your own `HotelBookingModelWrapper` to access its attributes (`.model`). There `predict` needs `context=None`. It is not needed to predict. |
| Pickle locally | the check that rejects pickle outside Databricks only triggers if `MLFLOW_ALLOW_PICKLE_DESERIALIZATION` is `false`. The default turns out to be `true` from reading the code, so locally it does not block. |

**Note on the default of the pickle variable.** The installed MLflow version is **3.11.1**. The official documentation for that version describes the variable `MLFLOW_ALLOW_PICKLE_DESERIALIZATION` as: "Specifies whether to allow unsafe pickle deserialization for loading model". It does not clearly state the default value: the `true` value comes from reading the code, not from the documentation.

### 14.4 Links with the previous sections

- `hotel_booking_pyfunc` is registered in Unity Catalog like `hotel_booking_basic` (section 13.3), so it too will appear both in *Models* and in *Functions* (section 13.4): it is the same object seen from two sections.
- The `latest-model` alias is the one that, in the check of section 13.4, was still empty (`aliases={}`); in the wrapper it is set inside `log_register_model`.

## 15. `chapter3_4.model_evaluation`: comparing the new model with the registered one

Purpose: decide with an automatic criterion whether a newly trained model (**challenger**) should replace the registered one (**champion**).

### 15.1 Local execution

Same procedure as sections 12 and 13.1: a local `_paola` copy, excluded from git and from sync.

**Where:** PowerShell, from the `<repo>` folder.

```powershell
cd .\mlops\notebooks\
Copy-Item chapter3_4.model_evaluation.py chapter3_4.model_evaluation_paola.py
```

**Where:** VS Code, in the `_paola` copy. The creation of `SparkSession` is replaced with:

```python
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.serverless().getOrCreate()
```

### 15.2 Summary (from Claude Code, with the evidence from the execution)

| Step | What happened |
|---|---|
| 1. Data | `save_to_catalog` added 1000 synthetic rows to `hotel_booking`. Delta history: v3 = `WRITE` with 1000 rows, v4 = `SET TBLPROPERTIES`, v2 = previous state. The new month is January 2019, with bookings up to 31/01/2019. |
| 2. Split | The default takes the maximum date from the table: train = 2018 arrivals, test = January 2019. The test set has **2717 rows** (`example_count`). |
| 3. Training and logging | `log_model` created a run `lightgbm-training-...` with model, dataset and metrics. The cell was executed twice: one run was deleted and then restored. |
| 4. Evaluation of the old model | Cell 5 created the run `brawny-tern-114`, with a random name because `evaluate` is called outside an active run. It is the run `metrics_old` comes from. |
| 5. Decision | New 30.490 versus old 30.309: the `<` condition is false, so `register_model` is not called. |

**Result**

| Model | RMSE on January 2019 |
|---|---|
| New | 30.490 |
| Previous (`@latest-model`) | 30.309 |

The old one won. The difference is about 0.18 and no new version was registered.

Metrics of the old model on January 2019 (run `brawny-tern-114`):

| Metric | Value |
|---|---|
| MAE | 22.75 |
| R² | 0.096 |
| Target mean | 104.39 |

The `mean_absolute_percentage_error` has an anomalous value (about 7.5e14) and is not usable. One possible cause, **an unverified hypothesis**: target values close to zero in the test set.

### 15.3 What the chapter teaches

- **Fair comparison:** the two models are compared on the **same** `X_test`. In the Models tab the old one shows 26.436, the metric recorded in chapter 3.3, while today it has 30.309 on January 2019. An RMSE is only meaningful relative to the test set it is computed on.
- **Traceability:** every run saves params, the query with `VERSION AS OF`, dataset, model and metrics. In MLflow 3 logged models also appear in the **Models** tab.
- **Automatic gate:** `register_model` and the `latest-model` alias change only if the challenger wins on a chosen metric. The notebook uses RMSE.
- **Repetition:** every execution of `log_model` or `evaluate` creates a new run, so re-running a cell leaves extra runs. Re-running cell 1 instead adds another month to the table.

### 15.4 Effect on the `hotel_booking` table (to keep in mind)

After `save_to_catalog` the table contains 1000 more rows (January 2019). The previous version remains available through Delta time travel (`VERSION AS OF 2`).

**To check before re-running other notebooks:** if `data_loader.split()` in the previous notebooks (3.2 and 3.3) also uses the default "maximum date of the table", after this write the test would no longer be November 2018 but January 2019, and the metrics would no longer be comparable with the registered ones. This also applies to the second pass in the workspace.
