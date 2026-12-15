# Chapter 4 - Model serving: architectures and implementation (notebooks 4.1, 4.1a, 4.2, 4.3)

Procedure followed by Paola Ghione with the support of Claude on 8, 9 and 11 December 2026, on Databricks Free Edition, **running the notebooks in the workspace**, for the book "MLOps with Databricks: Machine Learning and GenAI Applications End to End" by Maria Vechtomova. It continues chapter 3 (MLflow experiment tracking).

**Placeholders:** `<repo>`, `<email>`, `<host-workspace>`. No real usage policy id, host, e-mail or token appears in this document.

**What this part covers:** the serving architectures, `chapter4_1.model_serving` (endpoint for the pyfunc wrapper), `chapter4_1a.ab_testing_demo` (A/B testing), `chapter4_2.feature_serving` (batch predictions and feature serving, section 10), `chapter4_3.model_serving_feature_lookup` (feature lookup, section 11) and the book's closing comparison table (section 12). Section 14 (notebook 4.4, service principal and OAuth, with screenshots) is in the separate file `chapter4_4_service_principal_oauth.md`.

---

## 1. The serving architectures in the book

| Architecture | Idea |
|---|---|
| **All features in the payload** | the caller sends all the features; the prediction is computed at request time |
| **Pre-computed batch predictions** | predictions are computed beforehand and read from a table |
| **Model serving with feature lookup** | the endpoint retrieves the features itself (batch or streaming) from a feature store |

Notebooks 4.1 and 4.1a use the first one. The other two are in notebooks 4.2 and 4.3.

## 2. Payload format and authentication

- Two formats for the data: `dataframe_records` (list of dictionaries) and `dataframe_split` (columns + data). The documentation prefers `split`, because `records` does not guarantee column order.
- Column names and types must match the model **signature**. The names are those of the real dataset (`number_of_adults`, `type_of_meal`, ...), not example names.
- **Authentication:** the book creates a short-lived PAT, `w.tokens.create(lifetime_seconds=1200)`. The documentation calls PATs *legacy*: in production a service principal with OAuth is used (notebook 4.4, section 14).

## 3. Prerequisite: re-run 3.3 and 3.4 in the workspace

### 3.1 Why

The first endpoint deployment failed while loading the model:

```
OSError: No such file or directory: '/model/artifacts\.'
```

