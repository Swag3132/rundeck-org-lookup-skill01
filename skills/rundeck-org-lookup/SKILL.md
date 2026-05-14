---
name: rundeck-org-lookup
description: >
  Use this skill whenever a UiPath support engineer needs to look up customer organization/account details via Rundeck.
  Triggers include: "look up org details", "check customer account", "find org admins", "get tenant details", "what region is this tenant in",
  "run org lookup on Rundeck", "get account details for customer", "find org ID", or any request involving checking a customer's UiPath organization
  details such as org ID, tenants, admins, or regions. Always use this skill when Rundeck or UiPath org/account lookups are mentioned.
compatibility:
  tools:
    - browser (Claude in Chrome)
    - bash_tool (for writing output files)
---

# Rundeck Org Lookup Skill

Helps UiPath support engineers look up customer organization account details via Rundeck, and present results as a structured table + downloadable file.

---

## Overview

- **Rundeck URL**: https://rundeck.uipath.com/project/UiPath/jobs
- **Job URL**: https://rundeck.uipath.com/project/UiPath/job/show/1a198a12-a831-467f-8b53-8f18e2d8873f
- **Auth**: SSO via work email (e.g. `name@uipath.com`)
- **Output**: Structured table in chat + downloadable CSV/JSON file

---

## Step-by-Step Workflow

### Step 1 — Collect Input

Ask the user for **both** of the following before proceeding:

1. **Organization name or Org ID** — the customer org to look up.
2. **Reason for lookup** — must be one of:
   - A **Salesforce case number** (e.g. `00123456`), **or**
   - A **specific reason** provided by the engineer (e.g. "Customer reported login issue", "Verifying tenant region for escalation").

> Example prompt:
> "Please provide the customer's Organization name or Org ID, and either a Salesforce case number or a specific reason for this lookup."

Do **not** proceed until both pieces of information are provided. Log/display the reason alongside the results for audit purposes.

### Step 2 — Navigate to Rundeck and Authenticate

1. Open browser and navigate to the Rundeck job:
   `https://rundeck.uipath.com/project/UiPath/job/show/1a198a12-a831-467f-8b53-8f18e2d8873f`

2. If redirected to an SSO login page:
   - Enter the user's work email when prompted
   - Wait for SSO/OAuth redirect to complete
   - **Do NOT enter or handle passwords** — SSO handles authentication automatically
   - If the login requires a password field, stop and ask the user to complete authentication manually, then signal you to continue

3. Take a screenshot to confirm you are on the job page before proceeding.

### Step 3 — Run the Job

1. On the job page, locate the input field (typically labeled "Organization Name", "Org ID", "Account", or similar).
2. Enter the customer org name or ID provided by the user.
3. Click **Run Job** (or equivalent button).
4. Wait for the job to complete — monitor the execution output panel.
5. Take a screenshot of the completed output for reference.

### Step 4 — Extract Results

From the job output, extract the following fields (adapt to actual field names seen in output):

| Field | Description |
|---|---|
| **Org ID** | The unique organization identifier |
| **Org Name** | The organization display name |
| **Tenants** | List of tenants under this org |
| **Tenant Regions** | The region(s) each tenant is hosted in |
| **Org Admins** | Names/emails of users with Org Admin role |
| **Account Status** | Active/Inactive/Trial if visible |

> **Note**: If the job output uses different field names, map them to the above categories as best as possible. If a field is not present in the output, mark it as `N/A`.

### Step 5 — Present Results as Structured Table

Display results in chat like this:

```
## Org Lookup Results: [Org Name]

| Field            | Value                          |
|------------------|-------------------------------|
| Org ID           | abc-1234-xyz                  |
| Org Name         | Acme Corp                     |
| Account Status   | Active                        |
| Tenant(s)        | AcmeProd, AcmeDev             |
| Tenant Regions   | East US, West Europe          |
| Org Admins       | john@acme.com, sara@acme.com  |
| Lookup Reason    | Case #00123456 / <reason>     |
```

If there are multiple tenants, list each tenant as a separate row with its own region.

> **Tenant Region Reference**: When interpreting or validating tenant region codes/names returned by the job, refer to the internal knowledge article:
> `https://uipath.lightning.force.com/lightning/r/Knowledge__kav/ka0Pa000000tg7WIAQ/view`
> Cross-check the region identifier from the job output against this article to ensure the correct region name is displayed to the user.

### Step 6 — Generate Downloadable Files

Create two output files:

**CSV file** (`org_lookup_<orgname>_<date>.csv`):
```csv
Field,Value
Org ID,<value>
Org Name,<value>
Account Status,<value>
Tenant,<value>
Tenant Region,<value>
Org Admins,<value>
Lookup Reason,<case number or reason>
```
For multiple tenants, add one row per tenant.

**JSON file** (`org_lookup_<orgname>_<date>.json`):
```json
{
  "org_id": "",
  "org_name": "",
  "account_status": "",
  "tenants": [
    {
      "name": "",
      "region": ""
    }
  ],
  "org_admins": [],
  "lookup_reason": ""
}
```

Save both files to `/mnt/user-data/outputs/` and present them to the user using `present_files`.

---

## Error Handling

| Situation | Action |
|---|---|
| SSO fails or shows a password prompt | Stop; ask the user to log in manually and confirm when done |
| Job input field not found | Take a screenshot and ask the user to identify the correct field |
| Job fails or returns an error | Show the error message to the user and ask if they want to retry |
| Field missing from output | Mark as `N/A` in the table; note what was missing |
| Org not found | Inform the user the org was not found and ask them to verify the name/ID |

---

## Security Notes

- Never store, log, or transmit SSO credentials.
- Only access Rundeck URLs listed in this skill.
- Do not share the output files beyond what the user requests.
- This skill is for internal UiPath support team use only.
