A set of jupyter notebooks to add topography and elevation data to the vtk output of an EMagPy inversion of EMI data.
The process is converting the vtk file into a numpy array, then adding the elevation from the dem to the z coordinate in each location point in the array,
then plotting the numpy array as a 3d model.
The vtk and DEM files are provided, and the notebooksa re ordered as follows: EMI_vtk_conversion, Elev_to_EMI_data, then emi_elev_plotting.
These notebooks are intended to be a walkthrough of the process, and are intended to be modified by others to perform the same data enrichment on their own data sets.
