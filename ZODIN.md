# Import program
Use sa38 > ZODIN or Transaction ZODIN.
# Selection
![Screenshot ZODIN](https://github.com/71tech/ODIN/blob/main/img/Screenshot.png?raw=true)
## Path file local
Choose a file from your PC, allowed types: xls, xlsx, xlsm, csv.
## Path file server
Choose a file from your SAP application server, allowed types: xls, xlsx, xlsm, csv.
## Path file server backup
Specify a file path on your SAP application server, if you want a file from the server to be moved after successful processing.
## Force batch mode
If "force batch mode" is ticked, the input file will be posted directly without further prompt (live run). 
If "force batch mode" is unticked, at first a test run will be performed and a simulation result list will be displayed. The user then must push the button "Post" for a live run.
## Skip rows
If your input file contain lines (at the beginning of the document) that should be ignored, specify the number of these lines here. Note that the heading line that contains the field names may not be ignored.
## Parameters relevant only for csv files
Seperator, Delimiter, Thousands separator, Decimal separator.

