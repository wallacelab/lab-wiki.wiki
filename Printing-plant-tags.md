In the field, we use [Gempler's loop-lock laser-strip tags](https://gemplers.com/products/laser-strip-loop-lock-tags-11-quot-x-1-quot) (items # 151062-151067, depending on color) to tag plants. As with [packet labels](https://github.com/wallacelab/lab-wiki/wiki/Printing-Packet-Labels), this is easiest done with a Mail Merge.


# Step 1 (easy): Make a spreadsheet

1. Create an Excel spreadsheet containing all the data you need in a single sheet. Make sure the first (header) row contains reasonable names for each column.
    * _For plant tags, the relevant data are usually the plot ID, plot number, and plant/variety name_
2. Save the spreadsheet somewhere you can find it easily.

# Step 2 (hard): Do mail merge

## Option A: Making a new template

Mail-merge in Word is unfortunately complex and fiddly. These instructions were tested on Word 365 in April 2026; if they stop working, please update.

1. Open a new Word document.
1. Click on the `Mailings` tab, then `Start Mail Merge` -> `Labels`
1. If you've not done this before, you'll need to set up a new label template. Click "New Label" down at the bottom and then:

    1. Give the label an informative name (e.g., "Gempler's Loop-lock plant tag")
    1. Set the page size (bottom dropdown) to "Letter landscape"
    1. (left column options) Set the top margin to 0.25", side margin to 4" and vertical pitch to 1". (Ignore horizontal pitch)
    1. (right column options) Set the label height to 1", label width to 6.25", number across to 1, and number down to 8
    1. The final dialog should look like the image to the right. Hit OK.

<img width="376" height="436" alt="Custom label settings for Gempler loop-lock labels" align="right" src="https://github.com/user-attachments/assets/1e429487-993f-472f-9a50-59140836ee8c" /> 

4. You should see the custom label under "Other/Custom" vendors in the dropdown. Click it and then OK to select the custom label template.
1. Still under `Mailings` tab, click `Select Recipients` -> `Use an existing list`
1. Navigate to the Excel file you saved earlier and select it. Hit `Open`, select the appropriate sheet from that document, and hit `OK`
    * _The page now fills with `<<Next Record>>` text in each address spot_
1. Still under `Mailings` tab, click `Insert Merge Field` to insert the fields you want from the Excel file. Format them as you like (bold, font size, centering, etc.)
1. Still under `Mailings` tab, click `Update Labels` to propagate the above formatting to all labels
    * _`Update Labels` basically propagates the formatting from the first label to all the other ones, so you can keep tweaking that one and using this button to keep propagating the formatting_


## Option B: Updating an existing template

If you have an existing template, this is much easier:
1. Open your existing template
1. Under the `Mailings` tab, select `Select Recipients` -> `Use an existing list`
1. Select the Excel spreadsheet that has the data you want, then it will ask which sheet to use. Select the appropriate one and hit "Okay"
    * Be sure the column headings are the same as the fields in the template. If not, you can use the `Insert Merge Field` button to add the new fields. (And simply delete the old ones.)

## Finalizing the labels

1. Still under `Mailings` tab, click `Finish & Merge`-> `Print Documents` to fill the labels with the actual data you want to print. (It will ask you which records to print; just select `All`)
    * _There is a `Preview Results` button you can toggle to see what the first page will look like formatted before printing it_
    * _Tip: Print it to a PDF so you can confirm it looks right before actually printing_
    * _If you instead do `Finish & Merge`-> `Edit Individual Documents`, it will fill the labels with data, but you will lose their link to the database and your ability to use `Update Labels` to propagate formatting. Really only useful if there are specific tweaks you want to do, since this destroys your ability to use this template again in the future_

# Step 3 (Easy): Print

1. Load labels into your laser printer of choice. (**NOT** inkjet; Gempler's labels are specifically meant to have the toner heat-fused onto them. Inkjet will just rub right off and/or dissolve in the first rain.)
2. Print by feeding the sheet into the printer.
    * _NOTE: Past lab members have had difficulty feeding in stacks of sheets. Sometimes the best they've been able to do is print one page at a time._
3. Rip apart and staple around plant stalks. Tags should be loosely looped around the stalk and stapled, NOT pulled through the tag holes or pulled tight.

# Note on tag colors

We keep several colors of tags on hand to help differentiate plots and experiments in the field. Please switch to a new color tag for different experiments, or as it will help people remember needed details in the field (e.g., self- versus sib-pollinated plots)

Also, for two-row plots, we usully only print 1 tag and put it on the leftmost plant.