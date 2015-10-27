# Main functionalities availables
* Open an entire file
* Open a file header only
* Open a subset of variables and/or slice variables with subranges of dimensions.
* Open a subset of variables and/or filter variables with conditions.
* Create a new file
* Add dimensions
* Add variables
* Save in a new file
* Save / add variables in an existing file

# Reading an entire NetCDF file

In the NetCDF menu, select « Open File » , then browse to the desired nc file. DON'T TRY TO USE THE NATIVE EXCEL "OPEN FILE" MENU, IT JUST WON'T WORK! 

# Reading a specific variable or a slice of variable in a NetCDF file

In the NetCDF menu, select « Read Variable » , browse to the desired nc file and select the variable you want to read. It is possible to select a slice of data to be read. 


# Writing a NetCDF file
Important notice : if you make changes to the data in Excel, you should be careful to strictly respect the structure of the Excel workbook, as described in the "NC_Info" tab. In the NetCDF menu, select « Save File » , then browse to the desired location. Known limitations and problems

Rounding errors may occur with data stored as floating point values.
Character strings : in Excel, strings are written in the cells of the spreadsheet with double quotes and are of a fixed length (strings are completed with blanks if necessary). 
