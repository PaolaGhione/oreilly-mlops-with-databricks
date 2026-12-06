# MLOps with Databricks: Machine Learning and GenAI Applications End to End
## Chapter 2 - Developing on Databricks: project setup

Book author: Maria Vechtomova.

**Procedure followed by Paola Ghione with the support of Claude** on 5 and 6 December 2026, on Windows, with Databricks Free Edition.

**Placeholders:** replace `<github-user>`, `<email>`, `<workspace-host>` (e.g. `https://xxxx.cloud.databricks.com`) and `<usage-policy-id>`. Real values are not written here, so the file can be shared.

**Project folder** (referred to below as `<repo>`):
`C:\LEARNING\DATABRICKS FREE EDITION\BOOKS\oreilly-mlops-with-databricks`

---

## 1. Fork the repository

**Where:** browser, on GitHub.

1. Open https://github.com/mvechtomova/oreilly-mlops-with-databricks
2. **Fork** > owner: your own account, same name, `main` branch only > **Create fork**

The fork lets you save your own changes. It is **public**: no tokens, `.env` files or company data.

## 2. Clone and link to the original

**Where:** PowerShell, in `C:\LEARNING\DATABRICKS FREE EDITION\BOOKS`

```powershell
git clone https://github.com/<github-user>/oreilly-mlops-with-databricks.git
cd oreilly-mlops-with-databricks
git remote add upstream https://github.com/mvechtomova/oreilly-mlops-with-databricks.git
git remote -v
```

`origin` is the fork, `upstream` is the author's repository.

## 3. Update uv (from 0.6.14 to 0.13.13)

**Where:** PowerShell, in `<repo>`

```powershell
uv --version
uv self update
```

**Error encountered:** `uvx.exe` was in use by another process (a MySQL MCP server).

```powershell
Get-CimInstance Win32_Process -Filter "Name='uvx.exe' OR Name='uv.exe'" | Select-Object ProcessId, Name, CommandLine | Format-List
```

Quit Claude Desktop (also from the icon next to the clock), then:

```powershell
Stop-Process -Name uvx, uv -Force -ErrorAction SilentlyContinue
uv self update
uv --version
```

## 4. Python environment

**Where:** PowerShell, in `<repo>\mlops`

```powershell
cd mlops
uv sync --extra dev
```

Creates `mlops\.venv` (`hotel-booking`, Python 3.12) with the dependencies listed in `pyproject.toml`.

## 5. Notebook: serverless environment version 4

**Where:** Databricks workspace, inside the notebook.

1. Attach the notebook: **General compute > Serverless > Start and attach** (not SQL Warehouse)
2. **Environment** panel > **Base environment** > **More** > **Standard v4** > **Apply**
3. Check in a cell:

```python
import os, sys
print(os.environ.get("DATABRICKS_RUNTIME_VERSION"))
print(sys.version)
```

Before: `client.6.6`. After: `client.4.10`, Python 3.12.3. The setting applies to the single notebook. There is no need to create new compute.

## 6. Databricks CLI and authentication

**Where:** PowerShell. Installation:

```powershell
winget install Databricks.DatabricksCLI
```

Version 1.30.0 was installed. **Close and reopen PowerShell**, then in `<repo>\mlops`:

```powershell
databricks auth login --host <workspace-host> --profile free-edition
databricks current-user me --profile free-edition
```

In the browser: **Authorize**. The host must not include `/browse?o=...`.

## 7. Test Databricks Connect

**Where:** PowerShell, in `<repo>\mlops`

```powershell
uv run python -c "from databricks.connect import DatabricksSession; spark = DatabricksSession.builder.profile('free-edition').serverless().getOrCreate(); spark.sql('SELECT current_user()').show()"
```

Result: your own email. The code starts on the PC and runs on serverless.

## 8. Default profile

**Where:** PowerShell.

Setting for the open window only, with a check:

```powershell
$env:DATABRICKS_CONFIG_PROFILE = "free-edition"
$env:DATABRICKS_CONFIG_PROFILE
```

**Preferred choice: permanent setting** for the Windows user, because this is a personal PC used only with Free Edition. There is no need to set the profile again in each session.

```powershell
[Environment]::SetEnvironmentVariable("DATABRICKS_CONFIG_PROFILE", "free-edition", "User")
```

To remove it (not run):

```powershell
[Environment]::SetEnvironmentVariable("DATABRICKS_CONFIG_PROFILE", $null, "User")
```

