<img src="img/zeta.gif" alt="ZETA footage" width="1000">

The Zenith Energy Turbine Archiver (AKA : "ZETA") is the primary (and only) package management system of HaliadeSYS.
As a package manager, it handles providing, and deletion of all packages, which we call "constructs".

By default, ZETA installs packages through FHS compliant paths (see more at https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard)
Otherwise, you can isolate constructs provided with ZETA with the --isolate flag.

We assume you know how package managers work and that you've used one before, so this should not be too complicated to understand.

## Syntax

The syntax of ZETA has been made to be easy to remember :

```sh
-Provide <pkg>...       Install packages and their dependencies from the remote repository
-ReProvide <pkg>...     Reinstall packages even if they are already installed
-LocalProvide <pkg>...  Install packages from the local /packages tree
-Solve <pkg>...         Repair a package by reinstalling its direct
                          dependencies (the package itself is left intact).
                          With --isolate, rebuild its whole reserved store
                          instead.
-Transcend              Update all installed packages to their latest versions
-Delete <pkg>...        Delete installed packages (see --with-deps)
-List                   List installed packages and dependencies
-Localize <query>       Search the remote repository index for <query>
                          (shows the repository each package is served from)
-Test <pkg>             Verify <pkg> offline WITHOUT installing it
-Forget                 Delete all cached packages
-Help                   Show the help prompt (useless since you are reading this)

```
Example :
```sh
zeta -Provide dell-thrower
zeta -Delete hello
zeta -Solve firefox
```

## Flags

ZETA also has flags you can use to do a few things :

```sh
--pass                  Skip the Y/N confirmation prompt and proceed immediately
--force                 Override reverse-dependency and already-installed safety checks
                          (deletion still asks for confirmation)
--with-deps             With -Delete, also delete dependencies that are no longer
                          required by any installed package (never deletes packages
                          installed explicitly)
--detail                Deprecated: -Delete now always lists every file
--silence               Suppress tar extraction file listings
                          (faster on slow terminals)
--isolate               With -Provide/-ReProvide/-LocalProvide: install into a
                          self-contained store at <root>/zeta/reserve/<pkg>-<version>
                          (package + full dependency closure, exposed through
                          <root>/zeta/reserve/profile/bin and linked into
                          /usr/bin / /usr/sbin, skipping names already taken).
                          With -Solve: rebuild that store in place.
                          With -Delete: delete the isolated store instead of
                          the system copy.
--no-quote              Disable random startup quotes
--jobs=N                How many packages may be provided at the same time
                          (default: 2; `jobs = nproc` in the config file
                          uses every core)
```
Example :
```sh
zeta -Provide thunar --pass
zeta -Provide kitty --pass
zeta -Reprovide dell-thrower --pass --isolate
```

And this is pretty much it.

## Variables

ZETA can have environment variables, that are used to override how it works or what it does, and how it does it, like this :

```sh
ZETA_ROOT            Filesystem root packages are installed into   (default: /)
ZETA_REPOS           Remote repository URLs, space-separated, tried in order  (default: https://github.com/gretagen/zeta-index)
ZETA_REPO            Single remote repo base URL (one-entry ZETA_REPOS)  (default: https://github.com/gretagen/zeta-index)
ZETA_LOCAL_PACKAGES  Local /packages tree                          (default: /usr/share/packages)
ZETA_CACHE           Download cache                                (default: $ZETA_ROOT/var/cache/zeta)
ZETA_STATE           Package database                              (default: $ZETA_ROOT/var/db/zeta)
ZETA_VERBOSE         Verbose output (1 or true to enable)          (default: false)
ZETA_RESERVE         Isolated package store location               (default: $ZETA_ROOT/zeta/reserve)
ZETA_JOBS            Packages provided at the same time (or "nproc")  (default: 1)
```
Example :
```sh
ZETA_ROOT=/home/alice/haliade-root zeta -Reprovide dell-thrower --pass --isolate
ZETA_JOBS=1 ZETA_VERBOSE=1 zeta -provide firefox
```

## Configuring ZETA

ZETA can also be configured at /etc/zeta/configuration.lua
as you mighht've guessed it, ZETA is configured in Lua.
The configuration of ZETA looks like this :

```lua
return {
  repos = "https://github.com/gretagen/zeta-index", -- repository
  root = "/", -- where zeta installs packages at (overriden if isolated)
  verbose = false, -- verbosity
  quotes = true, -- sarcastic quotes
  jobs = nproc, -- how many cores used (parallel providence)
 }
```


## Writing packages

To write a ZETA package, you need these 2 tools : ```zeta-cli``` and ```zeta-makepkg```
You can get them via providing yourself
