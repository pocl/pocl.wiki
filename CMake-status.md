## Usage
Just launch `cmake <path-to-pocl-source-dir>` and at the end it prints a summary of variables and their values.

## Working stuff
* Build & install should work
* Internal tests (non-3rd-party tests)
  * BUT Some test cases (a few) return false positives or negatives
* Tested systems:
   * Debian Sid + x86_64 (clang 3.3, 3.4, 3.5 works)
   * Ubuntu 13.04 + ARMv7 (clang 3.4 from ports.ubuntu.com works)
   * PC-BSD 10 + x86_66 (clang 3.4 from ports & 3.5 from llvm.org works)
   * Mac OS X 10.8 + x86_64 (clang 3.4 and 3.5 from macports work)
* TCE support
* External test suites

## Unknown / broken state
* Windows is broken currently and noone is working on fixing it.
* Android is in unknown state.

## Missing features / TODO
* Documentation building
* Cross-compilation

## Contact
mogurakun on #pocl @ freenode