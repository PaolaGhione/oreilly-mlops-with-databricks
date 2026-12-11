# Chapter 4.4 - Calling Databricks endpoints with a service principal (OAuth M2M) on Free Edition

Procedure followed by Paola Ghione with the support of Claude on 11-12 December 2026, on Databricks Free Edition, for the book "MLOps with Databricks: Machine Learning and GenAI Applications End to End" by Maria Vechtomova (notebook `chapter4_4.use_spn_to_call_endpoints`).

**Placeholders:** `<host>`, `<application-id>`, `<secret>`. No real host, e-mail, ID or secret appears in this document, and the screenshots have had personal data removed.

## 1. What the book does

- A personal access token (PAT) grants the holder all the permissions of the user who created it, and the documentation calls PATs *legacy*. A **service principal** is a machine identity with no permissions by default: you grant it only what it needs, for example permission to query one serving endpoint.
- The notebook asks Databricks for an **OAuth access token** (valid one hour) with the client-credentials flow: a `POST` to `https://<host>/oidc/v1/token` with the client ID and secret as basic authentication, `grant_type=client_credentials` and a `scope`.
- The notebook **only obtains the token**. It does not call an endpoint.
- The book reads the host from `DATABRICKS_HOST`; the notebook we ran reads it from `DBR_HOST`. Use the name that is in your copy of the notebook.

## 2. Is it possible on Free Edition?

- The Free Edition limitations page does not mention service principals. It says there is no access to the account console or account-level APIs, and that sign-in is limited to e-mail OTP, Google and Microsoft, with no SSO or SCIM.
- The general documentation says workspace admins can add service principals from the workspace admin settings and create an OAuth secret for them.
- In our workspace the user belongs to the `admins` group (seen under Settings > User > Profile).

| Step | Result in our workspace |
|---|---|
| Add a service principal (Settings) | **Works** |
| Generate an OAuth secret | **Works** (a scope must be chosen) |
| Request a token with the secret | **Works**, with the scope `model-serving-inference` |
| Grant CAN QUERY on an endpoint and query it with the token | **Not tested** |

## 3. Step 1 - Create the service principal (workspace UI)

1. Click your user name at the top right, choose **Settings**, then under **Workspace admin** choose **Identity and access**.
2. Open **Service principals** (button **Manage**). The page lists the existing ones; ours showed "0 total" and the button **Add service principal**.
3. In the dialog the only option was **Add new service principal to account and workspace**, because no service principal existed yet. Free Edition has no account console, but the creation starts from the workspace.
4. Enter a recognisable name without personal data (we used `sp-hotel-booking-serving`). Entitlements were Consumer access, Databricks SQL access and Workspace access **On**, and **Admin access Off**. Keep **Admin access Off**: the service principal must only be able to query an endpoint. We kept the other three at their defaults; which of them are really needed to query an endpoint is not verified.
5. Click **Add service principal**. The details page opens: **Application Id** (this is the OAuth client ID, hidden in the screenshot), group `users`, status Active, and the tabs Configurations, Permissions, Secrets and Git integration.

![Settings menu: Workspace admin > Identity and access.](images/chapter4_4/01_settings_menu.png)
*Settings menu: Workspace admin > Identity and access.*

![The Service principals page, with the Add service principal button.](images/chapter4_4/02_service_principals_list.png)
*The Service principals page, with the Add service principal button.*

![The dialog offers to add a new service principal to the account and workspace.](images/chapter4_4/03_add_service_principal_dialog.png)
*The dialog offers to add a new service principal to the account and workspace.*

![Name and entitlements. Admin access stays off.](images/chapter4_4/04_name_and_entitlements.png)
*Name and entitlements. Admin access stays off.*

![Service principal details (the Application Id is hidden).](images/chapter4_4/05_service_principal_details.png)
*Service principal details (the Application Id is hidden).*

> **Note:** The **Permissions** tab on this page is about who can manage or use this service principal. It is not the permission to query an endpoint, which is set on the endpoint page.

## 4. Step 2 - Generate the OAuth secret

1. On the service principal page open the **Secrets** tab and click the button to generate a secret. The dialog **Generate OAuth secret** appears.
2. **Lifetime (days):** between 1 and 730. For an exercise we used **1**, so a forgotten secret expires on its own.
3. **Scope:** in our workspace the dialog requires at least one scope (**BI Tools** or **Other APIs** > **Add scope**). The list is long; type in the search box to filter it.
4. We chose **`model-serving-inference`** ("Query model serving endpoints for real-time inference"). We did not choose `all-apis` (the dialog itself says it is not recommended), `model-serving` (broader: all operations on endpoints) or `access-management` (marked High privilege: users, service principals, groups).
5. Next to the scope there is an access level, **Read** (default) or **Full access**. We chose **Full access**: querying an endpoint is a `POST`, and this scope only covers inference queries, so it grants nothing else. Whether **Read** would be enough is **not verified**; if a level is not enough, generate another secret.
6. Click **Generate** and copy the secret. **It is shown only once.** Never paste it in a chat, a file or a screenshot. If you lose it, generate another one.

