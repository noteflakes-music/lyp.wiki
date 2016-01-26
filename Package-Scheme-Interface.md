## Package Scheme Interface

### General

- Scheme variables and functions should be namespaced, using the `lyp:` prefix

### Global variables

lyp should set the following variables:
 
- `lyp:current-package-dir` - the absolute directory name for the current package *being loaded*
- `lyp:input-filename` - the absolute path of the input file
- `lyp:input-dir` - the absolute path of the input file's directory

### Loading lilypond files from within packages

Several options:

- `\pinclude` with name-spaced includes, in the form `<package name>:<relative path>`:

  ```lilypond
  \pinclude "openlilylib:inc/init.ly"
  ```

- scheme function with two arguments `(lyp:include package relative-path)`

  ```lilypond
  #(lyp:include "openlilylib" "inc/init.ly")
  ```

- package-specific scheme function with a single argument `(lyp:<package>:include path)`

  ```lilypond
  #(lyp:openlilylib:include "inc/init.ly")
  ```

  This is done using a bit of evil eval:

  ```lilypond
  #(eval-string "(define (lyp:openlilylib:include path) (lyp:include \"openlilylib\" path))")
  ```

- Or a non-lyp-namespaced scheme function: `(<package>:include path)``

  ```lilypond
  #(openlilylib:include "inc/init.ly")
  ```

### Loading scheme files from within packages

In a similar fashion:

- scheme function with two arguments `(lyp:load package relative-path)`

  ```lilypond
  #(lyp:load "openlilylib" "scm/init.scm")
  ```

- package-specific scheme function with a single argument `(lyp:<package>:include path)`

  ```lilypond
  #(lyp:openlilylib:load "scm/init.scm")
  ```

- Or a non-lyp-namespaced scheme function: `(<package>:load path)``

  ```lilypond
  #(openlilylib:load "scm/init.scm")
  ```

