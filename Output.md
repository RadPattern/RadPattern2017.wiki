**3.3 Output**

The output of the program includes a log file and two output files. The log file contains the parameters that were supplied by the user. Also, the output files contains the radiation patterns and the displacements at respective grid centers, respectively. The output filenames are xxxx_rad_patt.txt and xxxx_displ.txt for radiation pattern and displacement, respectively where the xxxx represents the output filename supplied by the user in the parameter.in file.

The structure of the radiation pattern output is:

| x | y | Rad_Px | Rad_Py | Rad_SHx | Rad_SHy | Rad_SVx | Rad_SVy | 
|---|---|--------|--------|---------|---------|---------|---------| 
| - | - |   --   |   --   |    --   |    --   |    --   |    --   | 

where Rad_Px and Rad_Py are amplitude of the radiation pattern of P-wave in the x- and y- directions, respectively. The same is true for SH and SV waves.

The structure of the displacement output is:

| x = --| y = -- |
| --| --|

| t | displ_P | displ_SH | displ_SV | 
|-- |---------|----------|----------|
|-- |   --    |    --    |    --    | 

where t represents time, and displ_P, displ_SH and displ_SV are displacements at location (x,y), respectively. 


[Back to the structure of the code](https://github.com/RadPattern/RadPattern2017/wiki/The-structure-of-the-Code)

[**Back to homepage**](https://github.com/RadPattern/RadPattern2017/wiki)