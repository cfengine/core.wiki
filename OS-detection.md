# Custom OS detection proposal

## Problem

OS/distro detection code is fragile and hard to extend.

## Idea

After detecting built-in hard classes CFEngine runs a set of scripts using module protocol. Classes
reported by those modules are treated as hard classes. Variables reported are put into `env` scope
by default (one can change the scope by a `^context` directive).

## Files layout

The following files are run after built-in environment detection is performed, but before
running `promises.cf`:

+ `$INPUTSDIR/env-detect/*.{detect,exe}`
+ `$INPUTSDIR/env-detect/$(sys.class)/*.{detect,exe}`.
+ `$INPUTSDIR/env-detect/$(sys.arch)/*.{detect,exe}`.
+ `$INPUTSDIR/env-detect/$(sys.class)-$(sys.arch)/*.{detect,exe}`.

* `*.detect` files are run on non-Windows and if they are executable.
* `*.exe` files are run on Windows.
* Order of running `env-detect` files is not guaranteed.

## Rationale

+ Detection code resides in policy repository in order to be transferred to clients using normal policy distribution mechanisms. This avoids problem similar to `modules` directory being outside of normal policy transfer workflow.
+ `sys.class`/`sys.arch` handling allows to use OS/arch-specific detection code (e.g. binaries).
+ Extension requirement avoids running temporary/transient files (E.g. `foo~` from Vim, `foo.cf-something` or `foo.rpmorig` from CFEngine and RPM).
