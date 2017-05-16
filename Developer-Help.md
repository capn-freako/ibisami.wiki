Documentation of the source code is provided in HTML form.
See: doc/html/index.html

**Note**: If you're just looking for the new default GetWave() implementation, make sure you've got the _default_getwave_ branch selected, and grab the following 3 files:

* include/default_getwave.h - interface to the new _default_getwave_() function (Works for both C and C++.)
* src/default_getwave.c - implementation of the new _default_getwave_() function.
* src/init_example.c - Provides a C example of the required additions to _AMI_Init_(), which are necessary in order to support the _default_getwave_() function. (**Note**: compiles without error, but NOT functionally tested!)