**Cause (verified in the MLflow 3.11.1 code, `mlflow/pyfunc/model.py`, around line 1155):** a pyfunc logged with `artifacts=` from **Windows** stores the path with `os.path.join`, so with the `\` separator (`artifacts\.`). Serving runs on Linux and cannot find it. `hotel_booking_pyfunc` version 1 had been registered from the local run of 3.3.

**Rule to remember:** pyfunc models with `artifacts` meant for serving are registered from Linux (workspace or CI), never from Windows.

### 3.2 Order and state after the re-run

3.3 before 3.4 (3.4 uses the `latest-model` alias created by 3.3).

| Object | Version | Origin |
|---|---|---|
| `hotel_booking_basic` | 3 | 3.3 in the workspace |
| `hotel_booking_basic` | 4 | 3.4 in the workspace: the challenger beat the version 3 model (lower RMSE), so it was registered and took `latest-model` |
| `hotel_booking_pyfunc` | 2 | wrapper of 3.3, registered from the workspace; **it is the version served by `hotel-booking-pyfunc`** |

- The wrapper holds a **copy** of the model files at logging time, not a live link to `hotel_booking_basic@latest-model`: version 4 of `basic` does not reach the endpoint until a new version of the wrapper is registered.
- Every run of 3.4 adds 1,000 synthetic rows for the month after the table's maximum date: run it **only once**. The 3.3 test set is the last month present, so the metrics are not comparable with the local run (chapter 3). The repeated rows found in 4.2 (section 10.3) are the result of several runs of 3.4.
- An MLflow run opened with `start_run()` without `with` stays *Running* in the UI until `mlflow.end_run()` is called: it is not a training that is still running. In production code, use `with mlflow.start_run(...)`, which also closes on error.

## 4. `chapter4_1.model_serving`: endpoint for the pyfunc wrapper

### 4.1 Cells (in the workspace, one at a time)

| # | What it does |
|---|---|
| 1 | reads `ProjectConfig`, `model_name = "hotel_booking_pyfunc"`, the version with alias `latest-model` |
| 2 | `served_entities`: `ServedEntityInput` with `scale_to_zero_enabled=True`, `workload_size="Small"` |
| 3 | imports AI Gateway and defines the configuration with **inference table** + usage tracking |
| 4 | creation: if the endpoint `hotel-booking-pyfunc` does not exist, `serving_endpoints.create(...)`; otherwise `update_config` |
| 5 | sends requests: PAT, `POST .../invocations` with `dataframe_records`, then with `dataframe_split` |
| 6 | `mlflow.models.predict` and `validate_serving_input` with the payload |

Creation **does not block**: do not use "Run all"; check the state separately. Before deploying, run the payload validation (cell 6): it costs a few seconds, while a failed deployment costs tens of minutes.

### 4.2 Adaptation to Free Edition: no inference table

Cell 3 causes, at creation:

```
NotFound: Inference table is not currently supported for this endpoint type in this workspace.
```

**Verified twice:** at creation (8 December) and after re-running 3.3 and 3.4 from the workspace, with `put_ai_gateway` on an endpoint that was already ready (9 December): same error. It depends on the Free Edition workspace and the endpoint type, not on how the model is registered. The endpoint was not modified by the rejection.

**Solution:** an extra cell, after cell 3, that redefines the configuration without the inference table (the commented block stays commented). Usage tracking and `scale_to_zero` are accepted.

```python
ai_gateway_cfg = AiGatewayConfig(
    usage_tracking_config=AiGatewayUsageTrackingConfig(enabled=True),
)
```

### 4.3 Endpoint state

Verified in the SDK 0.102.0 code:

| Field | Values |
|---|---|
| `state.ready` | `READY`, `NOT_READY` |
| `state.config_update` | `NOT_UPDATING`, `IN_PROGRESS`, `UPDATE_FAILED`, `UPDATE_CANCELED` |
| deployment state (served entity) | `DEPLOYMENT_CREATING`, `DEPLOYMENT_READY`, `DEPLOYMENT_FAILED`, `DEPLOYMENT_ABORTED`, `DEPLOYMENT_RECOVERING` |

State cell (can be re-run):

```python
ep = w.serving_endpoints.get(name=endpoint_name)
print("ready:        ", ep.state.ready.value)
print("config_update:", ep.state.config_update.value)
current = ep.pending_config or ep.config
for e in current.served_entities:
    if e.state:
        print(e.name, e.state.deployment.value, "-", e.state.deployment_state_message)
