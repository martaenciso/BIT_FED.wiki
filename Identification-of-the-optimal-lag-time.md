Once a simulation has finished and long trajectories have been properly reconstructed, the construction of the Markov State Model matrix (MSM matrix) needs to define a proper lag time.

The BIT_FED method does this through the **rmsd.sh** script, which is based on a method from [Schreiner and co-workers](http://www.hindawi.com/journals/cmmm/2012/173521/).

This very simple script converts a reconstructed simulation trajectory (in dcd format) into a XYZ format trajectory. Then, it loops over different possible lagtimes _l_ and calls the FORTRAN program **rmsd_analysis.f90** for each of them. This program calculates the RMSD (root mean standard deviation) between pairs of configurations separated by that _l_ lagtime and stores them in the file _lagtime_l.dat_