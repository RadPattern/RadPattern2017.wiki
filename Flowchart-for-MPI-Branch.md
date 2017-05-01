<p align "center">
[[/images/flow_chart_MPI.png]]

<p align "center">
[[/images/processors_MPI.png]]


<p align "center">
[[/images/grid_MPI.png]]


<p align "center">
[[/images/loop_MPI.png]]




The components of the flowchart is presented below:



1.	**Read in parameters.in file**

The first is thing is to read in the parameters necessary for the code via a parameter.in file. The code automatically writes the inputted parameters into a log file and stores them into a parameter struct. This struct will be used in the subsequent functions. The log file produced at this stage should be the same as the parameter.in file if the code successfully read in the parameters. A timer will start. 

2.	**Input waveform**

The next thing is to generate a Gaussian function using the time step and total time inputted in the parameter.in file. The Gaussian function is used as a source time function at the hypocenter. The derivative of the function is also calculated here and will be used in the displacement equations.

3.	**Mesh generation**

The grid parameters i.e. x, y, dx and dy are used to create a mesh of the domain. The grid centers are formulated in Cartesian coordinate but they are not stored. 

4.	**Loop over the number of the grid centers**

a.	Convert the Cartesian to spherical coordinate i.e. (x, y, z) to (r, theta, phi).

b.	Determine Radiation Pattern using the discussed equations.

c.	Determine the displacements.

d.	Write the radiation pattern and displacements at respective coordinates in the output file.

5.	**Close the output, log files and stop the timer**

6.	**Stop the program**




[Back to the structure of the code](https://github.com/RadPattern/RadPattern2017/wiki/The-structure-of-the-Code)

[**Back to homepage**](https://github.com/RadPattern/RadPattern2017/wiki)