```

Do not print `ep` in full: it contains the usage policy id and the creator's e-mail.

- Ready when: `READY`, `NOT_UPDATING` and `DEPLOYMENT_READY`. While it is `IN_PROGRESS` no other updates are accepted.
- `create_and_wait` waits for `NOT_UPDATING` (20 minutes by default); the documentation mentions about 10 minutes or more, with waits of up to 30 minutes after the container build for CPU.
- **Observed times:** first endpoint about 20-25 minutes; second (A/B) about 7 minutes. The reason for the difference is not verified.
- To follow progress: the endpoint's **Deployments** tab (the documentation calls it *Events*), then **Logs** (service logs) and build logs. In the first deployment the build succeeded; the error appeared when loading the model (section 3.1).

### 4.4 Outcome

`hotel-booking-pyfunc` reached `READY` / `NOT_UPDATING` / `DEPLOYMENT_READY` with `hotel_booking_pyfunc` version 2, which confirms the cause of the error. The request cells were reported as run; the outcome of the calls is not recorded in this document.

## 5. Serverless session and endpoint lifetime

| What | If you close the notebook or the workspace |
|---|---|
| **Serverless session** (variables, classes, `w`, `cfg`) | ends after a period of inactivity; all session content is lost |
| **Endpoint** | does not depend on the session: it stays until you delete it; with `scale_to_zero` it shuts down without requests and restarts at the first call, which is slower |

- The session inactivity timeout is **not documented**: community reports suggest about 60 minutes and no control for the administrator (**unofficial source**). In 4.2 the session was lost after about 20-30 minutes of inactivity (section 10.3).
- On reopening, the **Reconnect** banner may appear, which restores the Python and Spark state (a feature described by Databricks in the blog on *Serverless Snapshot Restoration*). If it does not appear, re-run from the first cell.
- To end the session by hand, use the compute selector **inside the notebook** (not the Compute page). The exact name of the item (*Terminate* or *Disconnect*) **was not verified** in the interface.
- At the end of the study, delete the endpoints (**Serving > ⋮ > Delete**); they are recreated with the creation cell. Whether this saves quota in Free Edition is not verified.

## 6. Free Edition: what works and what does not

From the documentation page on Free Edition limitations (`getting-started/free-edition-limitations`):

- serverless compute only;
- there is a limit on the number of active serving endpoints (the number is not stated);
- no GPU endpoints, no provisioned throughput, no custom models on GPU or batch inference;
- (legacy) online tables not supported; one Lakebase project per account, with compute that scales to zero;
- no access to the account console or account-level APIs; sign-in only with e-mail OTP, Google or Microsoft, with no SSO or SCIM;
- outbound internet access limited to trusted domains;
- exceeding the quota stops compute for the rest of the day.

**Service principals** are not mentioned on that page; in our workspace they work (section 14).

**Verified in our workspace:**

| What | Result |
|---|---|
| Custom endpoint on CPU (pyfunc model, `Small`) | **yes** |
| `scale_to_zero` and usage tracking | **yes** |
| Two endpoints active together (`hotel-booking-pyfunc` and `hotel-booking-ab-test`) | **yes** (the exact limit stays unknown) |
| **Inference table** | **no** (`NotFound`, section 4.2) |
| `mlflow.pyfunc.spark_udf` on serverless | **yes** (section 10.2) |
| Feature table with `create_table` and primary key | **yes**, with unique keys (section 10.3) |
| Online store (`create_online_store`) and `publish_table` | **yes**: store `AVAILABLE`, publishing without errors (although legacy online tables are not supported) |
| Creating the feature serving endpoint | **failed**: `TimeoutError` after 5 minutes, endpoint not created, cause not verified (section 10.3) |
| Python functions in Unity Catalog (`CREATE FUNCTION ... LANGUAGE PYTHON`) | **yes** (section 11) |
| `create_training_set` with `FeatureLookup` and `FeatureFunction`, `fe.log_model` | **yes** (section 11) |
| Model registered with feature lookup, served from an endpoint | **not run**, by choice (section 11.5) |
| Create a service principal (Settings > Identity and access, as workspace admin) | **yes** (section 14) |
| Generate an OAuth secret for the service principal | **yes**, scope required (section 14) |
| Get an OAuth token from the terminal with the secret | **yes**, with scope `model-serving-inference` (section 14) |
| Call an endpoint with the token; CAN QUERY for the service principal | **not tried** (section 14) |

**Consequences:** `serve_model` in `src/hotel_booking/models/serving.py` and `scripts/deploy_model.py` always enable the inference table, and they live in the wheel (they cannot be changed from the notebook). The notebook `chapter6_2.enable_monitor.py` reads the table `hotel_booking_monitoring_payload`, which will not exist: an alternative is needed in chapter 6 (for example, saving requests and responses ourselves in a table).

## 7. A/B testing: the book's concepts

A traffic split at endpoint level (`TrafficConfig` 50/50) assigns the model **per request**, independently: the same customer may see different models during the experiment.

**The book's rule:** randomise at the same level at which the experiment is analysed (randomisation unit = analysis unit).

| Level | When |
|---|---|
| **Customer** | most cases: conversion, retention and revenue are per-customer metrics |
| **Session** | the outcome is defined within a visit; also useful without a stable customer identifier |
| **Request** | only if requests are really independent (latency, throughput, batch evaluations) |

Practical test: which entity appears in the final metric? If the metric is per booking, assign per booking. To assign consistently at booking level, the decision moves **inside the model**: hash the identifier and map it to a bucket.

**Why a 50/50 routing:** (1) chance decides, so the groups are statistically similar and differences in outcome can be attributed to the model; (2) the business outcome is measured, not only the offline error; (3) the booking stays consistent; (4) the new model sees only part of the traffic. 50/50 is not mandatory, but the author's wrapper (`% 2`) is fixed.

## 8. `chapter4_1a.ab_testing_demo`: the code

### 8.1 Idea

One endpoint, one pyfunc wrapper that contains two models and decides for each request whether A or B answers, based on `booking_id`.

| Variant | Model |
|---|---|
| **A** | `hotel_booking_basic@latest-model` (config parameters: 200 trees, `learning_rate` 0.05, `max_depth` 3) |
| **B** | new model `hotel_booking_ab_b`: 1000 trees, `learning_rate` 0.01, `max_depth` 6 |

The registered wrapper is `hotel_booking_ab_test`. **A is not the model served by `hotel-booking-pyfunc`**: the two endpoints are independent.

### 8.2 Cells

| # | What it does | Effect |
|---|---|---|
| 1 | config and URI of model A | none |
| 2 | `split()` and training of B | in memory only (slow: 1000 trees) |
| 3 | `log_model` and `register_model` of B | run and model `hotel_booking_ab_b` in Unity Catalog |
| 4 | definition of `HotelBookingABTestWrapper` | the class only |
| 5 | `infer_signature` with `params`, `pyfunc.log_model` with `artifacts` `model-a` and `model-b`, `register_model` | run and model `hotel_booking_ab_test` |
| 6 | alias `latest-model` | alias in Unity Catalog |
| 7 | `load_model` and 4 local calls with different `booking_id` | local test of the routing |
| 8 | `validate_serving_input` with `params` | check before deployment |
| 9 | creation of the endpoint `hotel-booking-ab-test` | **creates an endpoint** (to be adapted, section 8.4) |
| 10 | 100 requests (one every 0.2 s) with PAT | **100 calls** |

### 8.3 From the book to the code

| Book concept | In the code |
|---|---|
| assignment from a stable identifier | `booking_id` from `params` |
| hash of the identifier | `hashlib.md5(booking_id.encode("UTF-8")).hexdigest()` |
| deterministic bucket | `int(hashed_id, 16) % 2`: odd answers A, even answers B |
| decision in the model, not in the endpoint | the routing is inside the wrapper's `predict()` |
| unit = booking | the id used is `Booking_ID` |

**What the code does not do:** no 50/50 `TrafficConfig` (the endpoint has a single `served_entity`, the wrapper); no customer or session level (the dataset only has `Booking_ID`); the 50/50 is statistical, not guaranteed.

**`params`:** `booking_id` is not a feature, so it cannot go in `dataframe_records`. It must go in `params` and the signature must declare it (`params={"booking_id": "none"}`); otherwise MLflow silently drops it and `predict` receives an empty id (all requests would go to the same variant). The wrapper's output (`{"Total price per night": [...], "model": ..., "booking_id": ...}`) arrives inside `{"predictions": ...}`: the envelope is added by Model Serving.

**Warning in cell 4:** `Type hint used in the model's predict function is not supported for MLflow's schema validation` (for `pd.DataFrame | np.ndarray`). It is not an error: validation relies on the signature passed in cell 5.

### 8.4 Adaptation to Free Edition

Cell 9 calls `serve_model`, which enables the inference table and would give `NotFound`. It was replaced by an equivalent cell, without the inference table and with usage tracking:

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.serving import (
    AiGatewayConfig,
    AiGatewayUsageTrackingConfig,
    EndpointCoreConfigInput,
    ServedEntityInput,
)

endpoint_name = "hotel-booking-ab-test"
w = WorkspaceClient()

w.serving_endpoints.create(
    name=endpoint_name,
    config=EndpointCoreConfigInput(
        name=endpoint_name,
        served_entities=[
            ServedEntityInput(
                entity_name=ab_model_name,
                entity_version=registered_model.version,
                scale_to_zero_enabled=True,
                workload_size="Small",
            )
        ],
    ),
    ai_gateway=AiGatewayConfig(
        usage_tracking_config=AiGatewayUsageTrackingConfig(enabled=True)
    ),
    budget_policy_id=cfg.usage_policy_id,
)
```

