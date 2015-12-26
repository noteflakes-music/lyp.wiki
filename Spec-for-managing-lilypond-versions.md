## How to manage and invoke multiple lilypond versions

Lilypond versions would be installed under <code>~/.lypack/packages</code> just like any other package. For example:

```
.lypack
  packages
    lilypond@2.18.2
    lilypond@2.19.31
    ...
```

#### Listing installed versions of lilypond

```bash
lypack list lilypond
=>
  lilypond@2.17.3 (system)
  lilypond@2.18.2
* lilypond@2.19.31
```

#### Switching between different versions of lilypond

```bash
lypack use lilypond@2.17.3
lypack use 2.17.3 # the lilypond@ prefix can be omitted
lypack use system # use system installed version
lypack use 2.18 # selects the highest patch installed for 2.18, that is 2.18.2
lypack use highest # selects the highest version available (including system version)
lypack use stable # selects highest stable version available (including system version)
lypack use unstable # selects highest unstable version available (including system version)
lypack use /path/to/lilypond/binary # selects an arbitrary path for lilypond
```

The version selected is valid for the current session, and stored in a session variable (<code>$LILYPOND_VERSION</code>).

```bash
lypack use 2.17.3 --default # set a version as default
lypack use default
```

The default version is stored a settings file called <code>~/.lypack/settings.yml</code>.

#### Looking for versions available to install:

```bash
lypack search lilypond
=> 
  lilypond@2.17.3
  ...
```

The list of versions to install is at http://download.linuxaudio.org/lilypond/binaries/<OS>

#### Installing a version of lilypond:

```bash
lypack install lilypond@stable # install latest stable version
lypack install lilypond@unstable # install latest stable version
lypack install lilypond@2.19 # install latest patch for version 2.19
lypack install lilypond@2.19.35 # install version 2.19.35
```

Each invocation of <code>lypack install</code> also sets the current version. Add the <code>--default</code> argument sets it as default:

```bash
lypack --default install lilypond@2.19.35
```

```bash
lypack update lilypond@stable # remove current stable version, install latest stable (if differs from current stable version)
lypack update lilypond # shorthand for updating stable version
lypack update lilypond@unstable # ditto for unstable
lypack update --default lilypond@2.19 # remove previous 2.19.x versions and install latest, setting it as default version
```

#### Lilypond wrapper script

The wrapper script is at <code>~/.lypack/system/bin/lypack</code>