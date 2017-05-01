3.2.2 Flowchart for MPI Version of the code.

<p align "center">
[[/images/flow_chart_MPI.png]]

Figure 5: Flow chart for MPI version









The components of the flowchart is presented below:

1. **Initialization of MPI library**

The first thing in this version of the code is to initialize the MPI library. The MPI library gives us access to the processors in the computer and we can assign different tasks to them. A timer will start here. 


2. **Get size and rank**

Size is the total number of processors requested by the user while rank is the specific number assigned to each processor. The rank of a processor is used to give task to it. In this project, we constrained the number of processors (i.e. size) to be a power of 2. 

3. **Welcome message from the first processor (Rank 0)**

The first task is for the first processor to give a welcome message to the terminal. We also make all the processors to introduce themselves in terms of the ranks out of the size requested for. 

4.  **Read in parameters.in file**

All the processors then read in the parameters necessary for the code via a parameter.in file. Similar to the serial version of the code, the processors automatically writes the inputted parameters into a log file and stores them into a parameter struct. This struct will be used in the subsequent functions.  

5.  **Input waveform**

The next thing all the processors do is to generate a Gaussian function using the time step and total time inputted in the parameter.in file. The Gaussian function is used as a source time function at the hypocenter. The derivative of the function is also calculated here and will be used in the displacement equations.

6.  **Mesh generation**

The figure shows an example of subdividing a domain among four(4) processors. The rank of the processors are 0, 1, 2 and 3. My_xstart, my_xend, my_ystart and my_yend represents the start and end indices along x- and y- direction, respectively.
Length_x and length_y specify the dimension of the domain while n_x and n_y specify the number of nodes required along each directions, respectively.

<p align "center">
[[/images/processors_MPI.png]]

Figure 6: Sample of MPI process using four (4) nodes showing concept of my_x[/y]start and my_x[/y]end.

The grid parameters i.e. x, y, dx and dy are used to create a mesh of the domain. The grid centers are formulated in Cartesian coordinate but they are not stored. Each of the processors determine its own start and end index along the x- and y-directions. We following formulars are used by each processors to determine these indices.

<p align "center">
[[/images/grid_MPI.png]]


7.	**Loop over the number of the grid centers**

After calculating the indices, each processor loop over assigned portion of the domain using:

<p align "center">
[[/images/loop_MPI.png]]


a.	Convert the Cartesian to spherical coordinate i.e. (x, y, z) to (r, theta, phi).

b.	Determine Radiation Pattern using the discussed equations.

c.	Determine the displacements.

d.	Write the radiation pattern and displacements at respective coordinates in the output file.


8.	**Close the output, log files and stop the timer**


9.  **Finalizes MPI processes.**


10.	**Stop the program**


.

.



[Back to the structure of the code](https://github.com/RadPattern/RadPattern2017/wiki/The-structure-of-the-Code)

[**Back to homepage**](https://github.com/RadPattern/RadPattern2017/wiki)