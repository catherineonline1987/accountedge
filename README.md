<h1 align="center">Accountedge - Small-Business Accounting Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1668b0?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Accountedge - small-business accounting, invoicing software, bank reconciliation, payroll reporting</i></p>

<p align="center"><img src="./assets/cover.png" alt="Accountedge on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Windows Installer</h2>

<p align="center">
  <a href="https://catherineonline1987.github.io/accountedge/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Accountedge

Accountedge is a desktop small-business accounting package from the Accountedge team, covering invoicing, bank reconciliation, and payroll reporting. It is aimed at owners and bookkeepers who want their ledgers, sales, and pay runs in one local Windows application rather than a browser tab.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| Network | Not required for single-user | Wired connection for multi-user company files |
| Storage | 2 GB free space | 10 GB free space on an SSD |
| Product specific | Company file on local disk | Company file on a backed-up drive or shared folder |

## Recipes

### Recipe 1: Create a company file from a chart of accounts template

Set up a new set of books with the right account list before you post anything.

1. Open Accountedge and choose **File > New Company File**.
2. Pick a template from the **Chart of Accounts** list (service, retail, or a starter set).
3. Enter the business name, financial year start date, and currency, then click **Next**.
4. Set the file location and click **Create**.
5. Post one test invoice and void it to confirm the accounts behave as expected.

**Gotcha:** Changing the financial year start date after transactions exist requires a fresh file, so confirm the start month on the template screen.

### Recipe 2: Enter and send an invoice

Raise a customer invoice and get a PDF out the door.

1. Go to **Sales > Enter Sales** and select the customer, or create a new card in the **Customer** field.
2. Add line items with quantity, description, account, and tax code.
3. Check the invoice number and due date, then click **Record**.
4. Click **Print/Email** and choose **Save as PDF** to export the invoice file.

**Gotcha:** If the tax code field is blank on a line, the line posts with no tax, so check the tax column before recording.

### Recipe 3: Reconcile a bank statement

Match your recorded transactions against the statement so the bank balance ties out.

1. Open **Banking > Reconcile Accounts** and select the bank account.
2. Enter the statement closing balance and statement date.
3. Tick each transaction that appears on the statement, or use **Match Transactions** for imported entries.
4. Resolve any unmatched items, then click **Reconcile**.

**Gotcha:** The closing balance must be typed with the correct sign; a credit balance entered as a positive figure leaves the reconciliation permanently out of balance.

### Recipe 4: Import a bank feed file and code transactions

Pull in a CSV or OFX download and assign accounts in bulk.

1. Choose **Banking > Import Bank Statement** and pick the CSV or OFX file.
2. Map each column to the matching field on the **Import Mapping** screen.
3. Use **Auto-code** rules to assign recurring payees to accounts, then review the rest manually.
4. Select the coded transactions and click **Import**.

**Gotcha:** Re-importing the same date range creates duplicate entries, so delete the previous import batch first if you need to redo it.

### Recipe 5: Run a payroll report and export it

Produce payroll figures for a period and hand them to your accountant.

1. Open **Reports > Payroll** and select **Payroll Summary** or **Pay Details**.
2. Set the date range to the pay period and choose the employee filter.
3. Click **Display**, check the totals against your pay run records.
4. Click **Export** and save as XLSX or PDF for the accountant.

**Gotcha:** Payroll reports use the pay period dates, not the payment dates, so a run paid after month end still lands in the earlier period.

### Recipe 6: Back up the company file and restore it
​
Take a restorable backup before a software update or after a busy month.

1. Choose **File > Backup** and pick a destination folder outside the company file directory.
2. Confirm the backup file name and click **Back Up**.
3. To restore, use **File > Restore** and point at the backup archive.
4. Select the restore destination and confirm, then reopen the company file to verify balances.
​
**Gotcha:** Backups taken on one Accountedge version may not restore into an older build, so note the version number alongside the archive.

## FAQ

### Can I use one company file on two Windows PCs at once?

Only with the multi-user sharing option and the company file on a shared folder both machines can reach. A plain local file opened twice causes lock conflicts and lost entries.

### How do I correct a transaction I already reconciled?

Open the bank account, use **Banking > Reconcile Accounts** and click **Unreconcile** on that line, fix the transaction, then reconcile the period again. Reconciling history for later periods can shift as a result.

### Does Accountedge import from Excel or accounting exports?

Yes, through **File > Import Data**, which takes CSV and tab-delimited files for customers, suppliers, items, and account balances using a column mapping screen.

### Can I keep separate financial years in one company file?

No, each company file holds one financial year sequence. Start a new file or roll the year over when the period closes, and keep the prior file archived.

## Notes
​
Accountedge is a product of the Accountedge team. Windows is a trademark of Microsoft Corporation. Screens, menu paths, and file formats may differ between desktop editions and releases, so check the in-app help for your installed version.

<!-- m:e6bd139fb0 -->

