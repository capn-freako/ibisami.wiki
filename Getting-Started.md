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

1. **Install _Cygwin_**. (https://cygwin.com/install.html)  
In order to provide a single, OS-agnostic makefile, and because *GNU make* offers some very powerful features, which other make implementations lack, I made the decision to require that Windows users install Cygwin, in order to provide access to the GNU make command.  
**Note: When installing Cygwin, you'll need to explicitly request inclusion of the *binutils* package, as it is not included by default and is where GNU make lives.**

2. **Install _Boost_**. (http://www.boost.org)  
In order to write a completely generic and reusable parser for the AMI parameter tree, we need something called _polymorphic recursion_. To my knowledge, this cannot be had using native C++, even with the C++11 flavor. So, I used the Boost libraries to provide it.  
**Note: You do NOT need to compile any portion of Boost. My use of Boost in ibisami is "headers-only".**

3. **Download and unpack _ibisami_.** (https://github.com/capn-freako/ibisami)  
You can unpack the ibisami package anywhere you like. (You'll define an environment variable, in the next step, which takes care of locating it at build time.) However, you should give it its own directory to live in.

4. **Define the following environment variables:**  
  * BOOST_ROOT
  * IBISAMI_ROOT_DOS

5. **Launch Cygwin and move into the directory in which you unpacked _ibisami_**

## Linux 64-bit
