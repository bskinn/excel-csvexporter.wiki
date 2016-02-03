# Usage

To load the CSV Exporter tool, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> with Excel active. 

[![CSV Exporter Initial View](http://i.imgur.com/xObO2n8t.png)](http://i.imgur.com/xObO2n8.png)  
<sub><strong><em>Default View</em></strong>  
<em>Click any image for a larger version, if available.</em></sub>

To indicate the desired output folder, click `Select`, browse to the folder, and click `Select` in the picker dialog (here, choosing `C:\`).

[![Folder Picker](http://i.imgur.com/Lg592rHt.png)](http://i.imgur.com/Lg592rH.png)  
<sub><strong><em>Folder Picker Dialog</em></strong></sub>

<strong><em>---Begin draft content---</em></strong>

*Enter filename*

*Choose number format and delimiter*

*Select append or overwrite*

*Select the desired range to output in a worksheet*

*Click `Export`*

<strong><em>---End draft content---</em></strong>

### Notes 

The dialog box for the tool is [modeless](https://msdn.microsoft.com/en-us/library/aa263470(v=vs.60).aspx), so you can leave it open while navigating worksheets and/or opening new workbooks in order to find the data to export.

Alternatively, as long as Excel remains open and no uncaught errors occur, the dialog stays in memory even when it's been closed. Thus, it will remember the folder, filename, and other settings when it's reopened with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd>.