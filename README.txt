unring - tool for removal of the Gibbs ringing artefact

based on the algorithm in 
Gibbs-Ringing Artifact Removal Based on Local Subvoxel-shifts
Elias Kellner, Bibek Dhital, Marco Reisert
arXiv:1501.07758v1


Content
-------

matlab - contains MATLAB/mex implementation of the algorithm, you need the fftw3.h header to compile the mex file via
	 mex ringRm.cpp -lfftw3
         this usually links to MATLAB's libfftw3 library
fsl - contains an implementation within the FSL framework, you need fsl sources to compile, but 
      a binary is included compiled on a 64bit linux system (kubuntu)
