# Release testing of pocl 0.11

Steps for autotools tests:
  1. Download the latest release candidate tar ball from [downloads](http://portablecl.org/downloads/) and unpack it.
  2. Configure pocl (from **source** directory or a separate **build** directory). Use --prefix to point to the desired installation directory.
  3. Build and install pocl (make && make install)
  4. Run the test suite (make check)
  5. Build and run your favourite OpenCL application with pocl.
  6. If any issues (especially regressions) are found. Create Github issues of them and link them to the 'notes' entry of the test log.

Steps for cmake tests:
  1. Git checkout the release_0_11 branch from github
  2. `mkdir build; cd build; cmake .. ` optionally, `cmake -DWITH_LLVM_CONFIG=<path-to-llvm-confi>`
  3. `make -j<jobs>; sudo make install `
  4. `ctest -j<jobs>` to run the tests in parallel
  5. & 6. same as above

Add your results to the test log or send them to a pocl developer who can edit this ([check here how](http://portablecl.org/discussion.html))

## 0.11 release candidate 1

| date     | tester  | platform                |LLVM version | pocl built with |   notes                 |   



User | OS | System | LLVM version | autoconf | cmake  
--- | --- | ------ | ------------ | -------- | -----  
mogu | Mac OS X 10.8 | Core2Duo | 3.4 macports | Y | N 
mogu | Mac OS X 10.8 | Core2Duo | 3.5 macports | N | Y
mogu | Mac OS X 10.8 | Core2Duo | 3.6svn macports | N | Y 
mogu | PC BSD 10.1 | AMD FX | 3.4 ports | Y | Y 
mogu | PC BSD 10.1 | AMD FX | 3.5 ports | Y | Y 
mogu | PC BSD 10.1 | AMD FX | 3.6git compiled | N | Y 
mogu | Debian Sid | AMD FX | 3.4.2 compiled | Y | Y 
mogu | Debian Sid | AMD FX | 3.5.0 compiled | Y | Y 
mogu | Debian Sid | AMD FX | 3.6git compiled | Y | Y 
mogu | Xubuntu 14.04 | AMD FX | 3.4ubuntu | Y | Y 
mogu | Xubuntu 14.04 | AMD FX | 3.5ubuntu | N(*1) | N(*1)
mogu | Windows 7 | Core2Duo | 3.6git compiled | N(*2) | N(*3)

Y: Works (a few (<5) tests may fail)
N: Fails to compile or very few tests work (<50%)

1: Ubuntu's LLVM 3.5 is really 3.4 + some svn. Against actual 3.5 its missing files, which messes up pocl.
2: autotools on windows is totally untested (probably requires mingw setup & stuff)
3: cmake on windows compiles but tests fail to run (on my machine)
