# Getting Started
Welcome to the brownie wiki page!

***

## prerequisites

This package requires a number of packages to be install on your system.
Required: CMake; GNU Scientific Library (GSL); Google's Sparsehash; LAPACK
Optional: ZLIB; Googletest Unit Testing

How to install these packages:

As a root, execute the following commands:

on Redhat / Fedora distributions

`* yum install cmake`

`* yum install sparsehash-devel`

`* yum install gsl-devel`

`* yum install lapack-devel`

`* yum install zlib-devel`

on Ubuntu / Debian distributions

`* aptitude install cmake`

`* aptitude install libsparsehash-dev`

`* aptitude install libgsl0-dev`

`* aptitude install liblapack-dev`

`* aptitude install libghc-zlib-dev`

***
## Installation

The installation of Brownie is now simple.  First, unzip the brownie-xxx.tar.gz
file (where xxx denotes the version number):

tar -xzvf brownie-xxx.tar.gz
cd brownie-xxx

From this directory, run the following commands:

1. mkdir build

2. cd build

3. cmake ..

4. make install

By executing ./brownie you will see

brownie: missing input read file

Try 'brownie --help' for more information



> A useful option to specify where cmake should install the software is
CMAKE_INSTALL_PREFIX.  For example, to install in your local 
$(HOME)/i-adhore directory you would run: cmake .. -DCMAKE_INSTALL_PREFIX=$(HOME)/brownie

***

## Running Instructions
1. For impatient users:

`./brownie reads.fastq

reads.fastq is an input file which will be cleaned by Brownie. Initial reads will be saved in reads.corr.fastq after correction in the same order.
