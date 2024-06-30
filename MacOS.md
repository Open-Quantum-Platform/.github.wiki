The MacOS requires special attention to the installation of prerequisites.

1. Install and update Homebrew assuming bshell environment.
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
2. Install cmake and ninja.
```bash
brew install cmake ninja
```
3. Download OQP.
```bash
git clone ssh://git@qchemlab.knu.ac.kr:21022/open-quantum-package/modules.git
```
4. We should use gcc by Homebrew rather than the gcc provided by OSX. Typically, the gcc by Homebrew has a specific version number on its name like gcc-11. Assuming you have version 11 of gcc, the cmake script should be modified as
```bash
cd to where OQP is installed
cmake -B build -G Ninja -DUSE_LIBINT=OFF -DCMAKE_C_COMPILER=gcc-11 -DCMAKE_CXX_COMPILER=g++-11 -DCMAKE_Fortran_COMPILER=gfortran-11 -DCMAKE_INSTALL_PREFIX=. -DENABLE_OPENMP=ON -DLINALG_LIB_INT64=OFF
```
Apple provides the [BLAS and LAPACK](https://developer.apple.com/documentation/accelerate/blas) libraries under the Accelerate framework to be in line with LAPACK 3.9.1. Starting with iOS 18, iPadOS 18, macOS 15, tvOS 18, watchOS 18, and visionOS 2, the libraries are in line with LAPACK 3.11.0. Therefore, cmake should find its intrinsic libraries during cmake run such as 
```bash
-- Found BLAS: /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX14.5.sdk/System/Library/Frameworks/Accelerate.framework
-- Looking for Fortran cheev
-- Looking for Fortran cheev - found
-- Found LAPACK: /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX14.5.sdk/System/Library/Frameworks/Accelerate.framework;-lm;-ldl
```

If your macOS version < 15, you need to re-run cmake by installing BLAS such as
```bash
brew install openblas
```

5. Installation can be done by the two commands. Depending on environment, pip should be replaced by pip3.
```bash
ninja -C build install
pip install pyoqp/.
```

[Going back to Installation](Installation)