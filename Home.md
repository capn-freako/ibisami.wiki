Welcome to the _ibisami_ wiki!

## News

**New:** A new branch, _default_getwave_, has been created, to support a request from Walter Katz, on behalf of the IBIS-ATM working group, to make _AMI_GetWave_() easier to implement for Init()-only models. See the files:

* include/default_getwave.h - interface to the new _default_getwave_() function (Works for both C and C++.)
* src/default_getwave.c - implementation of the new _default_getwave_() function.
* src/init_example.c - Provides a C example of the required additions to _AMI_Init_(), which are necessary in order to support the _default_getwave_() function. (**Note**: compiles without error, but NOT functionally tested!)

on that branch for more.

## Welcome

_ibisami_ is an open source, public domain package intended to provide a common source pool for all the generic, boilerplate stuff that must go into every IBIS-AMI model. All 6 target binaries (i.e. - 32 and 64-bit Windows, Mac OS and Linux) are supported.

Thank you for your interest in the _ibisami_ project, and I hope you will consider lending some of your time and expertise toward the development and maintenance of this community resource.

Yours in modeling,  
David Banas <capn.freako@gmail.com>

## Wiki Contents

* [Getting Started](https://github.com/capn-freako/ibisami/wiki/Getting-Started)
* [Developer Help](https://github.com/capn-freako/ibisami/wiki/Developer-Help)
* [Using the New Model Configurator](https://github.com/capn-freako/ibisami/wiki/Using-the-New-Model-Configurator)
