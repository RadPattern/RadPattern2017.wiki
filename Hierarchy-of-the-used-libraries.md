**3.2.3 Hierarchy of the used libraries**

Several libraries were written to perform the above functions. The diagram below shows the hierarchy of the libraries and the following sections describes the levels.

<p align "center">
[[/images/hierachy.png]]

Figure 7: Hierarchy of the used libraries

**1. struct.h**

This struct contains the structs used in this project. the structs are Parameters, displacement and radiation_pattern. This library is at the base of the project.

**2. error_check.cpp/h**

Error_check.cpp/h contains all the functions that are used to check for errors in the program. Some of the error check is for the reasonability of the parameters in the parameter.in file, grid points, consistency of the length calculated with the time steps and total time etc. This library is at the same level as the struct.h.

**3. read_in.cpp/h**

This library contains all the functions used to open, read, print all the parameters to a log file and the screen (terminal), and store the parameters to a parameter structure. This is the next level in the hierarchy of the libraries.

**4. init_time.cpp/h**

This is used to generate a time series used in the program using the time step and total time specified by the user. This library is at the same level with the read_in libraries and they have access to the struct and error_check libraries.

**5. guassian.cpp/h**

The next level in the hierarchy of the libraries are guassian and the cart_2_sph libraries. The guassian library generates the guassian function used as the source time function.

**6. cart_2_sph.cpp/h**

This library at teh same level as the guassian  library. It contains functions that are used to convert grid points from Cartesian to spherical coordinate.

**7. compute_displ.cpp/h**

This library is at the next level in the hierarchy. It contains functions used to compute the displacements for the different types of waves .i.e. P, SH and SV waves. The output will be stored in a displacement structure.

**8. radiation.cpp/h**

This library is at the same level with the compute_displ library. It contains functions used to determine the radiation pattern for different wave types. The results are written in a radiation_pattern structure.

**9. write_2_file.cpp/h**

This library is at the next level in the hierarchy. It contains functions used to write the results from the dispalcement and radiation pattern to file. The name of the file is specified by the user in the parameter.in file.

**10. main.cpp**

This is at the top of the libraries. It contains the body of the code that calls all the libraries and use the parameter.in as in input.



[Back to the structure of the code](https://github.com/RadPattern/RadPattern2017/wiki/The-structure-of-the-Code)

[**Back to homepage**](https://github.com/RadPattern/RadPattern2017/wiki)