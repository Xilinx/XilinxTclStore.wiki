# Version Requirements

It is possible that apps have specific requirements such as they will only work with a certain version of Vivado or Tcl, or another required Tcl package.  This facility is supported through standard package mechanism in Tcl.  These are expected to be "backward compatible", meaning the code should still work with newer versions but will not work with older versions.  Xilinx apps are expected to use and comply with standard package mechanisms for versioning of scripts.

For example, if an app will only work with 2013.1 or newer versions of Vivado, you can place the following in the app:

    package require Vivado 2013.1

If a script will not work with older versions of Tcl, one may place the following in the app:

    package require Tcl 8.5

Other examples of package require statements:

    package require struct::set 2.2.3
    package require struct::list 1.7
    package require stooop 4