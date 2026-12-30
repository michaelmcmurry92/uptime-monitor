# uptime-monitor
# Azure Website Uptime Monitor

Watch Here: https://www.loom.com/share/fe15a6abf0f84d5ca43aa6a63cd505de

A serverless monitor that checks a website every 5 minutes, records every result, and sends an email and SMS when a check does not pass. Infrastructure is deployed with Terraform and the monitoring logic is written in Python.

**Walkthrough video:** `<add Loom link>`

## The problem

A website can be down for hours before its owner hears about it from a customer. This project turns that blind spot into an alert that arrives within minutes, plus a history of every check.

| Result | Condition |
|---|---|
| `FAIL` | Non-200 response, connection error, 10 second timeout, or a page containing both "error" and "404" |
| `SLOW` | Response time over 5,000 ms |
| `PASS` | None of the above |

Both `FAIL` and `SLOW` raise an alert.

## Architecture

```mermaid
flowchart LR
    T([Timer: every 5 min]) --> F[Azure Function<br/>Python]
    F -->|HTTP GET| W[Target website]
    F -->|every result| S[(Table Storage<br/>uptimechecks)]
    F -->|logs| AI[Application Insights]
    AI --> LA[(Log Analytics)]
    R[Scheduled query alert] -->|KQL every 5 min| LA
    R --> AG[Action Group]
    AG --> E([Email])
    AG --> M([SMS])
```

### How a failure becomes an alert

```mermaid
sequenceDiagram
    participant F as Function
    participant W as Website
    participant S as Table Storage
    participant L as Log Analytics
    participant A as Alert rule
    participant O as Owner
    F->>W: GET target URL
    W-->>F: Error, slow response or timeout
    F->>S: Save result
    F->>L: Log "SITE DOWN" (via Application Insights)
    A->>L: Query for severity 3 traces
    L-->>A: Match found
    A->>O: Email and SMS
```

Expect a delay of several minutes: the check interval, log ingestion and alert evaluation all add time.

## Azure resources

| Resource | Purpose |
|---|---|
| Resource group | Holds everything for easy cleanup |
| Storage account | Function runtime state and check history |
| Storage table | `uptimechecks` results |
| Service plan (Y1) | Linux Consumption hosting |
| Linux Function App | Runs the Python check |
| Log Analytics workspace | Stores logs, 30 day retention |
| Application Insights | Collects Function telemetry |
| Action group | Email and SMS recipients |
| Scheduled query alert | Fires on `SITE DOWN` traces |

Estimated cost is under $1 per month for this workload. Check current Azure pricing, including SMS and alert rule charges.

## Repository structure

```text
.
├── main.tf
├── variables.tf
├── outputs.tf
├── .gitignore
└── function_app/
    ├── host.json
    ├── requirements.txt
    └── check_website/
        ├── function.json
        └── check_website.py
```

## Prerequisites

- An Azure subscription
- Azure CLI, signed in with `az login`
- Terraform
- PowerShell 7 (Windows) or `zip` (macOS/Linux)

## Deploy

### 1. Clone and configure

```bash
git clone <your-repo-url>
cd <repo-folder>
```

Create `terraform.tfvars` in the project root. It is excluded from Git.

```hcl
yourname    = "yourname01"          # lowercase letters and numbers, max 16 characters
location    = "East US"             # try "West US 2" if you hit a quota error
target_url  = "https://example.com"
alert_email = "you@example.com"
alert_phone = "+15555550100"        # your US number in E.164 format
```

In `main.tf`, set `python_version = "3.12"`. Python 3.10 reached end of support in October 2026.

### 2. Create the infrastructure

```bash
terraform init
terraform plan     # expect 9 resources to add
terraform apply
```

### 3. Deploy the function code

Package from inside `function_app/` so `host.json` sits at the root of the zip.

macOS/Linux:

```bash
cd function_app
zip -r ../function_deploy.zip .
cd ..
```

PowerShell 7:

```powershell
Compress-Archive -Path function_app\* -DestinationPath function_deploy.zip -Force
```

Upload it and let Azure install the Python dependencies:

```bash
az functionapp deployment source config-zip --resource-group rg-uptime-monitor-<yourname> --name func-uptime-<yourname> --src function_deploy.zip --build-remote true
```

## Verify

1. In the Function App, confirm `check_website` is listed and enabled.
2. Wait 5 to 10 minutes, then open the storage account's **Storage browser > Tables > uptimechecks** and confirm rows are appearing.
3. In Application Insights, confirm invocations are being logged.
4. Under **Monitor > Alerts > Alert rules**, confirm the rule is enabled.

### Test the alert

Set `target_url` to an address that fails, such as `https://does-not-exist.invalid`, and run `terraform apply`. Wait up to 15 minutes for the email and SMS, then restore the real URL and apply again.

## Security considerations

**In place**

- TLS 1.2 minimum on the storage account
- `terraform.tfvars` and state files excluded from Git

**Known gaps and next steps**

- The storage connection string is held in app settings and Terraform state. Move to managed identity where supported, and keep state in an access-controlled remote backend.
- The `outputs.tf` values and code contain no secrets; keep it that way before committing changes.
- Review and update pinned dependencies (`requests`, `azure-data-tables`) and enable Dependabot.
- Monitor only sites you own or have permission to check.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Quota error on apply | Change `location` and apply again |
| Storage account name taken | Choose a more unique `yourname` |
| Function not listed | Zip structure is wrong; `host.json` must be at the root and `function.json` inside `check_website/` |
| `ModuleNotFoundError` | Redeploy with `--build-remote true` |
| 409 Conflict on deploy | Remove `WEBSITE_RUN_FROM_PACKAGE` from `app_settings`, apply, redeploy |
| No table rows | Keep `PartitionKey` as `uptime`; URLs contain characters that keys do not allow |
| No alert | Allow for ingestion delay and confirm the log message still contains `SITE DOWN` |
| No SMS | Check the phone number format |

## Limitations and future improvements

- Checks run from one region. Add multi-region checks to reduce false positives.
- The monitor does not watch itself. Add an alert for missing check results.
- Delayed logs can fall outside the 5 minute alert window. Widen the window or alert on a metric.
- Content validation is basic. Check for an expected string on the page instead.
- When a request gets no response, the success log line fails to format the empty response time and logs a misleading table write error. Guard that value in the code.
- Linux Consumption hosting retires on September 30, 2028. Migrate to Flex Consumption.

## Cleanup

```bash
terraform destroy
```
