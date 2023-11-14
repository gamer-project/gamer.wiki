# Spectral Solver for the Schrödinger Equation in GAMER

## Setup and Configuration

### Compilation Options
- **Wave Scheme Selection**: To enable the spectral solver, set `WAVE_SCHEME` to `WAVE_GRAMFE` in the Makefile or configure with `--wave_scheme=WAVE_GRAMFE` for the ELBDM model.
- **Spectral Scheme Options**: Choose between `GRAMFE_MATMUL` (faster for `PATCH_SIZE=8`) and `GRAMFE_FFT` (faster for larger patch sizes) by setting `GRAMFE_SCHEME` accordingly.
- **Additional Libraries**: The CPU version requires FFTW3 for single precision and FFTW 2/3 for double precision. The GPU version needs cuFFTDx library. Set `FFTW2_PATH`, `FFTW3_PATH`, and `CUFFTDX_PATH` in the Makefile.

### Enabling GPU Gram Scheme
- Use `GRAMFE_ENABLE_GPU` in the Makefile to enable the GPU Gram scheme in GPU mode.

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

## Implementation Details

### Overview
- The spectral solver is based on the Gram-Fourier extension algorithm, offering a local spectral, kinetic FDM approach.

### Steps of the Algorithm
1. **Boundary Polynomial Expansion**: Expand real and imaginary parts at boundaries (not the same as GAMER's ghost boundaries).
2. **Periodic Extension**: Continue polynomials using precomputed periodic extensions. This extension is unphysical and doesn't use neighboring patch information.
3. **FFT Evolution**: Use FFT on the extended domain to evolve the wave function, which becomes periodic on this domain.
4. **Avoidance of Gibbs Phenomenon**: Smooth extensions largely prevent the Gibbs phenomenon.
5. **Discarding Extended Domain**: After computation, the extended domain is discarded.

### Performance Metrics
- The performance ratio `Perf_FD / Perf_Spectral` indicates the efficiency compared to the finite difference scheme. This varies based on patch size (e.g., 4.3 for `PATCH_SIZE=8` and 2.6 for `PATCH_SIZE=16`).

## Issues and Considerations
- **Stability with Single Precision**: Using single precision can lead to instability in the scheme.
- **Patch Size Impact**: The choice of patch size directly affects the performance and efficiency of the FFT operations.
