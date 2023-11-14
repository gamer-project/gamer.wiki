# Spectral Interpolation in GAMER
This section provides an overview of the spectral interpolation method in GAMER implemented via the Gram-Fourier continuation algorithm in the Jupyter notebook `GramFE.ipynb` located in `tool/table_maker/GramFE`. This algorithm is essential for computing extension and interpolation tables.

## Setup and Configuration

### Compilation and Runtime Settings
- **Compile-Time Flag**: Ensure GAMER is compiled with `SUPPORT_SPECTRAL_INT`.
- **Runtime Parameters**: Set `OPT__FLU_INT_SCHEME` and `OPT__REF_FLU_INT_SCHEME` to `8` for enabling spectral interpolation. Set `INT_SPEC_TABLE_PATH` to the directory containing `interpolation_tables` and `boundary2extension_tables`.

### Obtaining Interpolation Tables

#### Downloading Interpolation Tables

- **Script**: Use `download_spectral_interpolation_tables.sh` located in `example\test_problem\ELBDM\LSS_Hybrid`

#### Generating Interpolation Tables

- **Script**: Use `compute_interpolation_tables.py` located in `tool/table_maker/GramFE`.
- **Execution**: Run `mpirun -n 16 python3 compute_interpolation_tables.py` for table generation.
- **Time Consumption**: The script may take several hours to execute without additional output. 

## Advantages and Disadvantages of the Spectral Interpolation Algorithm

### Advantages
- **Spectral Accuracy**: Offers high-precision interpolation results.
- **Flexibility**: Suitable for various interpolation needs within the GAMER framework.

### Disadvantages
- **Non-conservative and Non-monotonic**: Interpolation results may not always preserve these properties.
- **Computationally Intensive**: Spectral interpolation is slower than polynomial interpolation with a local stencil (i.e. interpolation options `1=MinMod-3D, 2=MinMod-1D, 3=vanLeer, 4=CQuad, 5=Quad, 6=CQuar, 7=Quar`

## Known issues

## Implementation Details of the Spectral Interpolation Algorithm

### Overview
- The spectral interpolation method in GAMER is implemented through a Gram-Fourier continuation algorithm in the Jupyter notebook `GramFE.ipynb`, located in `tool/table_maker/GramFE`. The basic idea is to find a periodic extension of a given the interpolant. This periodic function can then be interpolated using a DFT. This interpolation is not monotonic and not conservative, but highly accurate.  
### Algorithm References
- Lyon and Bruno's Original Work:
  - [Journal of Computational Physics, 2009](https://doi.org/10.1016/j.jcp.2009.11.020)
  - [Journal of Computational Physics, 2010](https://doi.org/10.1016/j.jcp.2010.01.006)

### Key Components and Libraries
- **Arbitrary Precision Arithmetic**: Utilizes `mpmath` library.
- **Gram-Schmidt Orthogonalization**: Implements this algorithm for basis computation.
- **SVD Algorithm**: Used for high-precision continuations of Gram polynomials.
- **FFT Computations**: Involves forward and backward FFTs in high precision.

### Algorithm
The Python code generates two types of tables stored in the folders `interpolation_tables` and `boundary2extension_tables` respectively. 

### Interpolation for small input sizes
   - The complete interpolation operation is precomputed as a single matrix, representing the complete interpolation operation
     `GramFE extension * DFT * shift in k space * IDFT`    
   - They resulting matrices are stored in double-precision in the files `N.bin` where N is the input interpolation size.
   - It is an efficient way to implement the Gram FE interpolation for small $N$                    
   with a cost of $N^2$ operations for a single matrix multiplication at runtime.                            
   - **Note**: For $m = N$, this interpolation is equivalent to interpolating with a polynomial of            
   order $N$ (as observed in numerical tests).          

    
### Interpolation for large input sizes
   - The extension as well as the DFTs are computed at runtime using the FFT algorithm. The extensions themselves are computed using the    `%ld_%ld_%d_%d.bin` with the arguments `nd`, `m`, `Gamma`, `g`. By multiplying these tables with the boundary data of size $2\cdot m$ for the left and right boundary of the interpolant, one obtains an extension of size `nd`. This size is adaptively chosen at runtime in order for the extended interpolant to have a size with a prime factorisation with small prime numbers. This speeds up the FFT algorithm.                     
   They contain double-precision 2D matrices that represent GramFE extension as a matrix.       
   - The interpolation itself is carried out using the FFTW library.
   - This interpolation strategy has an asymptotic cost of `2 * mxm` operation for the matrix multiplications + $\mathcal{O}(N \log N)$ operations for the FFT.     
    
### Accuracy
The accuracy of the algorithm is determined by the quality of the periodic extension.                            
$Gamma = 150$, $g = 63$, $nd = 32$ and $m = 8$ have been found to be a good compromise between stability
and accuracy for interpolation. Higher values of m led to interpolation artifacts in some tests.
Lower values of m should in general be less accurate, but lead to better-behaved interpolation. 
                                       