---
title: "Convert PST to CSV with Bulk Conversion for IT Support and Migration Teams"
meta_title: "Convert PST to CSV in Bulk: Outlook & Converter Methods"
meta_description: "Learn how to convert PST to CSV with Outlook or in bulk. Export email and contacts, filter results, and validate CSV data for Excel or migration work."
slug: "convert-pst-to-csv"
primary_keyword: "Convert PST to CSV"
secondary_keywords:
  - "Convert PST Files to CSV"
  - "Export contacts from Outlook to CSV"
  - "Export PST to CSV"
  - "Export Outlook PST to CSV"
---

# Convert PST to CSV with Bulk Conversion for IT Support and Migration Teams

**User query:** I have multiple Outlook PST files containing emails and contacts that I want to review in Excel. How can I convert them to CSV format and access the relevant mailbox details?

Converting PST files to CSV gives IT support and migration teams a practical way to review selected mailbox details in a spreadsheet. Outlook’s built-in Import/Export wizard can export one folder at a time, while a dedicated converter can process multiple PST files in a batch. For either method, choose the right folder, check the exported rows, and keep the original PST files as your source of record.

A PST stores Outlook items in folders. A CSV file, by contrast, is a table of text values that spreadsheet and database tools can read. The [Cigati PST Converter](https://www.cigatisolutions.com/pst-converter/) can load multiple PST files, preview mailbox items, apply date and duplicate filters, and export selected data to CSV. The steps below explain when to use Outlook and when bulk conversion may be more practical.

## What a CSV export can—and cannot—contain

CSV is useful when you need to sort, filter, or review mailbox fields such as sender, recipient, subject, date, and message ID. For contacts, it can provide a tabular set of names, email addresses, and phone numbers for review or import into another system.

CSV is not a complete copy of a mailbox. It does not preserve the original message formatting, attachments, or PST folder hierarchy. Depending on the export tool and selected fields, the file may include a folder name as a column, but that is not the same as retaining the source folder structure. Export attachments separately when needed, and retain the original PST until the review or migration is complete.

| Team task | What to export | What to check |
|---|---|---|
| Contact handoff to a new system | The relevant Contacts folder | Email addresses, phone numbers, and names with non-English characters |
| Mailbox audit or discovery review | In-scope mail folders | Sender, recipient, subject, date, and the agreed scope |
| Pre-migration inventory | Each folder being moved | Exported row counts compared with source item counts |

If the next step is moving PST data into Google Workspace, see our guide to [importing PST files to Google Workspace](https://www.cigatisolutions.com/blog/import-pst-to-google-workspace/).

## Prepare before you export a PST to CSV

Before starting, confirm the following:

- **Locate the PST file** on your computer or approved storage. If the PST is password-protected, make sure you have the password and that the tool you plan to use supports the file’s protection state.
- **Check your Outlook version.** The classic Outlook desktop app has a **File** menu and an Import/Export wizard. New Outlook has a different contacts-export workflow and does not offer the same PST Import/Export wizard.
- **Confirm authorization and scope.** Mailbox data can contain personal or confidential information. Export only what you are permitted to handle, and store the CSV in an access-controlled location.
- **Decide what fields and folders are required.** A Contacts export and an Inbox export contain different kinds of records. Write down the folders, date range, and fields needed before processing multiple files.
- **Keep an untouched source copy.** Do not treat a CSV as a replacement for the PST, especially if attachments, formatting, or folder relationships matter.

If you still need to create the PST from an Exchange primary mailbox, follow our guide on [exporting the primary mailbox to PST](https://www.cigatisolutions.com/blog/export-primary-mailbox-to-pst/).

## Manual method: export PST to CSV with classic Outlook

The Outlook wizard is a reasonable choice when you have classic Outlook installed and need to export a small number of folders. If the PST is not already visible in Outlook, open it first.

1. In classic Outlook, select **File > Open & Export > Open Outlook Data File**.
2. Browse to the PST and open it. Its folders should appear in the folder pane.
3. Select **File > Open & Export > Import/Export**.
4. Choose **Export to a file**, then select **Next**.
5. Choose **Comma Separated Values**, then select **Next**.
6. Select the folder to export. If the wizard offers an option to include subfolders, use it only if those folders are in scope and you have confirmed the expected output.
7. Select **Browse**, choose a secure destination, and enter a file name.
8. Confirm the destination and field-mapping or export prompts, if shown, then select **Finish** to start the export.

Wizard labels and available options can vary by Outlook version. Export a small test folder first, then open the resulting CSV to confirm that the expected columns and records are present. If you need additional folders, repeat the process for each folder that the wizard does not include in the first export.

### How to export contacts from Outlook to CSV

To **export contacts from Outlook to CSV**, select the Contacts folder in the PST when you reach the folder-selection step. Selecting Inbox instead exports email-related records, not contact records. Check the exported columns for the fields your receiving system expects; different applications may use different names or formats for similar contact fields.

New Outlook uses a separate workflow: open **People**, choose **Manage contacts > Export contacts**, select the relevant folder, and export. The resulting file is saved to Downloads. This exports contacts available in New Outlook; it is not a substitute for opening and exporting contacts from a PST stored on your computer.

If Excel displays garbled characters, import the file using **Data > From Text/CSV**, choose an encoding that renders the names correctly, and save a UTF-8 CSV copy if that format is suitable for the destination system. Always check a few names that use accented or non-Latin characters before handing off the file.

## Outlook PST to CSV wizard: practical limitations

Outlook’s wizard has the advantage of being included with classic Outlook, but it can take extra time for larger jobs:

- **Folder-by-folder work:** The wizard asks you to select a folder. Depending on the version and available subfolder option, additional folders may need separate exports.
- **Repeated exports:** If you have several PST files and many in-scope folders, you may need to repeat the export and then consolidate the resulting CSV files.
- **Outlook dependency:** The built-in workflow requires classic Outlook. New Outlook does not provide the same PST Import/Export wizard.
- **Attachment and formatting limits:** CSV is a text table, not an email archive. It does not preserve message formatting or embed attachments.
- **Cleanup and validation:** Duplicate handling and cross-file reconciliation may require additional review in Excel or another tool.

For one or two folders, these limits may be manageable. For a migration inventory or audit involving many files, a bulk workflow can reduce repetitive selection and export steps.

## Convert PST files to CSV in bulk with a PST converter

The Cigati PST Converter supports adding multiple PST files or selecting a folder of PST files without requiring Outlook to be installed, according to the product workflow. It lets users preview mailbox items, choose an export format, and configure available filters before export. This can be useful when a team needs to export selected email or contact data from multiple PSTs in one job.

### Quick steps to convert PST to CSV

1. Open the converter and add files with **Select File(s)** or choose a folder with **Select Folder**.
2. Review the added PST files, then select **Proceed**.
3. Preview the mailbox and select the folders or items required for the job.
4. Choose **CSV** under **Export File Format**.
5. Set any required date-range, output, attachment, or duplicate-handling options available in the application.
6. Choose an output location with appropriate access controls, then select **Start Export**.
7. Open a sample output file and compare its records with the source before processing or handing off the full batch.

For the precise interface and current settings, consult the [PST Converter software guide](https://www.cigatisolutions.com/pst-converter/how-it-works.html). If your workflow is specifically moving mail to Gmail, see our guide to [converting PST data for Gmail](https://www.cigatisolutions.com/blog/import-pst-to-gmail/).

### Features to review before a bulk export

| Feature | Why it matters |
|---|---|
| Mailbox preview | Helps confirm the correct PST and folders are selected before export. |
| Bulk PST selection | Lets you add multiple PST files or a directory instead of repeating the add-file step for each one. |
| Date-range filtering | Limits the export to a defined period when only certain messages are in scope. |
| Duplicate detection | Can help identify matching email items; review the selected matching criteria and results before excluding records. |
| Attachment options | Attachments may be exported separately, merged, or excluded, depending on the available setting. They are not embedded in CSV rows. |
| Multiple output formats | The product lists formats including MBOX, PST, PDF, EML, MSG, DOCX, PNG, ICS, VCF, CSV, MD, and JSON. Select the format that matches the next step in your workflow. |

Do not assume every setting applies to every item type or export format. Test the options you plan to use on a copy or a small, representative PST first.

## Manual method vs. bulk conversion

| Requirement | Classic Outlook wizard | Dedicated PST converter |
|---|---|---|
| Outlook installation | Classic Outlook is required for the PST Import/Export wizard | The product workflow is designed to read PST files without Outlook |
| Typical scope | A selected folder per export; subfolder behavior depends on wizard options | Multiple PST files or a folder can be added for a batch |
| Attachments | Not included as CSV content | May offer separate attachment export options |
| Duplicate handling | Usually requires manual review or separate cleanup | May include duplicate detection; check criteria and results |
| Cost | Included with Outlook, subject to your Microsoft license | The vendor advertises a free demo limited to 50 items per folder and a paid full license; confirm current terms with the vendor |

Choose the Outlook wizard when the job is small and you already use classic Outlook. Consider a dedicated tool when repeated, multi-file exports and preview or filtering controls are important. In either case, check the result against the source rather than assuming a successful export means every required item was included.

## Checks before handing over the CSV

A CSV can be easy to share—and easy to expose—so validate the output before sending it to another team or importing it into a system.

- **Compare counts:** Reconcile the number of exported records with the source folders, accounting for any date range, selected folders, or duplicate filters. Use Excel’s row count or a table rather than counting physical text lines; quoted fields can contain line breaks.
- **Review representative rows:** Check sender, recipient, subject, dates, contact details, and any required identifiers.
- **Check character encoding:** Spot-check names and subjects containing non-English characters, particularly if the file will be opened by a different application.
- **Watch spreadsheet limits:** Excel worksheets support up to 1,048,576 rows. If an export approaches that limit, split it into appropriately scoped batches and verify each output.
- **Protect the output:** Store the file in an access-controlled location, share only with authorized recipients, and remove unnecessary copies according to your retention policy.
- **Record the settings:** For recurring exports, document the source PSTs, folders, date range, duplicate criteria, and output format so another technician can reproduce the process.

If the required destination is another mail archive rather than a spreadsheet, CSV may not be the right format. For example, see how to [convert PST files to MBOX](https://www.cigatisolutions.com/blog/convert-pst-files-to-mbox/) or [convert PST files to MSG](https://www.cigatisolutions.com/blog/converts-pst-to-msg/).

## Example: preparing PST data for an audit

Suppose an administrator needs an inventory of messages from several staff PST files for an internal audit. With the Outlook wizard, the administrator may have to repeat folder selection and export for each PST and then reconcile the separate CSV files. With a bulk converter, the administrator can add the in-scope PSTs together, preview the folders, apply the approved date range and duplicate criteria, and export the selected email details to CSV.

The important control is the review step: compare the output against expected folder counts, confirm that the intended fields are present, and retain the original PSTs. The CSV supports sorting and analysis in Excel; it should not be treated as a complete evidentiary copy of the original mailbox.

## Conclusion

Converting a small PST export to CSV is manageable with classic Outlook’s Import/Export wizard, one folder at a time. When a job involves multiple PST files, a dedicated converter can make the selection and export process more efficient by supporting batch input, mailbox preview, and available filters. Before sharing the results, validate record counts and character encoding, secure the CSV, and keep the original PST files. If contacts are the goal, select the Contacts folder and confirm that the exported fields match the receiving system.

## Frequently asked questions

### How can I convert PST to CSV without installing Microsoft Outlook?

Use a PST conversion tool that reads PST files directly and supports CSV output. Add the PST, select the required mailbox folder, choose CSV, and export. Verify that the tool supports your file’s password or protection state before starting.

### How do I convert multiple PST files to CSV in bulk?

In a bulk converter, use its file-selection or folder-selection option to add the PSTs, choose the required folders and CSV as the output format, set any needed filters, then start the export. Review a sample output and reconcile counts before using the complete batch.

### How can I export contacts from an Outlook PST to CSV for Excel or a CRM?

Open the PST in classic Outlook and select its Contacts folder in the Import/Export wizard, or load the PST into a converter and select Contacts. Export to CSV, then check that the column names, phone numbers, email addresses, and character encoding work for Excel or the target CRM.

### Can I convert only selected emails instead of exporting the whole PST?

Yes. Select only the relevant folders or items if the export tool supports selection. You can also use a date-range filter when available. Confirm that the filter has not excluded records required for the review.

### What email details are extracted when converting PST files to CSV?

Available columns depend on the tool and export settings. They may include sender, recipient, subject, date, message ID, folder name, and other email attributes. Check the field list and inspect the output before relying on it.

### Can I convert large PST files to CSV without losing email information?

A converter can export selected fields from large PST files, but CSV cannot preserve all email information. It does not retain original formatting, attachments, or the PST’s folder hierarchy. Keep the PST as the source copy, and consider splitting very large exports into manageable batches.

### Can I filter PST emails by date before exporting to CSV?

Some converters provide a date-range filter. Enable it, set the start and end dates, and check a few exported records to confirm how the selected date field and time zone are handled.

### Is it possible to remove duplicate emails while converting PST to CSV?

Some converters offer duplicate detection. Review the available matching fields and understand whether matching items will be skipped or reported. Keep a source copy and validate the result, especially when messages that look alike may still be distinct records.

### Can I convert password-protected or corrupted PST files to CSV?

Requirements vary by tool. A password-protected PST may need to be unlocked or supplied with its password. A corrupted PST may require repair before conversion; do not assume a converter will repair it. Test the file and confirm the vendor’s current support guidance before processing a production mailbox.
