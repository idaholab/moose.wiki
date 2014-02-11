### File Layout
* All header files should have a ".h" extension while all C++ source files should have a ".C" extension.
* Header files always go either into "include" or a sub-directory of "include" while source files go into "src" or a subdirectory of "src".

### File Names
Header and source file names must match the name of the class that the files define. Hence, each set of .h and .C files should contain code for a single class.
* src/ClassName.C
* include/ClassName.h

### Capitalization
* `ClassName` Class names utilize camel case, note the .h and .C filenames must match the class name.
* `methodName()` Method and function names utilize camel case with the leading letter lower case.
* `_member_variable` Member variables begin with underscore and are all lower case and use underscore between words.  
* `local_variable` Local variables are lowercase, begin with a letter, and use underscore between words.
