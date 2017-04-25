**4.0 Installation Instruction**

This program is fully documented and can be found on GitHub. The organization name is RadPattern2017.

The documentation is also supported by doxygen. To run the doxygen, type

> doxygen doxy

Html and latex folders will be generated in the current directory. In the html, click on index.html to view the documentation or run the latex script to convert the documentation to pdf.

To download the code, use this on the terminal

> git clone https://github.com/RadPattern/RadPattern2017.git

This program has two branches: master and MPI. Master branch runs the program in serial i.e. one processor while MPI branch can run the program in parallel. **Please note that the number of processors must be a power of 2.** To switch to the MPI branch, use

> git checkout MPI 

The inputs are specified in a file named parameter.in. The content include the following:

> model_name     model1       
>
> force_type     point_force   // other capabilities include single_couple, double_couple and force_dipole
>
> alpha          3             // P-wave velocity
>
> beta           1.5           // S-wave velocity
>
> time_step      1             
>
> total_time     10             
>
> waveform       wavelet.f     // Source time function. Default is a Gaussian function based on total time and time step
>
> length_x         20          // domain size in x - direction
>
> length_y         20          // domain size in y - direction
>
> n_x            101           // number of points required
>
> n_y            101
>
> moment         7.8           // seismic moment
>
> density        2.7   
>
> logfile_path   ./data/logfile.txt   // paths to the logfile
>
> outputfile_path  second_simulation  // output filename


To compile the program, type

> make cleanall;
>
> make

To run the program using parameters specified in the parameter.in file, type

For serial computing, use

> ./myprogram parameter.in

For parallel computing, use

> mpirun -n NUMBEROFPROCESSORS ./myprogram parameter.in

e.g. to use 16 processors, use noting that the number of processors must be a power of 2.

> mpirun -n 16 ./myprogram parameter.in


** Output **

Two outputs will be produced. They are xxxx_dipl.txt and xxxx_rad_patt.txt while xxxx is the output filename specified in parameter.in file.

The files contain the displacement and radiation pattern results, respectively.



Enjoy!

[**Back to homepage**](https://github.com/RadPattern/RadPattern2017/wiki)