![The Generate OAuth secret dialog: lifetime and scope.](images/chapter4_4/06_generate_secret_dialog.png)
*The Generate OAuth secret dialog: lifetime and scope.*

![The scope list starts with access-management (High privilege). Do not pick it.](images/chapter4_4/08_scope_list.png)
*The scope list starts with access-management (High privilege). Do not pick it.*

![Searching "end" shows model-serving, model-serving-inference and all-apis.](images/chapter4_4/07_scope_search_model_serving.png)
*Searching "end" shows model-serving, model-serving-inference and all-apis.*

![Lifetime 1 day, scope model-serving-inference, access level Read or Full access.](images/chapter4_4/09_secret_scope_and_lifetime.png)
*Lifetime 1 day, scope model-serving-inference, access level Read or Full access.*

From the documentation: an access token obtained from a scoped secret cannot exceed the secret's scopes, and Databricks recommends binding each secret only to the scopes its integration needs. A service principal can have up to five secrets, each valid up to two years, and a secret not used for 90 days is deleted automatically. A secret created without scopes keeps `all-apis` access; our dialog did not allow that.

## 5. Step 3 - Set the variables in the PowerShell session only

**Where:** the integrated terminal of VS Code on your PC (PowerShell), in the repository folder, with the project environment active. The three variables live only in that terminal: they disappear when it is closed. No `.env` file and no secret in the command history, because `Read-Host` asks for each value instead of taking it from the command line.

```powershell
$env:DBR_HOST = Read-Host "Workspace host (name only, without https://)"
$env:DATABRICKS_CLIENT_ID = Read-Host "Service principal Application Id"
$sec = Read-Host "Client secret" -AsSecureString
$env:DATABRICKS_CLIENT_SECRET = [System.Net.NetworkCredential]::new("", $sec).Password
```

| Variable | What to enter | Where to find it |
|---|---|---|
| `DBR_HOST` | only the host name, because the script builds `https://{DBR_HOST}/oidc/v1/token` | the browser address bar when you are in the workspace |
| `DATABRICKS_CLIENT_ID` | the **Application Id** | Service principal details page |
| `DATABRICKS_CLIENT_SECRET` | the secret generated in step 2 (not shown while you type) | copied when generated |

![The first prompt in the terminal (the virtual environment is active).](images/chapter4_4/10_powershell_prompt.png)
*The first prompt in the terminal (the virtual environment is active).*

> **Note:** `load_dotenv()` normally does not overwrite variables that are already set in the session (recalled from the library, not verified). Run the script from the terminal rather than with Run Cell in VS Code: a Jupyter kernel started by VS Code normally does not inherit the variables of a terminal (not verified).

## 6. Step 4 - Test the token request

The book's notebook prints nothing, and the token must never be shown. This check sends the same request and prints only the outcome. It writes nothing to disk. Run it in the same terminal:

```powershell
@'
import os, requests
from requests.auth import HTTPBasicAuth

r = requests.post(
    f"https://{os.environ['DBR_HOST']}/oidc/v1/token",
    auth=HTTPBasicAuth(
        os.environ["DATABRICKS_CLIENT_ID"],
        os.environ["DATABRICKS_CLIENT_SECRET"],
    ),
    data={"grant_type": "client_credentials", "scope": "all-apis"},
)
body = r.json()
print("status:", r.status_code)
print("access_token present:", "access_token" in body)
print("scope:", body.get("scope"), "| expires_in:", body.get("expires_in"))
print("error:", body.get("error"), body.get("error_description"))
'@ | python -
```

| Attempt | Result | Meaning |
|---|---|---|
| `scope` = `all-apis` (as in the book) | `status: 403`, `access_denied`: Scopes 'all-apis' are not assigned to the client | the secret is valid, but it is limited to `model-serving-inference` |
| `scope` = `model-serving-inference` | `status: 200`, token present, `expires_in: 3600` | the service principal works; the token is valid one hour |

The second attempt is the same script with only one change: `"scope": "model-serving-inference"` in the `data=` line.

## 7. The notebook copy with the modified scope

