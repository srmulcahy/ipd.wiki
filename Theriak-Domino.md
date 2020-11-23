## Resources

* [Theriak-Domino website](https://titan.minpet.unibas.ch/minpet/theriak/theruser.html) software homepage
* [Doug Tinkham website](http://dtinkham.net/peq.html) for Theriak Domino database files
* [Theriak-Domino Discussion Forum](http://research-talk.org/index.php?sid=fcd67d009184152cd47b2a7bb0425e63) Community-based discussion and support for Theriak-Domino software

## Installation on Windows 10

Below are instructions for compiling Theriak Domino on Windows 10, modified from [Theriak-Domino webiste](https://titan.minpet.unibas.ch/minpet/theriak/prog11032020/).

1. Download the latest installer from https://gcc.gnu.org/wiki/GFortranBinaries under MinGW for Win64 choose "snapshots" at the bottom half of the page under MinGW-W64 Online Installer click on MinGW-W64-install.exe to download. 
2. Start MinGW-W64-install.exe (choose Architecture x86_64)
3. After mingw64 is installed, change the PATH to C:\Program Files\mingw-w64\x86_64-8.1.0-posix-seh-rt_v6-rev0\mingw64\bin
(In Windows 10: Control Panel -> System -> Advanced System Settings -> Environment Variables)
4. To compile the TD programs with MinG64, `cd` into the extracted folder of TD files
5. Instead of running `make all`, run `mingw32-make all` to compile the executables