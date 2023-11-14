# Spectral Solver for the Schrödinger Equation in GAMER

## Setup and Configuration

### Compilation Options
- **Wave Scheme Selection**: To enable the spectral solver, set `WAVE_SCHEME` to `WAVE_GRAMFE` in the Makefile or configure with `--wave_scheme=WAVE_GRAMFE` for the ELBDM model.
- **Spectral Scheme Options**: Choose between `GRAMFE_MATMUL` (faster for `PATCH_SIZE=8`) and `GRAMFE_FFT` (faster for larger patch sizes) by setting `GRAMFE_SCHEME` accordingly.
- **Additional Libraries**: The CPU version requires FFTW3 for single precision and FFTW 2/3 for double precision. The GPU version of `GRAMFE_FFT` needs the cuFFTDx library. Set `FFTW2_PATH`, `FFTW3_PATH`, and `CUFFTDX_PATH` in the Makefile.

### Precision and Performance Options
- **Floating Point Precision**: Controlled by `GRAMFE_ENABLE_SINGLE_PRECISION`. Default is double precision. Single precision is not recommended due to stability issues.
- **Extension Parameters**: Set via `GRAMFE_ORDER`, `GRAMFE_EXTENSION_NDELTA`, and `GRAMFE_EXTENSION_ND`. New extensions can be added in `GramExtensionTables.h`.

## Advantages and Disadvantages

### Advantages
- **Higher Accuracy**: Achieves greater accuracy than the inbuilt finite difference scheme.
- **Efficient FFT Performance**: Optimized for factorizations into small prime numbers.

### Disadvantages
- **Computational Cost**: Slightly larger computational cost compared to the finite difference scheme.
- **GPU Solver Limitations**: GPU solver is slower for required double-precision operations.
- **No mass conservation**: Scheme inherently not conservative. (Mass can move from physical into extended domain.) 

## Implementation Details

### Overview
- The spectral solver is based on the Gram-Fourier extension algorithm, offering a local spectral approach to the Schrödinger equation.

### Steps of the Algorithm
1. **Boundary Polynomial Expansion**: Expand real and imaginary parts at boundaries (not the same as GAMER's ghost boundaries).
2. **Periodic Extension**: Continue polynomials using precomputed periodic extensions. This extension is unphysical and doesn't use neighboring patch information.
3. **FFT Evolution**: Use FFT on the extended domain to evolve the wave function, which becomes periodic on this domain.
4. **Avoidance of Gibbs Phenomenon**: Smooth extensions largely prevent the Gibbs phenomenon.
5. **Discarding Extended Domain**: After computation, the extended domain is discarded.

## Differences between GRAMFE_MATMUL and GRAMFE_FFT Schemes

### Overview
Understanding the differences between the `GRAMFE_MATMUL` and `GRAMFE_FFT` schemes in GAMER is crucial for users to choose the appropriate method for their specific simulation needs. Both schemes are based on the Gram-Fourier extension algorithm but differ in their computational approach and performance characteristics.

### GRAMFE_MATMUL Scheme

#### Description
- **Matrix Multiplication Approach**: In the `GRAMFE_MATMUL` scheme, the entire operation sequence - GramFE extension, FFT, time evolution, IFFT, and discarding of extension data - is precomputed and represented as a single matrix (which is possible because of linearity).
- **Application to Input Vectors**: This precomputed matrix can be directly applied to input vectors, eliminating the need to compute each operation at runtime.

#### Advantages
- **Reduced Runtime Computation**: By precomputing the entire operation sequence, the `GRAMFE_MATMUL` scheme minimizes runtime computational overhead.
- **Efficiency for Small Data Sizes**: This scheme is particularly efficient for smaller data sizes where the cost of matrix multiplication is lower.

#### Disadvantages
- **Memory Usage**: The precomputed matrix, especially for large patch sizes, can consume significant memory resources.
- **Precomputation Time**: There is an upfront cost in time to compute and store the matrix, which might be substantial depending on the accuracy used. 

### GRAMFE_FFT Scheme

#### Description
- **Runtime Computation**: The `GRAMFE_FFT` scheme performs the GramFE extension, FFT, time evolution, IFFT, and discarding of extension data operations at runtime.

#### Advantages
- **Scalability for Large Patch Sizes**: This scheme is more scalable for larger patch sizes, as it does not require storing large precomputed matrices.
- **Better round-off errors**: Slightly better mass conservation properties than matrix multiplication scheme. This gap may be overcome by using higher precision for the precomputation of the time evolution matrix in the matrix multiplication scheme. 
#### Disadvantages
- **Increased Runtime Operations**: Each step of the operation sequence is computed at runtime, which can increase the computational overhead, especially for larger simulations.
- **Dependence on FFT Performance**: The efficiency of the scheme is closely tied to the performance of the FFT algorithm used.

### Conclusion
- **Choice of Scheme**: By default `GRAMFE_MATMUL` should be used. `GRAMFE_FFT` should be considered for larger patch sizes and debugging. 

## Performance Metrics
- The performance ratio `Perf_FD / Perf_Spectral` indicates the efficiency compared to the finite difference scheme. This varies based on patch size (e.g., 4.3 for `PATCH_SIZE=8` and 2.6 for `PATCH_SIZE=16` for `GRAMFE_FFT) and comparable performance of `GRAMFE_MATMUL` and `WAVE_FD` for `PATCH_SIZE=8`.

## Issues and Considerations
- **Stability with Single Precision**: Using single precision can lead to instability in the scheme.
- **Patch Size Impact**: The choice of patch size directly affects the performance and efficiency of the FFT operations.
- **Not conservative**: Scheme not conservative, no fluxes for flux-fixup operation. 

## Possible improvements
- **Mass conservation**: Solve continuity equation (possibly using Gram-FE and DFT) to ensure mass conservation and compute estimate for fluxes
- **Density & Phase**: Compute extension for density & phase or another set of more suitable variables (i.e. density * sin(phase/N), density * cos(phase/N) to avoid phase discontinuity at vortices) for higher accuracy

### High Precision Requirements for Evolution Matrix Calculation

#### Current Precision and Limitations

The calculation of the evolution matrix in the `GRAMFE_MATMUL` scheme currently requires at least 128-bit precision to maintain an error below single precision. The extension matrix has a high condition number, typically around 10151015 or higher, which necessitates this high precision.

#### Proposed Enhancements

- **Upgrade to 256-bit Type**: Ideally, the `gramfe_evo_float` data type should be upgraded to a 256-bit type in future iterations. This would significantly improve the accuracy of the evolution matrix calculation.
- **Impact on Extension Tables**: Correspondingly, the `GramFE_ExtensionTables` would need to be updated to include more significant digits to leverage the increased precision effectively.
- **Current Usage of Long Double Type**: Some routines currently use the `long double` type instead of the `quadmath` version. This choice is based on the requirement that these routines do not need more than double precision. In light of the proposed shift to a 256-bit type for `gramfe_evo_float`, a review of the data types used in these routines may be warranted to ensure consistency and optimal performance across the scheme.