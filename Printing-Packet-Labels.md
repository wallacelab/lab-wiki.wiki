Packet labels for seeds (for planting, storage, etc.) are printed on label sheets. These are best made by using Word's mail-merge feature, which requires two steps:

# Step 1 (easy): Make a spreadsheet

1. Create an Excel spreadsheet containing all the data you need in a single sheet. Make sure the first (header) row contains reasonable names for each column.
2. Save the spreadsheet somewhere you can find it easily.

# Step 2 (hard): Do mail merge

Mail-merge in Word is unfortunately complex and fiddly. These instructions were tested on Word 365 in April 2026; if they stop working, please update.

1. Open a new Word document.
2. Click on the `Mailings` tab, then `Start Mail Merge` -> `Labels`
3. Set the "Label vendor" dropdown to "Avery US Letter" (or whichever brand you're using) and select the right version, then hit `OK`
    * _This will set up the page with label slots. You can't see them, though if you select the whole page you'll see the slots for them_
    * _We often use Avery 5160 Address Labels_
4. Still under `Mailings` tab, click `Select Recipients` -> `Use an existing list`
5. Navigate to the Excel file you saves earlier and select it. Hit `Open`, select the appropriate sheet from that document, and hit `OK`
    * _The page now fills with `<<Next Record>>` text in each address spot_
6. Still under `Mailings` tab, click `Insert Merge Field` to insert the fields you want from the Excel file. Format them as you like (bold, font size, centering, etc.)
7. Still under `Mailings` tab, click `Update Labels` to propagate the above formatting to all labels
    * _`Update Labels` basically propagates the formatting from the first label to all the other ones, so you can keep tweaking that one and using this button to keep propagating the formatting_
8. Still under `Mailings` tab, click `Finish & Merge`-> `Print Documents` to fill the labels with the actual data you want to print. (It will ask you which records to print; just select `All`)
    * _Tip: Print it to a PDF so you can confirm it looks right before actually printing_
    * _If you instead do `Finish & Merge`-> `Edit Individual Documents`, it will fill the labels with data, but you will lose their link to the database and your ability to use `Update Labels` to propagate formatting. Really only useful if there are specific tweaks you want to do, since this destroys your ability to use this template again in the future_

# Step 3 (Easy): Print

1. Load labels into your laser printer of choice. (**NOT** inkjet; we don't want them dissolving if they get wet)
2. Print as normal
3. Affix to appropriate seed packets

