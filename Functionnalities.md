# Main functionalities availables
[Open](./Functionnalities#open)

[Add/delete](./Functionnalities#add/delete)

[Save](./Functionnalities#save)


## Open
### Extract header
In the NetCDF menu, select "Open","Extract header". It only opens the ncfile header in Excel : definition of the variables, dimensions and variables.

### Open entire file
In the NetCDF menu, select "Open", "Open entire file" , then browse to choose the NetCDF file you want to open. DON'T TRY TO USE THE NATIVE EXCEL "OPEN FILE" MENU, IT JUST WON'T WORK! 

### Open file subset
This functionnality is useful for big files with large dimensions or a lot of variables, which can be slow to open.

In the NetCDF menu, select «Open», "Open file subset", browse to the desired NetCDF file and select the variables you want to read. 

It is possible to select a slice of dimensions. Instead of reading the whole [1,N] dimension, with N the length of dimension, you can choose to read the [m1,m2] slice of the dimension for all the variables using this dimension.

### Open file subset
This functionnality is useful for big files with large dimensions or a lot of variables, which can be slow to open.

In the NetCDF menu, select «Open», "Open file subset" , browse to the desired nc file and select the variables you want to read. 

It is also possible to select a slice of a dimension. Instead of reading the whole [1,N] dimension, with N the length of dimension. It will load the [m1,m2] slice of the dimension for all the variables using this dimension.

### Filter file
In the NetCDF menu, select «Open», "Filter file", browse to the desired NetCDF file and select the variables you want to read. 

Then choose the dimension you want to filter. For all the 1D variables using the dimension, or the 2D variables of characters, you can define a value you want to match. Only the indices of the dimension where the variable match the defined value will be loaded. You can use different variables to define the filter.

Then select the variables you want to load in Excel (not necessarily the variables using the filtered dimension).
The variables using the filtered dimension will be loaded in Excel only for the indices matching the filter.

NB: this filter function does not enables you to save the modifications done in Excel in the NetCDF file you have loaded.

## Add/delete 
### New Empty file
You can create an empty Workbook, respecting the NetCDF representation. 
In the NetCDF menu, select «Add/delete», "New empty file". 

You can then complete the file by adding variables and dimensions.

### Add new dimension 
In the NetCDF menu, select «Add/delete», "Add New dimension". Then you define the length and the name of the dimension. It will appear on the NC_info header sheet.

You can use it with an existing NetCDF file you have loaded in Excel or with an empty file you have created.

### Add new variable 
In the NetCDF menu, select «Add/delete», "Add New dimension". 
Select the type of the variable, enter a name for the variable, and select dimensions defining the variable.
For character variable, the last dimension is the length of the string. 

The new variable will appear in the NC_info header sheet, and in the data sheets,  with yellow empty cells corresponding to the cells expecting you to fill data values.

You can use it with an existing NetCDF file you have loaded in Excel or with an empty file you have created.

### Delete variable/dimension
In the NetCDF menu, select «Add/delete», "delete  dimension" or "delete variable".
It deletes selected variable or dimension in the Excel workbook.

## Save 
## Create a New file
In the NetCDF menu, select «Save», "Create a new file" and chose the emplacement of the file you want to create.

NB : if you have loaded a subset of NetCDF file (subset of variables or shorten dimension) in Excel, the
new file will only content the information loaded in Excel. So if you save at the emplacement of the loaded NetCDF file, you will loose information.


## Save in an existing file.
This function is useful if you want to modify a big file without loading all the file in Excel.
In the NetCDF menu, select «Save», "Add/update variables into an existing file".
No emplacement will be asked. 

NB :
* If you have loaded slice dimensions, the dimensions in the NetCDF wh. Only the slice loaded part will be modified in the NetCDF.
* If you have not loaded all variables in Excel, the variables that have not been loaded in Excel will remain unchanged in NetCDF.
* New variables and new dimensions added in Excel will be added in NetCDF. 
* Variables or dimensions deleted in Excel WILL NOT BE DELETED in NetCDF (not authorized by the format).


##Known limitations and problems
* Rounding errors may occur with data stored as floating point values.
* Character strings : in Excel, strings are written in the cells of the spreadsheet with double quotes and are of a fixed length (strings are completed with blanks if necessary). 