Check for other variables that could interfere:

```powershell
Get-ChildItem Env:DATABRICKS* | Select-Object Name
```

## 9. Catalog and schema

**Where:** Databricks workspace, **SQL Editor**.

```sql
CREATE CATALOG IF NOT EXISTS mlops_dev;
CREATE SCHEMA IF NOT EXISTS mlops_dev.hotel_booking;
```

## 10. Usage policy (cost tracking)

**Where:** Databricks workspace.

1. User name > **Settings** > **Compute** > *Serverless usage policies* > **Manage** > **Create**
2. Name `mlops-book`, workspace: your own, tag `project` = `mlops-with-databricks`
3. Copy the ID: this is `<usage-policy-id>`

## 11. Local configuration

**Where:** VS Code.

| File | Change |
|---|---|
| `mlops\project_config.yml` | `usage_policy_id: <usage-policy-id>` |
| `mlops\databricks.yml` | `default` of `usage_policy_id`: `<usage-policy-id>` |
| `mlops\databricks.yml` | `host` replaced with `<workspace-host>` (check in which targets: `dev`, `acc`, `prd`) |
| `mlops\databricks.yml` | `root_path` of the `dev` target (step 21) |

## 12. Keep local files out of commits

**Where:** terminal, in `<repo>`

```powershell
git update-index --skip-worktree mlops/project_config.yml
git update-index --skip-worktree mlops/databricks.yml
git ls-files -v mlops/databricks.yml mlops/project_config.yml
git status
git show origin/main:mlops/project_config.yml
```

`S` in front of the files: Git ignores the local changes. The last command shows the version stored on the fork.

To undo:

```powershell
git update-index --no-skip-worktree mlops/project_config.yml
git update-index --no-skip-worktree mlops/databricks.yml
```

## 13. Python interpreter in VS Code

**Where:** VS Code.

**Ctrl+Shift+P** > **Python: Select Interpreter** > `hotel-booking (3.12.8) .\mlops\.venv\Scripts\python.exe`

## 14. Pre-commit hook

**Where:** terminal, in `<repo>` (root folder, not `mlops`).