It does not wait for the deployment (the original waits at most 15 minutes, less than the 20-25 of the first endpoint): check the state with the cell in section 4.3. The cell output is a `Wait` object, not an error.

### 8.5 Resuming after the session is lost

If the serverless session ends after cells 3 and 5, **do not re-run** 2 and 3 (they retrain B and create a new version of `hotel_booking_ab_b`). A single cell that rebuilds only `cfg`, `tags`, `X_test` and the URIs of A and B is enough (`split()` only reads data), then cell 4 (class) and cell 5:

```python
import mlflow
from mlflow import MlflowClient
from pyspark.sql import SparkSession

from hotel_booking.config import ProjectConfig, Tags
from hotel_booking.data.data_loader import DataLoader
from hotel_booking.utils.common import set_mlflow_tracking_uri

set_mlflow_tracking_uri()
cfg = ProjectConfig.from_yaml(config_path="../project_config.yml")
tags = Tags(**{"git_sha": "1234567890abcd", "branch": "main"})

model_name_a = f"{cfg.catalog}.{cfg.schema}.hotel_booking_basic"
model_name_b = f"{cfg.catalog}.{cfg.schema}.hotel_booking_ab_b"
model_a_uri = f"models:/{model_name_a}@latest-model"
model_b_uri = f"models:/{model_name_b}@latest-model"

spark = SparkSession.builder.getOrCreate()
X_train, y_train, X_test, y_test = DataLoader(spark=spark, config=cfg).split()

client = MlflowClient()
print("A:", client.get_model_version_by_alias(model_name_a, "latest-model").version)
print("B:", client.get_model_version_by_alias(model_name_b, "latest-model").version)
```

