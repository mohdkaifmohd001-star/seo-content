---
title: "Convert PST to CSV with Bulk Conversion for IT Support and Migration Teams"
meta_title: "Convert PST to CSV: Bulk Emails & Outlook Contacts"
meta_description: "Export PST contacts with classic Outlook, or batch-convert email fields to CSV with a PST converter. Compare methods, check encoding, and verify results."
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

**Quick answer:** To export contacts from a PST, open it in classic Outlook and use **File > Open & Export > Import/Export > Export to a file > Comma Separated Values**, then select its Contacts folder. For email messages or multiple PSTs, use a converter that reads PST files and exports email fields to CSV; Microsoft’s documented Outlook CSV workflow is for contacts, not a dependable email-to-CSV method. Keep the PST as the source copy.

A PST stores Outlook items in a mailbox folder structure. CSV is a plain-text table, so it can make selected fields easier to sort in Excel but does not preserve the complete mailbox. The [Cigati PST Converter](https://www.cigatisolutions.com/pst-converter/) advertises batch PST conversion, mailbox preview, date filtering, duplicate detection, and CSV export. Check the product guide and test the required fields on a sample before processing a production archive.

| Your goal | Recommended route | Key limitation |
|---|---|---|
| Export contacts from one PST using classic Outlook | Outlook’s built-in CSV wizard | Select the PST’s Contacts folder; review field mapping and encoding. |
| Export email messages or process several PSTs | A PST reader/converter that explicitly supports email-to-CSV and batch input | Verify the output columns, attachment handling, limits, and privacy terms before use. |
| Preserve complete messages, attachments, or folder structure | Keep the PST or choose an email/archive format designed for those items | CSV is a selected-field report, not a mailbox archive. |

For the Outlook contact workflow, see [Microsoft’s instructions for exporting contacts](https://support.microsoft.com/en-us/outlook/people/import-or-export-contacts-in-outlook-using-a-csv-file). The article below separates that documented workflow from email extraction so you can choose the right method.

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

## Export contacts from a PST to CSV with classic Outlook

Classic Outlook’s built-in Import/Export wizard is suitable for a contact handoff when the PST is accessible in Outlook. Microsoft’s current instructions describe exporting a Contacts folder to CSV; do not rely on this contact workflow to turn email messages into a CSV report. If your requirement is email fields such as sender, subject, and date, use the bulk-conversion method below and confirm the converter supports those message fields.

1. In classic Outlook, select **File > Open & Export > Open Outlook Data File** and open the PST. If it is already listed in Outlook, skip this step.
2. Select **File > Open & Export > Import/Export**.
3. Choose **Export to a file**, then select **Next**.
4. Choose **Comma Separated Values**, then select **Next**.
5. In the folder list, select the PST’s **Contacts** folder, then select **Next**.
6. Choose **Browse**, select a secure destination, and enter a file name. Confirm the destination and select **Next**.
7. If you need specific contact columns or a particular column order, select **Map Custom Fields** and review the mapping.
8. Select **Finish** to start the export. Find the CSV and check a few records and fields before importing it elsewhere.

Microsoft notes that the classic Outlook wizard exports one Contacts folder at a time. Steps and labels differ by Outlook version. For New Outlook, use **People > Manage contacts > Export contacts** and choose a folder. That workflow exports contacts already available in New Outlook; it does not read a local PST on its own. See Microsoft’s [Outlook CSV guidance](https://support.microsoft.com/en-us/outlook/people/import-or-export-contacts-in-outlook-using-a-csv-file) for current version-specific instructions.

If Excel displays garbled characters, use **Data > From Text/CSV** and choose an encoding that renders the names correctly. Microsoft recommends UTF-8 for best results when importing CSV contacts into New Outlook. Check accented and non-Latin names before handing off the file.

## Outlook PST to CSV wizard: practical limitations

The built-in Outlook CSV wizard is documented by Microsoft as a contact-export workflow. It can be a good fit for a small contact handoff, but it is not the right recommendation for extracting email messages from PST files. Keep these distinctions in mind:

- **Contacts:** Select the Contacts folder and review custom field mapping. The wizard exports one folder at a time.
- **Email messages:** Do not assume the contact-export instructions will create a useful CSV of Inbox or Sent Items messages. Use a PST reader that explicitly supports exporting email items and verify the resulting fields.
- **Outlook version:** Classic Outlook has the documented Import/Export wizard. New Outlook’s People export handles contacts available in New Outlook; it does not independently read a local PST.
- **Mailbox fidelity:** CSV does not embed attachments or retain original message formatting and the complete PST hierarchy.
- **Multiple files:** Repeating contact exports across PST files creates extra consolidation and reconciliation work.

For a few contacts, Outlook is often sufficient. For email-message fields or multi-file jobs, select a tool based on the exact item types and output fields you need.

## Convert PST files to CSV in bulk with a PST converter

The Cigati PST Converter product page states that the software can process multiple PST files without Outlook, preview mailbox data, and export email data to CSV. Its product guide describes date-range filtering and duplicate controls. These are vendor-described capabilities, so confirm the current version supports the item types and fields your job requires. The product page also says the converter supports healthy PST files and directs users with corrupted or inaccessible files to a separate repair tool; do not treat conversion and repair as the same operation.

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
| Typical scope | A Contacts folder per export, as documented by Microsoft | Product page advertises multiple PSTs and email CSV export |
| Email messages | Do not use the documented contact-export workflow as an email-to-CSV method | Product page lists an “Extract All Emails in CSV” feature; verify needed fields in a test |
| Attachments | CSV does not contain the original attachment files | Product page describes attachment export options; check CSV/attachment behavior for the selected format |
| Duplicate handling | May require separate review when consolidating files | Product page describes duplicate email detection; check criteria and outcomes |
| Cost | Included with Outlook, subject to your Microsoft license | Vendor advertises a demo limited to the first 50 items per folder; confirm current license terms |

Choose the Outlook wizard when the job is small and you already use classic Outlook. Consider a dedicated tool when repeated, multi-file exports and preview or filtering controls are important. In either case, check the result against the source rather than assuming a successful export means every required item was included.

## Checks before handing over the CSV

A CSV can be easy to share—and easy to expose—so validate the output before sending it to another team or importing it into a system.

- **Compare counts:** Reconcile the number of exported records with the source folders, accounting for any date range, selected folders, or duplicate filters. Use Excel’s row count or a table rather than counting physical text lines; quoted fields can contain line breaks.
- **Review representative rows:** Check sender, recipient, subject, dates, contact details, and any required identifiers.
- **Check character encoding:** Spot-check names and subjects containing non-English characters, particularly if the file will be opened by a different application.
- **Watch spreadsheet limits:** An Excel worksheet supports up to 1,048,576 rows. If an export approaches that limit, split it into appropriately scoped batches and verify each output ([Microsoft’s Excel limits](https://support.microsoft.com/en-us/office/excel-specifications-and-limits-1672b34d-7043-467e-8e27-269d656771c3)).
- **Protect the output:** Store the file in an access-controlled location, share only with authorized recipients, and remove unnecessary copies according to your retention policy.
- **Record the settings:** For recurring exports, document the source PSTs, folders, date range, duplicate criteria, and output format so another technician can reproduce the process.

If the required destination is another mail archive rather than a spreadsheet, CSV may not be the right format. For example, see how to [convert PST files to MBOX](https://www.cigatisolutions.com/blog/convert-pst-files-to-mbox/) or [convert PST files to MSG](https://www.cigatisolutions.com/blog/converts-pst-to-msg/).

## Example: preparing PST data for an audit

Suppose an administrator needs an inventory of messages from several staff PST files for an internal audit. Outlook’s documented CSV wizard is intended for contacts, so it is not the email-extraction route. A converter that explicitly supports email-to-CSV can be evaluated on a representative PST: confirm which message fields it exports, whether attachments are separate, and how date and duplicate settings affect counts. Then reconcile a sample before processing the remaining in-scope files.

The important control is the review step: compare the output against expected folder counts, confirm that the intended fields are present, and retain the original PSTs. The CSV supports sorting and analysis in Excel; it should not be treated as a complete evidentiary copy of the original mailbox.

## Conclusion

For contacts, classic Outlook provides a documented CSV export workflow: open the PST, select its Contacts folder, map fields if needed, and verify the file. For email messages or multiple PSTs, use a converter whose current product documentation explicitly confirms email-to-CSV and batch support. CSV stores selected fields, not a complete mailbox. Validate the output, secure the exported data, and retain the original PST files.

## Frequently asked questions

### How can I convert PST to CSV without installing Microsoft Outlook?

Use a tool that explicitly supports direct PST reading and email-to-CSV export, then verify its password and file-state support before starting. Microsoft’s documented Outlook CSV wizard is for contacts; it is not a general email-message export workflow. Keep the original PST and check sample output before relying on the CSV.

### How do I convert multiple PST files to CSV in bulk?

Choose a converter whose current product documentation confirms batch PST input and CSV export for the Outlook item type you need. Add the PSTs, select the relevant items, set any approved filters, and export. Test one representative file first and reconcile counts before running the full batch.

### Can I export email messages from a PST to CSV with Outlook?

Microsoft’s documented Outlook CSV wizard is for exporting contacts, not a reliable email-message-to-CSV workflow. To get email fields such as sender, recipient, subject, and date into a spreadsheet, use a PST reader that explicitly supports email-to-CSV export and verify the columns in a test file.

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

Support varies by tool. Confirm whether it can open the specific password-protected or locked file before conversion. A corrupted or inaccessible PST may need repair first; Cigati’s product page says its converter supports healthy files and refers users to a separate repair product for corrupted or inaccessible files. Work on a copy and verify current vendor guidance before handling production data.
