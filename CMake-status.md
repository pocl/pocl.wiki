## Usage
Just launch `cmake <path-to-pocl-source-dir>` and at the end it prints a summary of variables and their values.

## Working stuff
* Build & install should work
* Internal tests (non-3rd-party tests)
  * BUT Some test cases (a few) return false positives or negatives
* Tested systems:
   * Linux + x86_64
   * Linux + ARMv7 (Ubuntu 13.04 on cubieboard)
   * PC-BSD 10
   * Mac OS X 10.8

## WIP
* Windows build (elhigu on #pocl @freenode is working on it)

## Missing features / TODO
* TCE and Cell have partial (not all) cmake support, but its all untested
* External test suites