The configuration file is in `mlops\`, so it must be specified:

```powershell
uv run --project mlops pre-commit install --config mlops/.pre-commit-config.yaml
uv run --project mlops pre-commit run --all-files --config mlops/.pre-commit-config.yaml
git status
Get-Content .git\hooks\pre-commit
```

Result: all checks passed, working tree clean. The hook exists only in this clone.

To disable it (not run):

```powershell
uv run --project mlops pre-commit uninstall
```

## 15. Build the package and validate the bundle

**Where:** terminal, in `<repo>\mlops` (where `pyproject.toml` and `databricks.yml` are).

```powershell
databricks bundle validate
uv build
dir dist
databricks bundle validate
```

1. The first validation gave the warning `Pattern dist/* does not match any files`: the `dist` folder did not exist yet.
2. `uv build` created `dist\hotel_booking-0.1.0.tar.gz` and `dist\hotel_booking-0.1.0-py3-none-any.whl` (version taken from `version.txt`).
3. The second validation: `Validation OK!`, no warnings, `dev` target with your own host and user.

`validate` only checks the configuration and `uv build` works only on the PC: **no deploy was run**.

## 16. Test notebook in `.py` format

**Where:** VS Code. File `mlops\notebooks\chapter2_test_paola.py`:

```python
# Databricks notebook source
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.serverless().getOrCreate()

# COMMAND ----------

df = spark.read.table("samples.nyctaxi.trips")
df.show(5)
```

Terminal, in `<repo>\mlops\notebooks`:

```powershell
$env:DATABRICKS_CONFIG_PROFILE
uv run python chapter2_test_paola.py
```

Result: five rows of the table, read through serverless.

- `.profile(...)` is not needed because the default profile is `free-edition` (step 8).
- `.serverless()` is equivalent to `.serverless(True)`.

## 17. Test notebook in `.ipynb` format

**Where:** VS Code terminal, with `(hotel-booking)` active.

```powershell
cd mlops
uv pip install notebook ipywidgets
uv pip list | findstr "ipykernel notebook ipywidgets"
```

Installed: `ipykernel` 6.31.0, `ipywidgets` 8.1.9, `notebook` 7.6.6. They do not modify `pyproject.toml`; a new `uv sync` removes them.

In `mlops\notebooks` create `chapter2_test_paola.ipynb`, **Select Kernel > Python Environments > hotel-booking**, and run two cells:

```python
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.serverless().getOrCreate()
```

```python
df = spark.read.table("samples.nyctaxi.trips")
display(df.limit(5).toPandas())
```

`toPandas()` loads the data into the PC's memory: limit the rows first.

## 18. Exclude test files from Git

**Where:** terminal, in `<repo>`

```powershell
Add-Content .git\info\exclude "mlops/notebooks/*_paola.*"
git status
```

Result: `working tree clean`. The Databricks CLI also reads `.git/info/exclude` (checked in the 1.30.0 code), so these files are not synced to the workspace (confirmed by the `bundle sync --dry-run` list, step 23).

## 19. Installed packages and PySpark

**Where:** PowerShell, in `<repo>\mlops`

```powershell
uv pip list | findstr "databricks pyspark"
```

`databricks-connect` 17.3.17, installed by `uv sync --extra dev`. `pyspark` does not appear in the list.

**Where:** Git Bash, in `<repo>/mlops`

```bash
ls -la .venv/Lib/site-packages | grep pyspark
```

The `pyspark/` folder is there: PySpark is included in Databricks Connect. **Do not install `pyspark` separately.**

## 20. Databricks extension for VS Code

**Where:** VS Code.

1. **Extensions** > search `databricks` > install **Databricks** (publisher Databricks, verified). It is not required to run code with Databricks Connect.
2. Connect with the `free-edition` profile.
3. **Project** panel > **Choose a project** > **`mlops`** (the extension lets you pick a subfolder, without reopening VS Code on `mlops`).

Not used for now: **Set up Python environment** (modifies `pyproject.toml`), **Install AI tools**, **Start synchronization**.

## 21. Bundle folder in the workspace

With the project's default settings, `dev` ended up in `.bundle/dev/oreilly-mlops-with-databricks`.

**Where:** PowerShell, in `<repo>\mlops`

```powershell
Select-String -Path databricks.yml -Pattern "root_path"
```

In `databricks.yml` **only the line of the `dev` target** was changed (line 42):

```yaml
      root_path: "/Workspace/Users/${workspace.current_user.userName}/Courses_on_Books/${bundle.name}/mlops"
```

```powershell
databricks bundle validate
```

Result: `Validation OK!`, Path `/Workspace/Users/<email>/Courses_on_Books/oreilly-mlops-with-databricks/mlops`.

- `mlops/files` appeared in the workspace, still empty at that point: this is where the code goes with sync or deploy. Do not edit files there, they get overwritten.
- The old folder in `.bundle/dev` was deleted from the workspace.
- `acc` and `prd` stay in `/Shared/.bundle`.
- The change stays only on the PC thanks to `skip-worktree` (step 12).

## 22. Test of `SparkSession` with the extension

**Where:** VS Code, file `mlops\notebooks\demo_paola.py`, **Run Cell**, `dev` target, Serverless compute.

```python
# Databricks notebook source
from pyspark.sql import SparkSession

spark = SparkSession.builder.getOrCreate()
```

Result: `RuntimeError: Only remote Spark sessions using Databricks Connect are supported`, unlike what the book describes.

### Why `SparkSession` does not work

1. In Databricks Connect, PySpark's `SparkSession.builder.getOrCreate()` needs the Spark Connect address, for example in the `SPARK_REMOTE` variable. Without it, it raises `RuntimeError`.
2. In the current extension code, `SPARK_REMOTE` is set only with **a classic cluster** and **token (PAT) authentication**.
3. Here we use **serverless** and an **OAuth profile** (Free Edition has no classic clusters), so the variable is not set.
4. `DatabricksSession` instead reads the Databricks configuration (`free-edition` profile) and with `.serverless()` connects to the compute.

Inside the workspace `SparkSession` works, because Databricks already provides the session (step 24).

**Solution, run successfully** (five rows of the taxi table):

```python
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.serverless().getOrCreate()
```

*Result: the first five rows of the taxi table are printed in the interactive window.*

## 23. Upload the files to the workspace with `bundle sync`

**Where:** PowerShell, in `<repo>\mlops` (the wheel in `dist` is the one from step 15).

```powershell
databricks bundle sync --dry-run
databricks bundle sync
```

- `--dry-run` **uploads nothing**, even though it prints `Uploaded ...` and `Initial Sync Complete`.
- The second command uploads the files to `/Workspace/Users/<email>/Courses_on_Books/oreilly-mlops-with-databricks/mlops/files`: `notebooks`, `src`, `data`, `dist`, configuration files and the other project folders.
- `databricks.yml` and `project_config.yml` are uploaded with the local values, into your own workspace.
- `sync` only uploads files: it creates no jobs or other resources.
- After a change on the PC, run it again. If the code in `src` changes, run `uv build` first. Do not edit the files in `files` from the workspace.

**Why not `databricks bundle deploy`:** the resources in `resources\` include a SQL warehouse, an alert addressed to the author's email, several jobs and an Azure cluster for monitoring, which is not available on Free Edition.

## 24. Run the preprocessing notebook in the workspace

**Where:** workspace, `mlops/files/notebooks/chapter2_preprocess_data`.

1. Attach: **General compute > Serverless**, budget policy `mlops-book` > **Start and attach**
2. **Environment** panel:
   - **Base environment** > **More** > **Standard v4** (must be set for each notebook)
   - **Dependencies**, **Added** tab, first field:
     ```
     /Workspace/Users/<email>/Courses_on_Books/oreilly-mlops-with-databricks/mlops/files/dist/hotel_booking-0.1.0-py3-none-any.whl
     ```
   - **Usage policy**: `mlops-book`
3. **Apply**, wait for the installation (about 3 minutes), then **Run all**

The script does not need changes: inside Databricks `SparkSession.builder.getOrCreate()` is the correct call.

**Error encountered:** `ModuleNotFoundError: No module named 'hotel_booking'`. The **Dependencies** fields were empty: the wheel uploaded to the workspace must also be added to the environment.

**Warning after installation (not an error):** *Core Python package version(s) changed*. The wheel upgrades v4 libraries, including `numpy` 2.1.3 → 2.4.0, `pandas` 2.2.3 → 2.3.0, `pyarrow` 19.0.1 → 22.0.0, `databricks-sdk` 0.49.0 → 0.102.0. If problems arise: remove the wheel from Dependencies and **Apply**.

## 25. Check the table

**Where:** SQL Editor.

```sql
SELECT COUNT(*), MIN(arrival_date), MAX(arrival_date)
FROM mlops_dev.hotel_booking.hotel_booking;
```

Result: **36,285 rows**, arrival dates from 2016-05-13 to 2020-01-08.

```sql
SHOW TBLPROPERTIES mlops_dev.hotel_booking.hotel_booking;
```

Result: `delta.enableChangeDataFeed = true`. Also present: `clusterByAuto = true`, `delta.enableDeletionVectors`, `delta.enableRowTracking`, `delta.feature.catalogManaged`, `zstd` compression.

---

## Bundle commands (reference)

**Where:** PowerShell, in `<repo>\mlops`. `-t` selects the target; without it, `dev` is used (default).

```powershell
databricks bundle validate -t dev
databricks bundle deploy -t dev
databricks bundle run <resource-key> -t dev
databricks bundle destroy -t dev
```

| Command | What it does | Used |
|---|---|---|
| `validate` | Checks the configuration, changes nothing | **Yes** (steps 15 and 21) |
| `deploy` | Builds the wheel, uploads the files and creates or updates the resources | No: the resources must first be adapted to Free Edition |
| `run` | Runs an already deployed job or pipeline, for example `test-chapter2-preprocess-data` | No: requires `deploy` |
| `destroy` | Deletes the deployed resources and the bundle folder in the workspace | No |

**Be careful with `destroy`:** it deletes everything under `root_path`, which is now `Courses_on_Books/oreilly-mlops-with-databricks/mlops`. Do not save your own work there.

In addition to these four, `databricks bundle sync` was used (step 23), which only uploads files.

---

## To do

- **Bundle deploy (not run):** the resources must first be adapted to Free Edition. The book warns that combining sync and `bundle deploy` can corrupt the bundle state: to be assessed before deploying.

## Points to watch later

- **Chapter 5:** the monitoring job (`resources\ml_monitoring.yml`) uses a classic Azure cluster, not available on Free Edition. In `resources\alert.yml` replace the author's email.
- **Repository skills** (`.claude\skills`): do not use `fix-deps` (upgrades all dependencies); use `ship` and `run-notebook` only deliberately.
- **`CLAUDE.md`** asks Claude Code to write the user's preferences into the file.
