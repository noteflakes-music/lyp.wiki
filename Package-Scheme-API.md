## Package Scheme API

### General

- Scheme variables and functions are namespaced, using the `lyp:` prefix.

### Global variables

Before a package is loaded using its main entry point in the `package.ly` file, lyp sets the following variables:
 
- `lyp:cwd` - the current working directory (reported by lyp)
- `lyp:input-filename` - the absolute path of the input file
- `lyp:input-dirname` - the absolute path of the input file's directory
- `lyp:current-package-dir` - currently equal to `lyp:cwd`

### Loading lilypond include files from within packages

- `\pinclude` loads a file using a relative path:

```lilypond
\pinclude "inc/init.ly"
```

- `\pcondInclude` loads a file only if the specified condition is [truthy](https://www.gnu.org/software/guile/manual/html_node/Booleans.html):

```lilypond
% will never load
\pcondInclude (eq? (+ 2 2) 5) "inc/wontload.ly"
```

- `\pincludeOnce` ensures a file is loaded only once:

```lilypond
\pincludeOnce "myfile.ly"
...
\pincludeOnce "myfile.ly" % will not load again
```

- `pcondIncludeOnce` ensures a file is loaded only once on condition:

```lilypond
\pcondIcludeOnce ##t "myfile.ly"
...
\pcondIncludeOnce ##t "myfile.ly" % will not load again
```

### Loading sub dependencies (external packages)

Sub dependencies can be loaded using the `\require` command, documented in the lyp [readme](https://github.com/noteflakes/lyp#readme).

### Scheme procedures

In addition to the above commands, lyp also provides a few utility Scheme procedures:

- `lyp:join-path` joins multiple strings into a complete path:

```scheme
(lyp:join-path "a" "b" "c") ;=> "a/b/c"
```

- `lyp:normalize-path` converts backslashes to forward slashes:

```scheme
(lyp:normalize-path "my\windows\path") ;=> "my/windows/path"
```

- `lyp:split-path` splits a path into its parts:

```scheme
(lyp:split-path "my/super/path") ;=> '("my" "super" "path")
```

- `lyp:absolute-path?` returns `#t` if the given path is absolute:

```scheme
(lyp:absolute-path? "/my/absolute/path") ;=> #t
```

- `lyp:expand-path` returns an absolute path for the given path (relative to the current working directory):

```scheme
(lyp:expand-path "relative/path") ;=> "/my/current/directory/relative/path"
```

- `lyp:load` loads a scheme source file using a relative path:

```scheme
(lyp:load "src/wow.scm")
```

- `lyp:include` loads a lilypond include file using a relative path:

```scheme
(lyp:include "src/my.ly")
```

- `lyp:finalize` adds a Scheme proc to be called after the user's file has been processed.

```scheme
(lyp:finalize (lambda () (display "we're done!\n")))
```

(For example usage see the [assert](https://github.com/lyp-packages/assert/blob/master/assert.scm) package).