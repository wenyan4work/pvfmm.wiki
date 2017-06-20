Welcome to the pvfmm wiki!


Known compilation issues (keep adding):

1. On macOS 12.5, gcc 7.1 from homebrew, official OpenMPI 2.1.1, intel MKL 2017.
MKL_NUM_THREADS must be 1 to generate correct results. To get this, either use the single dynamic library linking mode and export MKL_NUM_THREADS=1, or directly link to the LP64, sequential mode of MKL '-lmkl_intel_lp64 -lmkl_sequential -lmkl_core -lpthread -lm -ldl'.

