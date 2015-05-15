Building an IBIS-AMI model using the _ibisami_ package is, currently, supported in two environments:

1. Windows 64-bit w/ Cygwin
1. Linux 64-bit

The intent is that the same makefile be capable of building all four possible targets (i.e. - 32/64-bit Win/Lin), by detecting the setting of the _OS_ environment variable and acting accordingly. However, to date this scheme has NOT been completely tested. The table, below, will be kept updated with the current state of affairs, in this regard:

## Current _GNUmakefile_ Testing Status

| OS      | 32-bit | 64-bit |
| :------ | :----: | :----: |
| Windows |   Yes  |   No   |
| Linux   |   No   |   No   |

Following are the specific instructions for setting up your environment to build the example Tx model included in the ibisami package, for the first time.

## Windows 64-bit w/ Cygwin

1. **Install Microsoft's _Visual C++ 2013 Express_.** (https://www.visualstudio.com/en-us/products/visual-studio-express-vs.aspx)  
**Note: You'll save yourself some work, later, by accepting the default installation location.**

1. **Install _Cygwin_**. (https://cygwin.com/install.html)  
In order to provide a single, OS-agnostic makefile, and because *GNU make* offers some very powerful features, which other make implementations lack, I made the decision to require that Windows users install Cygwin, in order to provide access to the GNU make command.  
**Note: When installing Cygwin, you'll need to explicitly request inclusion of the *binutils* package, as it is not included by default and is where GNU make lives.**

1. **Install _Boost_**. (http://www.boost.org)  
In order to write a completely generic and reusable parser for the AMI parameter tree, we need something called _polymorphic recursion_. To my knowledge, this cannot be had using native C++, even with the C++11 flavor. So, I used the Boost libraries to provide it.  
**Note: You do NOT need to compile any portion of Boost. My use of Boost in ibisami is "headers-only".**

1. **Download and unpack _ibisami_.** (https://github.com/capn-freako/ibisami)  
You can unpack the ibisami package anywhere you like. (You'll define an environment variable, in the next step, which takes care of locating it at build time.) However, you should give it its own directory to live in.

1. **Define the following environment variables:**  
  * BOOST_ROOT - the root directory of your Boost installation, in DOS form.
  * BOOST_ROOT_CYGWIN - the root directory of your Boost installation, in Cygwin form.
  * IBISAMI_ROOT - the root directory of your ibisami installation, in Cygwin form.
  * IBISAMI_ROOT_DOS - the root directory of your ibisami installation, in DOS form.  
  * MSVC_BASE - the base directory of your MSVC++ installation, in Cygwin form.
  * MSVC_BASE_DOS - the root directory of your MSVC++ installation, in DOS form.  
  As an aid, here are my own definitions for these:  
  ```
  BOOST_ROOT = C:\Users\dbanas\lib\boost\boost_1_58_0
  BOOST_ROOT_CYGWIN = /cygdrive/c/Users/dbanas/lib/boost/boost_1_58_0
  IBISAMI_ROOT = /cygdrive/c/Users/dbanas/Documents/GitHub/ibisami
  IBISAMI_ROOT_DOS = C:\Users\dbanas\Documents\GitHub\ibisami
  MSVC_BASE = /cygdrive/c/Program Files (x86)/Microsoft Visual Studio 11.0/VC
  MSVC_BASE_DOS = C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC
  ```
**Note: The flip in convention, above (i.e. - suffixed for Cygwin vs. suffixed for DOS) is nothing more than an unfortunate historical legacy.**

1. **Launch Cygwin and do the following:**  
  1. Move into the directory in which you unpacked _ibisami_.
  1. Execute the command: _make_.
  1. Move into the _example_ directory.
  1. Execute the command: _make_.  

If all went well (i.e. - both make commands completed without error), you should find a new *.DLL file in your current directory. Congratulations! You have just built the ibisami example Tx model. You might consider posting a message to ibis-macro@freelists.org announcing your success.

## Linux 64-bit