In our case: A = `hotel_booking_basic` version 4, B = `hotel_booking_ab_b` version 1. If `ModuleNotFoundError: hotel_booking` appears, put the wheel back in the notebook **Dependencies**.

## 9. Results of the A/B exercise

100 requests with records sampled at random (with replacement) from the **whole** `hotel_booking` table, so including rows used in training, in the test set and synthetic rows (`sdv-id-...`, 7 in the sample).

| Measure | Value |
|---|---|
| Variant A | 44 |
| Variant B | 56 |
| Distinct `booking_id` | 100 (no repeated id) |
| Deviation from 50/50 | consistent with chance (two-sided binomial test, p ≈ 0.27; our own calculation) |

**Stability of the assignment:** re-sending the same 100 requests (same `booking_id`) and comparing row by row with the first run, **the variant is identical 100 times out of 100**, and so are the prices. It shows that the same booking is always served by the same model. It is not a comparison between A and B.

To get the results in a DataFrame (with the answer in `response.json()`, not `response.text`, which only holds the last response), collect `booking_id`, `model` and `price` in a loop and build a `pd.DataFrame`; with the same `sampled_records` the same variants come back.

**Anomaly:** for `INN08102` (variant B) the price is 1.33, against a range of about 65-208 for the others; identical in the two runs. The cause is **not verified** (probably that record's data, not the routing).

### What this exercise does not show

| What it might look like | What it is |
|---|---|
| "A is the model of `hotel-booking-pyfunc`" | No: A is `hotel_booking_basic` v4, the two endpoints are separate and the wrapper holds copies |
| "We compared A and B" | No: each request gets **one** prediction, from A **or** from B; the real price is not used |
| "The mean of A (117.4) and of B (109.7) tells which is better" | No: they are means over different bookings |
| "The 100 records are new data" | No: the sample may contain training data |

**What a real test would need:** (1) store for each request which variant answered (in a real case, in a table; here there is no inference table) and (2) link the real outcome (booking, revenue) to the `booking_id` and compare the groups. The `client_request_id` sent in cell 10 serves the chapter 6 linkage, but without an inference table it is not recorded anywhere. An offline comparison would predict with both models on the same records and compare with the real price.

Why test two models of the same algorithm with different hyperparameters: the hyperparameters only serve to have two different variants. The value of an A/B test is in measuring the effect in production, with business metrics, which offline RMSE does not show. Here the **mechanism** is demonstrated, not which model wins.

## 10. `chapter4_2.feature_serving`: batch predictions and feature serving

### 10.1 Idea

Second architecture: predictions are computed **beforehand**, in batch, and served by key.

1. `mlflow.pyfunc.spark_udf` applies `hotel_booking_basic@latest-model` to the `hotel_booking` table and produces `Predicted_BookingPrice` for each `Booking_ID`.
2. The predictions become a **feature table** (`hotel_booking_price_preds`, primary key `Booking_ID`).
3. A **feature spec** (`return_hotel_booking_prices`, a function in Unity Catalog) says which features to read.
4. The table is published to an **online store** (Lakebase, `hotel-booking-price-preds`) and a feature serving endpoint answers with a key lookup: the model does not run.

Do not run the notebook with "Run all": the cells that create the store and the endpoint would be run again.

### 10.2 `mlflow.pyfunc.spark_udf`

Verified in the MLflow 3.11.1 code: `spark_udf` returns a wrapper of a `pandas_udf` (with a `.metadata` attribute). The model is downloaded at creation and applied **lazily**, on the workers, when Spark runs the query. The default `env_manager` is `local`: conda is not allowed on serverless, and the warning shown is not a problem. On serverless it works (observed: about 30 seconds for the batch prediction).

### 10.3 Problems met

| Error | Cause | Solution |
|---|---|---|
| `NameError: name 'cfg' is not defined` (several times) | the serverless session lost its state after about 20-30 minutes of inactivity (undocumented timeout). It did not depend on `project_config.yml`, which was readable | re-run cell 1, or a resume cell that rebuilds `cfg`, `fe` and `feature_table_name` **without** re-running the table creation, already done |
| `ValueError: Non-unique rows detected in input dataframe for key combination ['Booking_ID']` | `create_table` requires unique keys: `hotel_booking` has 39,285 rows but 37,285 distinct IDs, because 1,000 synthetic IDs (`sdv-id-...`) appear 3 times, with different dates | deduplicate by `Booking_ID` in cell 1 (section 10.4) |
| `TimeoutError: Timed out after 0:05:00` when creating the endpoint `hotel-booking-feature-serving` | **not verified** | the endpoint was not created (the Serving page showed only the two existing ones); we did not go on |

**Origin of the duplicates** (deduced from the Delta history): version 0 with 36,285 rows, then three writes of 1,000 rows (one for each run of 3.4: one local and two from the workspace). `RESTORE` was not used, because it was not verified on catalog-managed tables.

### 10.4 Changes from the book

Cell 1 keeps a single row per `Booking_ID`, the most recent by `arrival_date`:

```python
w = Window.partitionBy("Booking_ID").orderBy(col("arrival_date").desc())
input_df = (
    spark.table(f"{cfg.catalog}.{cfg.schema}.hotel_booking")
    .withColumn("rn", row_number().over(w))
    .filter("rn = 1")
    .drop("rn")
)
```

The cells that create the store, publish and create the endpoint were rewritten to be self-contained: each with a `try/except` that prints the exception class and message, and without endless wait loops. The endpoint was created with `ServedEntityInput(entity_name=<feature spec>, scale_to_zero_enabled=True, workload_size="Small")`.

### 10.5 Results

| Check | Result |
|---|---|
| Input after deduplication | 37,285 rows, 37,285 distinct IDs |
| Feature table | 37,285 rows, unique key, 0 null values, Change Data Feed on |
| `Predicted_BookingPrice` | column of type `array<double>` with a single element |
| Range of values | from about -36.6 to about 249.0: **negative values**, so the model is not very accurate |
| `create_online_store` | accepted, store `AVAILABLE`, Lakebase project with the same name visible |
| `publish_table` | completed without errors |
| Feature serving endpoint | not created (timeout) |

### 10.6 Clean-up

`fe.delete_online_store(name="hotel-booking-price-preds")` also removed the Lakebase project (the project list came back empty): the account's single slot is free. The table `hotel_booking_price_preds_online` in the schema was **neither checked nor deleted**, by choice.

## 11. `chapter4_3.model_serving_feature_lookup`: feature lookup

### 11.1 Idea

Third architecture: the client sends `Booking_ID` and the raw columns; the endpoint reads `repeated` from the online store and computes `lead_time` and `arrival_month` with two Python functions in Unity Catalog. The model must be logged with `FeatureEngineeringClient.log_model`, which stores how to rebuild the features.

### 11.2 Cells run (in the workspace, one at a time)

| Step | What it does | Result |
|---|---|---|
| Loading data | config, `DataLoader.generate_queries()`, `train_set` (without `lead_time`, `arrival_month`, `repeated`, `P_C`, `P_not_C`, `booking_status`) and `test_set` | `train_set` 25,574 rows (25,282 distinct IDs), `test_set` 1,748 rows (1,666 distinct IDs) |
| UDF functions | `CREATE OR REPLACE FUNCTION` for `calculate_lead_time` and `get_arrival_month` (`LANGUAGE PYTHON`) in `mlops_dev.hotel_booking` | **yes**, output `DataFrame[]` (normal for DDL commands) |
| Checking the functions | list of the functions created | `SHOW USER FUNCTIONS IN <catalog>.<schema>` gave `CROSS_CATALOG_SCHEMA_REFERENCE_NOT_SUPPORTED`; with `USE CATALOG` first it did not work either (cause not clarified). A query on `<catalog>.information_schema.routines` works |
| Checking duplicates | counts on `hotel_booking`, `train_set`, `test_set` | 39,285 rows and 37,285 IDs in `hotel_booking`; `repeated` **never differs** between copies of the same ID |
| Feature table | `historical_booking_features` with non-null `Booking_ID`, primary key, CDF | **our change:** `SELECT DISTINCT Booking_ID, repeated`, to have unique keys: 37,285 rows and 37,285 distinct IDs |
| Training set | `fe.create_training_set` with one `FeatureLookup` (`repeated`) and two `FeatureFunction` | **yes** |
| Loading and split | `training_set.load_df().toPandas()`, `X_train`, `y_train`, `X_test`, `y_test` | **yes** (the join and the UDFs are computed here) |
| Training | `LightGBMModel.train` | **yes** |
| Logging the model | experiment `/Shared/hotel-booking-training-fe`, `fe.log_model` with the training set and the signature | **yes**, model `lightgbm-pipeline-model-fe` |
| Registration | model `hotel_booking_model_fe` with alias `latest-model` | run (output not reported here) |

The function list shows, besides the two UDFs, also the registered models (among the routines) and the 4.2 feature spec: that models appear there was not verified.

### 11.3 Run metrics

| Parameter | Value | Metric on the test set | Value |
|---|---|---|---|
| `learning_rate` | 0.05 | MAE | 21.81 |
| `max_depth` | 3 | RMSE | 29.45 |
| `n_estimators` | 200 | MSE | 867.5 |
| | | R² | **-0.037** |

R² is slightly negative: on the test set the model does a little worse than the mean. This is consistent with the negative prices in 4.2 (our comparison, not verified). For the chapter this is not a problem: the aim is to understand serving, not to have a good model.

Non-blocking warnings: column names missing in `predict`, integer columns in the signature, no `input_example`. The tags `branch: main` and `git_sha: 1234567890abcd` are placeholder values from the book. The run shows as **Running** because the notebook uses `mlflow.start_run` without `with`: it is closed with `mlflow.end_run()` (section 3.2).

### 11.4 Why `DISTINCT`

The 1,000 repeated IDs reach the feature table if the book's SELECT is copied. In Unity Catalog the primary key is informational only, so it is not verified whether the constraint accepts duplicates, or whether `create_training_set` would multiply rows. With `DISTINCT` the problem does not arise, and no information is lost because `repeated` is the same in all copies. The duplicate rows in `train_set` and `test_set` stay: they are different bookings (with different dates) of the same ID.

### 11.5 Cells not run

Publishing to the online store, creating the endpoint `hotel-booking-fe` and the call with `dataframe_split`. Reasons: (1) the store `hotel-booking-price-preds` had been deleted and the notebook looks it up by name, so it would have to be recreated; (2) it would be the third endpoint, with an undocumented limit; (3) in 4.2 the endpoint creation timed out; (4) the store would take the only Lakebase project again. In the notebook there is a markdown cell before the three cells that explains this.

The call's payload contains `Booking_ID` and the raw columns (with `arrival_date` and `date_of_reservation`), **not** `repeated`, `lead_time` and `arrival_month`: the first comes from the store, the others from the UDFs.

### 11.6 Clean-up

- The feature spec `return_hotel_booking_prices` (4.2) was deleted from Catalog.
- **Do not delete:** `calculate_lead_time` and `get_arrival_month`, which the model `hotel_booking_model_fe` needs to compute its features (our reasoning, not proven).
- The table `hotel_booking_price_preds_online` stays (section 10.6).

## 12. The three architectures compared (the book's closing table)

| Scenario | What the client sends | What the endpoint does | Response |
|---|---|---|---|
| **Model Serving (PyFunc)** | all the model's columns, including `lead_time` and `arrival_month` already computed | applies the model only | `predictions` with the output column name |
| **Feature Serving** | only `Booking_ID` | looks up the prediction already computed; the model does not run | `outputs` with `Booking_ID` and `Predicted_BookingPrice` |
| **Model Serving with feature lookup** | `Booking_ID` plus the raw columns | reads `repeated` from the online store, computes `lead_time` and `arrival_month` with the UDFs, applies the model | `predictions` with the list of values |

**Limit:** Feature Serving and Model Serving with lookup **do not return a prediction if the `Booking_ID` is missing from the feature table**. The book's remedies: (1) a `FeatureFunction` that replaces missing values with default values; (2) a custom PyFunc model that queries Lakebase directly, the system underneath the lookup.

The JSON printed in the book for the output of the third scenario (`{ "predictions": { [104.98] } }`) is not valid as it stands, probably because of the layout; not verified on a real endpoint.

**Serving limits listed by the book (end of chapter):** request schema, private networking, CPU with 4 GB of memory per worker (CPU_MEDIUM/LARGE), requests up to 16 MB (above 1 MB they do not enter inference tables), concurrency 4,096 per workspace and 1,024 per model, up to 300,000 QPS with route optimization. Not verified in our workspace.

## 13. Status

| Item | Status |
|---|---|
| 3.3 and 3.4 run in the workspace | done (`basic` v3 and v4, `pyfunc` v2) |
| 4.1: endpoint `hotel-booking-pyfunc` | created, `READY` (without inference table) |
| 4.1: request-sending cell | run (outcome not reported here) |
| 4.1a cells 1-8 | run (cell 5 after the session was resumed) |
| 4.1a endpoint `hotel-booking-ab-test` | created with the adapted cell, `Ready` |
| 4.1a cell 10 (100 requests) | run, 44 A and 56 B; second run with the same requests identical |
| 4.2 batch predictions, feature table, feature spec | run (with deduplication) |
| 4.2 online store | created, published and deleted |
| 4.2 feature serving endpoint and query | **not run** (timeout at creation) |
| 4.3 up to the model registration | run |
| 4.3 publishing, endpoint `hotel-booking-fe`, call | **not run**, by choice |
| 4.4 service principal, secret, token from the terminal | **done** (12 December); calling an endpoint with the token **not run**, by choice |
| 4.4 clean-up (service principal deleted, variables gone when the terminal was closed) | done |
| Feature spec `return_hotel_booking_prices` | deleted |
| Endpoints to delete at the end of the study | `hotel-booking-pyfunc` and `hotel-booking-ab-test` |

**Clean-up at the end of the study:** endpoints `hotel-booking-pyfunc` and `hotel-booking-ab-test`. Table `hotel_booking_price_preds_online`: left, to be decided.

Before running any serving cell, check online what is available and limited in Free Edition.

Section 14 (notebook 4.4: service principal, OAuth secret and token from the terminal, with screenshots) is in `chapter4_4_service_principal_oauth.md`.
