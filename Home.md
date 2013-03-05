## Introduction

GRAFFER is a powerful and flexible tool for generating scientific (or other) plots of data and functions. The original version written in IDL is still available at [its original site](http://www.sr.bham.ac.uk/~sjt/graffer/), but that is not fully free in that it requires IDL to run it and [gdl (gnu data language)](http://gnudatalanguage.sourceforge.net/) is still some way short of supporting all the widgets needed. For that reason, this new version is implemented as a Fortran main program, using [gtk Fortran](https://github.com/jerryd/gtk-fortran/wiki) for the GUI and [plplot](http://plplot.sourceforge.net/) as the plotting engine.

## Requirements

GRAFFER (Fortran) has been developed on [Manjaro Linux](http://manjaro.org/), and should work on any Linux or Unix system on which gtk-fortran and plplot can be installed. The following are needed:

* A suitable Fortran compiler: that is one with support for most Fortran 2003 features, the most critical is probably a fully-working `iso_c_binding` module. The F2008 `newunit` construct is used as well. For `gfortran` this means version 4.6 or later.
* gtk-fortran: A relatively recent snapshot, as some features were added to support Graffer.
* plplot: Exactly version 5.9.9 (the linewidth API will change in the next release).
* cmake and pdflatex: are needed to build Graffer.
* gdl (or idl): is needed to evaluate functions.

## Capabilities

The capabilities of Graffer are more fully described in the manual distributed with the source code.

* Plotting X-Y data with optional error bars.
* Displaying two dimensional (z(x,y)) data as contours or colour displays.
* Display functions written in gdl (or idl), including parametric functions and 2-D functions.
* Simple fitting to datasets.
* A wide range of axis and scaling options.
* Keys and/or annotations.