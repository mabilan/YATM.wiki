# Project Coding Standards

These standards are for the code to look consistent.


### Index

  1. [Naming Conventions](#naming-conventions)
  2. [Includes](#includes)
  3. [Comments](#comments)
  4. [Braces](#braces)
  5. [File Structure](#file-structure)
  6. [Miscellaneous](#miscellaneous)


## Naming Conventions
  * Names are to be in `CamelCase`
  * Classes start with Capitals `MyClass`
  * Functions and variables start with lower case `myMethod`
  * constants are all capitals `const int PI = 3;`
  * Member variables start with an underscore `_data`


## Includes
  * Don't use `using` in a header file
  * Headers must have the following include guards with distinct names

Example:
```cpp
#ifndef FILE_FILENAME_HPP_INCLUDED
#define FILE_FILENAME_HPP_INCLUDED

// ...

#endif // #ifndef FILE_FILENAME_HPP_INCLUDED
```


## Comments
  * Single-line comments `//` should be used only when absolutely necessary to add clarity
  * Block comments `/*...*/` should only be used to disclose instructions or documentation, where necessary (e.g. file header)
  * Don't comment code-under-test. Instead, use conditional cards (e.g. debug flags, or IFDEF-ENDIF blocks)

## Braces
  * Open and close braces go on separate lines from other code

Example:
```cpp
void myFunction()
{
    // ...
}
```


## File Structure
  * `YATM/` - Main project directory 
    * `assets/` - Where images, fonts, etc. are stored
    * `build/` - Where compilation occurs
    * `docs/` - Where any READMEs or assets used in documentation are stored
    * `include/` - Where headers (.hpp) are stored
    * `source/` - Where source files (.cpp) are stored
    * `scrap/` - Any local changes, files, etc. you want to keep but don't want push


## Miscellaneous
  * Use 4 spaces instead of tabs
  * Use Unix line endings 'LF' and not Windows line endings 'CRLF'. This is to simplify the merging process
