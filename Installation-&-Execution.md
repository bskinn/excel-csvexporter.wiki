## Installation

Install as with any other Excel add-in (images shown are from Win7 and Excel 2013; click any image for a larger version):

1. Download `CSVExporter.xlam` (see [Releases](https://github.com/bskinn/excel-csvexporter/releases))

1. Save to `%USERPROFILE%\AppData\Roaming\Microsoft\AddIns`

1. Open Excel

1. Click `File > Options`  
    [!['File > Options' screenshot](http://i.imgur.com/crqNjYrt.png)](http://i.imgur.com/crqNjYr.png)

1. Select the `Add-Ins` pane  
    [!['Add-Ins pane' screenshot](http://i.imgur.com/QefJik0t.png)](http://i.imgur.com/QefJik0.png)

1. At the bottom of the dialog, in `Manage:` select `Excel Add-ins` and click `Go...`  
    [!['Add-Ins pane' screenshot](http://i.imgur.com/iXjbgiSm.png)](http://i.imgur.com/iXjbgiS.png)

1. Check the box next to `CSV Exporter` and click `OK`  
    [!['Add-Ins pane' screenshot](http://i.imgur.com/6mTp5jTm.png)](http://i.imgur.com/6mTp5jT.png)


## (Optional) Launch Button in Ribbon

If you would prefer to be able to launch CSV Exporter by clicking a button in the Ribbon, or if the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> keystroke combination is misbehaving, follow these steps as well:

1. First, open the `Customize Ribbon` pane of the `Excel Options` dialog.

    a. I usually reach it by dropping down the options menu for the Quick Access Toolbar and selecting `More Commands...` ...  
        [!['Customize Quick Access Toolbar' screenshot](http://i.imgur.com/mm2eA2Km.png)](http://i.imgur.com/mm2eA2K.png)

    b. ... and then selecting `Customize Ribbon` on the left.  
        [!['Select Customize Ribbon' screenshot](http://i.imgur.com/WdU9UaTm.png)](http://i.imgur.com/WdU9UaT.png)

1. Ensure `Main Tabs` is selected in `Customize the Ribbon` and `Home` is selected within `Main Tabs`, then click `New Group`.  
    [!['Creating new group' screenshot](http://i.imgur.com/T3rMgGZm.png)](http://i.imgur.com/T3rMgGZ.png)

1. Select the newly created group and click `Rename...`.  
    [!['Renaming new group' screenshot](http://i.imgur.com/IzwZhDkm.png)](http://i.imgur.com/IzwZhDk.png)

1. Choose a suitable symbol and revise the `Display name` to read "CSV Exporter".  
    [!['Configuring new group' screenshot](http://i.imgur.com/8A1tfrVm.png)](http://i.imgur.com/8A1tfrV.png)

1. Select `Macros` from the `Choose commands from` drop-down, then find and select the `showCSVExporterForm` macro (for v1.2.1 or later), or the `showForm` macro (for v1.2.0 or earlier).  
&nbsp;  
Then, after making sure the "CSV Exporter" group remains selected, click `Add >>`.  
    [!['Adding CSV app macro command' screenshot](http://i.imgur.com/9nC9TAsm.png)](http://i.imgur.com/9nC9TAs.png)

1. Select the newly-added `showCSVExporterForm` (or `showForm`) macro entry and click `Rename...`.  
    [!['Renaming CSV app macro command' screenshot](http://i.imgur.com/hmw5yOTm.png)](http://i.imgur.com/hmw5yOT.png)

1. Choose a suitable symbol and revise the `Display name` to read "Launch".  
    [!['Configuring new macro command' screenshot](http://i.imgur.com/FzI7hXHm.png)](http://i.imgur.com/FzI7hXH.png)

1. Click `OK` to close the options dialog.

A launch button for CSV Exporter should now appear at the far right of the `Home` Ribbon:

[!['New launch button' screenshot](http://i.imgur.com/E79xlOdm.png)](http://i.imgur.com/E79xlOd.png)


## Execution

Load CSV Exporter within Excel by pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd>, or by clicking the custom Ribbon button created via the above steps.