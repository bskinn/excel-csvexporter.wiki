# Usage

To load the CSV Exporter tool, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> with Excel active. 

[![CSV Exporter Initial View](https://i.imgur.com/d7nVmJ2t.png)](https://i.imgur.com/d7nVmJ2.png)  
<sub><strong><em>Default View</em></strong>  
<em>Click any image for a larger version, if available.</em></sub>

To indicate the desired output folder, click `Select`, browse to the folder, and click `Select` in the picker dialog (here, choosing `C:\`).

[![Folder Picker](http://i.imgur.com/Lg592rHt.png)](http://i.imgur.com/Lg592rH.png)  
<sub><strong><em>Folder Picker Dialog</em></strong></sub>

Enter the output file name, the [number format](https://support.office.com/en-us/article/Number-format-codes-5026bbd6-04bc-48cd-bf33-80f18b4eae68), and the field separator, indicate append or overwrite, and set any desired options.  For the 'General' number format, generally the code `@` works satisfactorily. For the header row configuration, the `From` value can be left blank to indicate row 1.

Select the desired range to export to the indicated file.

[![Exporting a range](https://i.imgur.com/KwVpjF7t.png)](https://i.imgur.com/KwVpjF7.png)  
<sub><strong><em>Exporting a Range</em></strong></sub>

Click `Export`.

### Notes 

The dialog box for the tool is [modeless](https://msdn.microsoft.com/en-us/library/aa263470(v=vs.60).aspx), so you can leave it open while navigating worksheets and/or opening new workbooks in order to find the data to export.

Alternatively, as long as Excel remains open and no uncaught errors occur, the dialog stays in memory even after being closed. Thus, it will remember the folder, filename, and other settings when it's reopened with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd>.
