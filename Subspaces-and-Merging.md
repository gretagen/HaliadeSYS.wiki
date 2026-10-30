![Subspaces](img/subspaces.png)

Subspaces (or subsystems) are isolated linux distribution environments that you can access and
experiment in,
it offers choices such as NixOS, Debian, Arch Linux, Void Linux, Gentoo, Fedora and OpenSUSE.

Subspaces allow the user to have GUI support, start a GUI application inside the debian subspace, and
it'll be forwarded
to Haliade, the app will think it's running on debian, but it's running on Haliade, with full GPU
accelaration.

All subspaces are isolated and do not conflict with one-another, you can for example have multiple
instances
of the same application (like discord) running on each distro, and they will not conflict with one
another because they are all isolated.

All subspaces are isolated at the "/subspace" directory.

The subspace feature offers you multiple tools:

- subspace-cli (what you use to install and remove subspaces)
- subspace-enter (to enter a subspace)
- subspace-run (run a specific command inside a subspace)
- subspace-sync (synchronize subspaces (mostly for apps to show in your menu))
- subspace-merge (allows you to merge packages from other distros, learn more in merging section)

All this, by taking no extra memory usage.

subspace-cli's help prompt sumnarizes how they work:

Usage: subspace-cli [options] <command> [args]

Options:
  --disposable          Install, enter, and auto-remove on exit (with install)
  --setdisplay <display> Set display for GUI support (e.g. :0, wayland-0)
  --pass                Skip confirmation prompts (for declarative use)

Commands:
  install <distro> [distro...]    Install one or more subspaces
  remove  <distro> [distro...]    Remove one or more installed subspaces
  list                            List installed subspaces

Now you know how to use a subspace.

You can declare what subspaces you want installed and what is included in each of them inside the
system definition.

(This is basically Haliade's version of WSL, except more lightweight, and more efficient.)

## Merging

Merging is a part of the subspace feature, it allows you to "merge" a package from a subspace.
for example, you can install a window manager via arch's subspace onto Haliade  itself.

This works with a very clever trick.

Using the package manager of the selected subspace, we trick it into downloading onto the Haliade system instead of
it's container.

This is incredibly dangerous to do, as package managers can conflict with ownership (some package managers are very
strict about ownership of directories as a security feature, and rightfully so), and this is why we recommend users
to download official Haliade packages and only merge at their own risk.

Why merging is dangerous is due that it can overwrite important system components and directories (such as glibc)
and make the system unusable to use, which is why generations are created before every package merge.
You can bypass this with the "--no-generation" flag, but it is not recommended unless you are testing inside a live
environment of HaliadeSYS

Some distros, such as Alpine, Gentoo or NixOS are not possible to merge due to the following:

Alpine: musl instead of glibc
Gentoo: requires source based compiling
NixOS: weird filesystem architecture

The other distros listed are possible to merge to the system.

As always, merging provides 2 toolsets:

- merged-packages-update: allows you to update packages you merged
- subspace-merge: allows you to merge packages from a subspace.
