# Autotools Overview 

Autotools is collection of GNU software that simplifies the creation of source code software distributions. Here are some of the things that autotools handles:
 * Make Targets - Creates many targets such as all, clean, dist, install and uninstall.
 * Dependency Tracking - Automatically scans #include statements in c files.
 * Shared Libraries - Abstracts the process of creating shared libraries.
 * System Configuration - Helps to detect system specific characteristics in a portable fashion.

# Summary of Autotools Commands and Scripts 

Autotools is a collection of commands and scripts that work together to create a distribution package that can be configured and build. The script 'autogen' runs all of these commands in order to bring the package up to date. This script must be run when the configure.ac file or any of the Makefile.am files are changed.  Currently, it is also required to run this script after a CVS update or checkout, because it cannot be guaranteed that the repository is ready to build.

These are the main autotools commands:

**autoconf:**
	This command takes a single 'configure.ac' file and generates an executable 'configure' shell script ('''.ac''' = to be processed by autoconf). The program is best thought of as a shell script library implmented in the M4 macro language. Running autoconf simply performs M4 macro expansion using a standard collection of macros designed to check for system characteristic such as compilers, commands, libraries and header files. Users can also add their own macros (to a acinclude.4 file) and write arbitrary shell script code in the 'configure.ac.'

**automake:**
	This command recursively generates Makefile.in files from Makefile.am files ('''.am''' = to be processed by automake, '''.in''' = to be processed by ./configure). Automake is a tool that simplifies the creation of Makefiles by expanding concise variable assignments into full featured makefiles.

**aclocal:**
	This command copies all macros called in the configure.ac file form declaration location (often in usr/shared/m4) to the aclocal.4 file in the project directory. This is required for portability.

**libtoolize: (or glibtoolize)**
	This command generates of a collection of scripts that are used by autoconf and automake for libtool library generation. The scripts include 'ltmain.sh', 'config.sub', and 'config.guess'.

**autoheader:**
	This command generates a config.h.in file by scanning the 'configure.ac' file for AC_DEFINE macro calls and creating a #define statement for each. The real values are later replaced by 'configure'.


***

# Building the Vision Workbench 

The Vision Workbench is built by running the configure script, then executing
make command.The configure script allows is run in order to detect the
characteristics of your system and also provides a way to customize the build
from the command line.

    1. ./autogen
    2. ./configure <options>
    3. make <target [all]>

An important part of the configure is process is package detection. The Vision
Workbench has various optional and required package dependencies. The configure
script is responsible for ensuring that the required packages are present on a
module by module basis. It will decide and announce which modules can be built.
Use the --enable-paths option to specify locations of any uninstalled packages. 
The path should be the location in which the include and lib directories reside.

# Common Make Targets 

 * **all**  -  Recusively build the entire package
 * **install**  -  Copy all built files and public headers to the installation directory
 * **uninstall**  -  Remove all built files and public headers from the installation directory
 * **clean**  -  Delete all built files from the build directory
 * **checks**  -  Run all package self tests
 * **dist**  -  Create an archived distribution of the package


# VW Specific Configure Options 

    --enable-module-<module>             Enables building of <module>  [Default varies per module]
    --with-paths=PATHS                   Paths which contain uninstalled include/lib directories
    --enable-debug                       Turn debugging on [no]
    --enable-optimize=LEVEL              Set compiler optimize level [LEVEL=3]
    --enable-custom-target-string=STR    Use custom target architecture string [no]
    --enable-verbose                     Print extra information [no]

***

# __For Vision Workbench Developers - How To...__ 

### Update The Package After Editing the configure.ac file or any Makefile.am 
 1. Run the autogen script at the top level

### Modify Sources, Headers or Tests in an Existing Module 
 1. Open the Makefile.am for the module
   * To add source files, modify the lib[module]_la_SOURCES variable
   * To add header files, modidy the include_HEADERS variable
   * To add cxxtest files, modify the TESTS_H variable. If there are files needed by tests, add them to TESTS_EXTRAS

### Add a Package Check 
 1. Add the 'VW_PKG' macro to configure.ac
   * Go to the section 'Package Checks' in 'configure.ac'
   * Add the macro 'VW_PKG' below the existing ones
   * The arguments to 'VW_PKG' are [ package_name, internal_libs, external_libs, header_files, header_nonstandard_subpaths ]


### Add a Module 
 1. Create a subdirectory for the module in src/vw
 2. Add a new Makefile.am in the subdirectory and edit it.
   * The easiest way is to copy and rename the template_module_Makefile.am file (found in templates/ ) to Makefile.am
   * All the necessary changes are enclosed in double angle brackets (<< >>). MODULE_NAME is case sensitive and should correspond to the subdirectory and library name. MODULE_CAPS_NAME is the same name with all capitals, which is used in environment variables.
 3. Add the required code to the Makefile.am file in the src/vw directory (one level up from the one you just created)
   * Use the code for the existing modules as a template.
 4. Add the 'VW_MODULE' macro and 'AM_CONDITIONAL' macros to configure.ac
   * Go to the section 'Modules' in configure.ac (middle of file)
   * Add the macro 'VW_MODULE' below the existing ones.
      * The arguments to 'VW_MODULE' are [ canonacalized_name, name, is_enabled_default, PKG_dependecies ... ]
   * Add the macro 'AM_CONDITIONAL' below the existing ones.
      * The first argument is the variable of the form MAKE_MODULE_<module>
      * The second argument is a shell command of the form: `test "$MAKE_MODULE_<module>" = "yes"`
 5. Add the Makefile path string in configure.ac
   * Go to the section 'Makefiles' in configure.ac  (bottom of file)
   * Add the path within the 'AC_CONFIG_FILES' macro. Don't forget the backslash if you make a new line.

