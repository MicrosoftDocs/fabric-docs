---
title: "Tutorial: Copy job with Oracle Fusion Cloud Applications (preview)"
description: Learn how to prepare Oracle Fusion Cloud Applications (BI Cloud Connector) and use Copy job to copy data from Oracle Fusion public view objects (PVOs) with full or incremental copy.
ms.reviewer: ukchrist
ms.date: 12/15/2026
ms.topic: tutorial
ai-usage: ai-assisted
---

# Copy job for Oracle Fusion Cloud Applications (preview)

Copy job in Data Factory for Microsoft Fabric can copy data from Oracle Fusion Cloud Applications, such as Financials, Supply Chain Management, Procurement, and Human Capital Management. The connector uses the Oracle BI Cloud Connector (BICC) to extract data from public view objects (PVOs). BICC stages the extract files in Oracle Universal Content Management (UCM), and Copy job downloads them from there and writes them to your destination. Copy job supports both full copy and incremental copy.

## Supported capabilities

| Capability | Support |
|---|---|
| Copy job: full copy | Supported ([copy modes](what-is-copy-job.md#copy-modes-full-copy-incremental-copy)) |
| Copy job: incremental copy | Supported for PVOs that have an enabled last-update-date column |
| Authentication | Basic (Oracle Fusion user name and password) |
| External storage for BICC extracts | Oracle UCM |
| Gateway | 

The following options aren't supported:

- OAuth 2.0 and IDCS confidential application authentication
- OCI Object Storage as BICC external storage
- Encrypted (GPG/PGP) BICC extract files

## Prerequisites

Before you start, make sure you have:

- A Microsoft Fabric tenant with an active subscription. If you don't have one, [start a Fabric trial](../fundamentals/fabric-trial.md).
- A Microsoft Fabric workspace.
- An Oracle Fusion Cloud Applications environment that has BI Cloud Connector (BICC) and UCM configured.
- An Oracle Fusion administrator who has the **IT Security Manager** role, so they can use the Security Console to create users and assign roles.
- Your Oracle Fusion base URL. This tutorial refers to it as `<fusion-host>`. For example: `https://fa-xxxx-saasfaprod1.fa.ocs.oraclecloud.com`.
- Your Oracle Fusion environment set up for Copy job. An Oracle Fusion administrator completes the following steps once per environment.

### Step 1: Create a service account

Use a dedicated service account rather than a personal user account. This way, scheduled Copy jobs don't fail when someone changes their password or leaves the organization.

1. Sign in to Oracle Fusion Cloud Applications as an administrator with Security Manager privileges.
1. Go to **Navigator** > **Tools** > **Security Console**.
1. On the **Users** tab, select **Add User Account**.
1. Enter the account details:
   - **Associated Person Type**: **None**, or the type your organization uses for service users.
   - **User Name**: A name such as `FABRIC_BICC_SVC`.
   - **Password** and **Confirm Password**: A strong password that meets your Oracle Fusion password policy.
1. Select **Save and Close**.

> [!IMPORTANT]
> Copy job authenticates to the Oracle Fusion APIs with HTTP basic authentication. The service account must be able to sign in to the API endpoints directly with its user name and password, without an interactive single sign-on or multifactor authentication prompt. Follow your organization's security policy for service accounts that use basic authentication.
>
> If your policy requires password rotation, update the password in the Fabric connection each time it changes. Otherwise, Copy job runs fail.

<!-- TODO: Security/content review of the SSO/MFA wording above before publishing. -->

### Step 2: Grant access to BICC and scheduled extract jobs

The service account needs permission to:

- Read offerings, data stores (PVOs), and column metadata, and to create and manage BICC saved jobs.
- Submit and monitor Enterprise Scheduler Service (ESS) extract jobs.

You can create a least-privilege custom role, which Oracle recommends, or assign the built-in **BI Administrator** role.

#### Option A (recommended): Create a custom BIACM_ADMIN role

1. In Oracle Fusion Cloud Applications, go to **Navigator** > **Tools** > **Security Console**.
1. On the **Roles** tab, select **Create Role**.
1. On the **Basic Information** page, enter the following values:

   | Field | Value |
   |---|---|
   | Role Name | `BIACM_ADMIN` |
   | Role Code | `BIACM_ADMIN` |
   | Role Category | **BI - Abstract Roles** |

1. Select **Next** on the **Function Security Policies** and **Data Security Policies** pages without changing them.
1. On the **Role Hierarchy** page, select **Add Role**, and then add both of the following roles:
   - **ESS Administrator Role**: Lets the account submit, schedule, and monitor ESS extract jobs.
   - **ORA_ASM_APPLICATION_IMPLEMENTATION_ADMIN_ABSTRACT**: Lets the account access BICC offerings, data stores, and saved jobs.
1. Close the **Add Role Membership** dialog, and then select **Next**.
1. Skip **Segregation of Duties** by selecting **Next**.
1. On the **Users** page, select **Add User**, search for the service account you created in Step 1, select **Add User to Role**, and then close the dialog.
1. Select **Next**, review the summary, and select **Save and Close**.

#### Option B: Assign the built-in BI Administrator role

If your organization prefers built-in roles, assign the **BI Administrator** role to the service account in the **Security Console**.

> [!TIP]
> Role changes usually take effect within a few minutes. If BICC still returns a *403 Forbidden* error, run the **Retrieve Latest LDAP Changes** scheduled process from **Navigator** > **Tools** > **Scheduled Processes**.

For more information, see [Provision a user with access to BICC](https://docs.oracle.com/en/cloud/saas/applications-common/26a/biacc/provision-a-user-with-access-to-bicc.html) in the Oracle documentation.

### Step 3: Grant access to BICC content in UCM

BICC writes extract files (a manifest, status files, and zipped CSV data files) to the **OBIAImport** security group in UCM. The copy job searches for these files, downloads them, and then deletes the files it no longer needs, so UCM storage doesn't fill up over time. That's why the service account needs read, write, and delete access.

1. In the **Security Console**, on the **Roles** tab, select **Create Role**.
1. On the **Basic Information** page, enter the following values:

   | Field | Value |
   |---|---|
   | Role Name | `BICC_UCM_CONTENT_ADMIN` |
   | Role Code | `BICC_UCM_CONTENT_ADMIN` |
   | Role Category | **BI - Abstract Roles** |

1. Select **Next** on the **Function Security Policies** and **Data Security Policies** pages without changing them.
1. On the **Role Hierarchy** page, select **Add Role**, search for **OBIA_EXTRACTTRANSFORMLOAD_RWD**, and select **Add Role Membership**.
1. Close the **Add Role Membership** dialog, and then select **Next**.
1. Skip **Segregation of Duties** by selecting **Next**.
1. On the **Users** page, select **Add User**, search for the service account, select **Add User to Role**, and then close the dialog.
1. Select **Next**, review the summary, and select **Save and Close**.

For more information, see [Provision a user with access to BICC content on UCM](https://docs.oracle.com/en/cloud/saas/applications-common/26a/biacc/provision-a-user-with-access-to-bicc-content-on-ucm.html).

### Step 4: Verify UCM storage and extract settings

Sign in to the BICC Console at `https://<fusion-host>/biacm` with the service account. If you can sign in, the account has the access from Step 2.

#### Verify the UCM connection

1. In the left pane, select **Configure External Storage**.
1. On the **UCM Connection Configuration** tab, verify that **Protocol** (https), **Host**, and, if needed, **Port** are set for your UCM server.
1. Select **Test UCM Connection** and confirm that the test succeeds.
1. Note the UCM host name if it's different from `<fusion-host>`. You need it when you create the Fabric connection.

#### Verify the extract file settings

1. Select **Actions** > **Extract Preferences**.
1. Under **File Parameters**, verify the following settings:
   - **Compression type**: Standard ZIP.
   - **Split file size (GB)**: The default is 1 GB. Valid values are 1 to 5.
   - **Uploaded file expiry (Days)**: Set a retention period, for example 7 to 30 days. Copy job deletes the files from incremental runs automatically, but full-copy extract files are removed only when they expire in UCM.
1. Make sure GPG/PGP file encryption is turned off. Copy job reads unencrypted zipped CSV files only.
1. Make sure your UCM storage quota has enough space for your largest full extract, plus any extracts that run at the same time.

For more information, see [Configure where to load data](https://docs.oracle.com/en/cloud/saas/applications-common/26b/biacc/configure-where-to-load-datastorage-type-cloud-storage.html).

### Step 5: Enable offerings, data stores, and columns

Copy job can only extract offerings and data stores (PVOs) that are enabled for extract in BICC.

1. In the BICC Console, select **Manage Offerings and Data Stores**.
1. Select each offering you want to copy from, such as **Financials** or **Procurement**.
1. For each data store (PVO) you want to copy, such as `FscmTopModelAM.EgpItemsPublicModelAM.ItemPVO`:
   - Ensure **Enabled for Extract** is selected.
   - Open the data store and ensure all the columns you need are enabled for extract.
1. Select **Save**.

#### Check incremental copy eligibility

BICC only extracts incrementally from PVOs that have at least one enabled column marked as a last update date (`isLastUpdateDate`) in BICC metadata. If you want to use incremental copy for a PVO, ensure its `LastUpdateDate` column, or equivalent, is enabled for extract. Copy job reads PVOs without such a column in full on every run.

### Step 6: Choose how to handle the prune time for incremental copy

For each incremental extract, BICC starts from the last extract date minus a look-back window called **Prune time in Minutes**:

`Extract start = Last extract date - Prune time in Minutes`

The Oracle default is 1,440 minutes (24 hours). With the default, each incremental run extracts every row changed in the past 24 hours again, even if an earlier run already copied it. For example, a Copy job that runs every hour copies the same rows up to 24 times.

The prune time is a tenant-wide BICC setting. You can't change it for an individual job or schedule. Choose one of the following options.

#### Option A: Lower the prune time in BICC

1. In the BICC Console, select **Actions** > **Extract Preferences**.
1. Find **Prune time in Minutes**.
1. Set a value that matches your most frequent extract schedule. For example, use 60 for hourly extracts, 5 to 15 for runs every few minutes, or 0 if you don't need any overlap.
1. Select **Save**.

> [!IMPORTANT]
> This setting applies to every BICC extract in your Oracle Fusion environment. Check with any other teams that use BICC in the same environment before you lower it.

#### Option B (recommended for shared environments): Keep the prune time and merge in Copy job

Keep the existing prune time. When you create the Copy job, set the update method to **Merge** and select the primary key columns for each PVO. Rows that BICC extracts again are then updated in the destination instead of duplicated.

For more information, see [Configure extract preferences](https://docs.oracle.com/en/cloud/saas/applications-common/26c/biacc/configure-extract-preferenceslanguageprune-time-in-minutesjob.html).

### Step 7: Allow network access

Ensure Fabric can reach the following Oracle Fusion endpoints over HTTPS (TCP port 443). If you connect through an on-premises data gateway, ensure the gateway server can reach them.

| Endpoint | Purpose |
|---|---|
| `https://<fusion-host>/biacm/rest/meta/*` | Browse offerings, PVOs, and columns, and manage the BICC saved jobs that Copy job creates |
| `https://<fusion-host>/bi/ess/esswebservice` | Submit and monitor BICC extract jobs |
| `https://<fusion-host>/idcws/GenericSoapPort` | Search, download, and delete extract files in UCM |

All three endpoints use basic authentication. Also check the following:

- If your Oracle Fusion environment uses IP allow lists, WAF rules, or network perimeter policies, allow the outbound IP ranges for your Fabric region, or your gateway server's outbound IP address.
- Ensure no proxy or firewall removes the `Authorization` header, blocks SOAP `POST` requests, or blocks MTOM (binary) responses from the UCM endpoint.
- The endpoints must use TLS 1.2 or later with a publicly trusted certificate.

### Step 8: Verify access

Before you create the Copy job, sign in with the service account and verify the following:

1. You can sign in to `https://<fusion-host>/biacm`, and **Manage Offerings and Data Stores** opens without permission errors. Your PVOs are enabled.
1. In **Configure External Storage** > **UCM Connection Configuration**, **Test UCM Connection** succeeds.
1. You can sign in to `https://<fusion-host>/cs` and search content in the **OBIAImport** security group.

#### Optional: Verify the API endpoints with PowerShell

Run the following script from a machine that uses the same network path as Copy job, for example your gateway server. Replace `<fusion-host>`, and enter the service account credentials when prompted. All four checks should return HTTP 200 without redirecting to a sign-in page.

```powershell
$fusionHost = "https://<fusion-host>"
$cred = Get-Credential   # Enter the service account user name and password
$pair = "$($cred.UserName):$($cred.GetNetworkCredential().Password)"
$b64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($pair))
$basicHeader = @{ Authorization = "Basic $b64" }

# 1. BICC metadata REST API (returns a list of offerings)
Invoke-RestMethod -Uri "$fusionHost/biacm/rest/meta/offerings" `
    -Headers $basicHeader -Method Get | Select-Object -First 3

# 2. BICC saved jobs REST API
Invoke-RestMethod -Uri "$fusionHost/biacm/rest/meta/jobs" `
    -Headers $basicHeader -Method Get | Out-Null
Write-Host "BICC REST /meta/jobs: OK"

# 3. ESS SOAP service
$ess = Invoke-WebRequest -Uri "$fusionHost/bi/ess/esswebservice?wsdl" `
    -Headers $basicHeader -Method Get
Write-Host "ESS SOAP WSDL: HTTP $($ess.StatusCode)"

# 4. UCM SOAP service
$pingSoap = @'
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:ucm="http://www.oracle.com/UCM">
  <soapenv:Header/>
  <soapenv:Body>
    <ucm:GenericRequest webKey="cs">
      <ucm:Service IdcService="PING_SERVER"/>
    </ucm:GenericRequest>
  </soapenv:Body>
</soapenv:Envelope>
'@
$ucm = Invoke-WebRequest -Uri "$fusionHost/idcws/GenericSoapPort" `
    -Headers $basicHeader -Method Post `
    -ContentType "text/xml; charset=utf-8" -Body $pingSoap
Write-Host "UCM PING_SERVER: HTTP $($ucm.StatusCode)"
```

## Create a Copy job

1. In your Fabric workspace, select **+ New item**, and then under **Get data**, select **Copy job**.
1. Enter a name for your Copy job, and select **Create**.
1. On the **Choose data source** page, search for and select **Oracle Fusion (BICC)**.
1. Create a new connection with the following settings:
   - **Fusion Host**: Your Oracle Fusion base URL, for example `https://<fusion-host>`.
   - **Connection**: **Create new connection**.
   - **Connection name**: A name for the connection.
   - **Data gateway**: **(none)**.
   - **Authentication kind**: **Basic (Fusion user)**.
   - **Username** and **Password**: The service account credentials from Step 1. To use a secret stored in Azure Key Vault instead of entering the password, select **Use Azure Key Vault**.
   - **Privacy Level**: The privacy level your organization requires. The default is **None**.

   :::image type="content" source="media/copy-job-tutorial-oracle-fusion-cloud/oracle-fusion-connector.png" alt-text="Screenshot of the Connect to data source page for the Oracle Fusion connector in Copy job." lightbox="media/copy-job-tutorial-oracle-fusion-cloud/oracle-fusion-connector.png":::

1. Select **Next**.
1. On the **Choose data** page, expand the offerings and select the PVOs you want to copy. Select **Next**.
1. On the **Choose data destination** page, select your destination, for example a new or existing Lakehouse, and select **Next**.
1. On the **Map to destination** page, review the table and column mappings. If you chose Option B in Step 6, set the update method to **Merge** and select the primary key columns for each PVO. Select **Next**.
1. On the **Settings** page, select the Copy job mode:
   - **Full copy** reads all data from each PVO on every run.
   - **Incremental copy** reads all data on the first run, and then only the rows that changed since the previous run. BICC tracks the incremental position for each PVO, so you don't need to select an incremental column.
1. On the **Review + save** page, review your settings, choose to run once or on a schedule, and select **Save + Run**. Your Copy job starts immediately.
1. Monitor the Copy job from the Copy job panel or the Monitoring hub. For more information, see [Monitor a Copy job](monitor-copy-job.md).

## Known limitations

- **Don't change the MSDI_ saved jobs.** Copy job creates one BICC saved job for each PVO, named with the prefix `MSDI_`. BICC stores the incremental position for each saved job. If you edit, reschedule, or delete an `MSDI_` saved job in the BICC Console, incremental copy can break or start over with a full extract.
- **Incremental copy doesn't capture deleted rows.** BICC incremental extracts include inserted and updated rows only. If your destination must reflect deleted rows, schedule periodic full copies, or use the BICC delete-tracking PVOs where Oracle provides them.
- **Runs take longer than the data volume suggests.** Each run submits a BICC extract job, waits for it to finish, and then waits for UCM to index the extract files before Copy job downloads them. Small incremental extracts usually take at least 30 to 60 seconds, and large full extracts can take several minutes or longer.
- **Don't let runs overlap.** Schedule Copy job runs far enough apart that runs for the same PVO don't overlap.
- **The first run is a full extract.** The first run of an incremental Copy job extracts each PVO in full. Plan it for a quiet period in your Oracle Fusion environment, and ensure UCM has enough storage.
- **Keep the UCM delete permission.** Copy job deletes its status files and superseded incremental extract files from UCM after a successful run. Don't remove the **OBIA_EXTRACTTRANSFORMLOAD_RWD** role from the service account.

## Related content

- [What is Copy job in Data Factory for Microsoft Fabric?](what-is-copy-job.md)
- [Create a Copy job](create-copy-job.md)