To keep the book's original untouched we made a local copy, `mlops/notebooks/chapter4_4.use_spn_to_call_endpoints_paola.py`, from the repository folder:

```powershell
Copy-Item "mlops\notebooks\chapter4_4.use_spn_to_call_endpoints.py" "mlops\notebooks\chapter4_4.use_spn_to_call_endpoints_paola.py"
```

Content of the copy (the messages are in English here; our local copy prints them in Italian):

```python
# Databricks notebook source
# MAGIC %md
# MAGIC ## OAuth token for the service principal (_paola version)

# COMMAND ----------

import os

import requests
from dotenv import load_dotenv
from requests.auth import HTTPBasicAuth

load_dotenv()

# COMMAND ----------

# Change from the book: scope limited to model-serving-inference,
# because the service principal's secret does not have the all-apis scope.
def get_token(scope: str = "model-serving-inference") -> str:
    response = requests.post(
        f"https://{os.environ['DBR_HOST']}/oidc/v1/token",
        auth=HTTPBasicAuth(
            os.environ["DATABRICKS_CLIENT_ID"],
            os.environ["DATABRICKS_CLIENT_SECRET"],
        ),
        data={"grant_type": "client_credentials", "scope": scope},
    )
    if response.status_code != 200:
        raise RuntimeError(
            f"Token request failed: {response.status_code} {response.json().get('error')}"
        )
    return response.json()["access_token"]

# COMMAND ----------

token = get_token()
print("token obtained:", bool(token), "| length:", len(token))
```

Run it **from the terminal** (the variables are set there):

```powershell
python "mlops\notebooks\chapter4_4.use_spn_to_call_endpoints_paola.py"
```

Result: a line like `token obtained: True | length: 1214` (a token of about 1,200 characters, never printed).

| Change from the book | Why |
|---|---|
| `scope` is `model-serving-inference`, not `all-apis` | the secret is limited to that scope, otherwise `access_denied` (403) |
| Explicit check of the status code | `raise_for_status` would print the full URL, including the host, in the traceback |
| Prints only whether a token was obtained and its length | the token must never appear on screen or in pasted output |

## 8. Keeping the copy local (not in Git, not in the bundle sync)

In our repository the pattern `mlops/notebooks/*_paola.*` is already in `.git/info/exclude` (added earlier with `Add-Content .git\info\exclude "mlops/notebooks/*_paola.*"`). The copy matches it, so it is ignored by Git and, as checked earlier with `bundle sync --dry-run`, by the Databricks CLI sync. Check, from the repository folder (read-only):

```powershell
git check-ignore -v "mlops/notebooks/chapter4_4.use_spn_to_call_endpoints_paola.py"
git status
```

Expected: a line `.git/info/exclude:<n>:mlops/notebooks/*_paola.*` followed by the file name, and `git status` clean. The exclusion is local to the PC: the file never reaches the public fork.

## 9. What was not done

Calling a serving endpoint with the token. It would need the service principal to have **CAN QUERY** on the endpoint (for example `hotel-booking-pyfunc`), set from the endpoint's permissions in the Serving page, and a request with the same payload as in 4.1 and the token in the `Authorization: Bearer` header. Whether Free Edition allows setting that permission is not verified. The book's notebook stops at the token.

## 10. Clean-up

1. **Variables:** close the terminal, or remove them from the session with `Remove-Item Env:DBR_HOST, Env:DATABRICKS_CLIENT_ID, Env:DATABRICKS_CLIENT_SECRET`. If the terminal was already closed the command reports that the variables do not exist: harmless, there is nothing left to remove.
2. **Service principal:** Settings > Identity and access > Service principals > the service principal > **Delete**. The secret should disappear with it (not verified); in any case it expires after one day.

## 11. Summary and open points

| Point | Status |
|---|---|
| Service principals available in Free Edition (workspace admin) | **Yes**, verified by creating one |
| OAuth secret with a limited scope | **Yes**; the dialog requires a scope |
| Token obtained from the terminal, without files | **Yes**, with `model-serving-inference` |
| `Read` access level enough to query an endpoint | not verified |
| Which default entitlements are needed | not verified |
| Calling an endpoint with the token, CAN QUERY on Free Edition | not tested |
| Secret removed together with the service principal | not verified |

### Sources

- Databricks documentation: Free Edition limitations (docs.databricks.com/aws/en/getting-started/free-edition-limitations)
- Databricks documentation: Authorize service principal access with OAuth (docs.databricks.com/aws/en/dev-tools/auth/oauth-m2m)
- Databricks documentation: Manage service principals (docs.databricks.com/aws/en/admin/users-groups/manage-service-principals)
