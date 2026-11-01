![Limine Generations subsection](img/limine-subsection.jpg)

Chronos is the generation manager of HaliadeSYS.

Generations are snapshots of your system, they allow you to rollback to a previous state of your system in case you believe you have lost something important, or if a component is misbehaving.

We believe that users should not have to spend hours of their life trying to fix a problem,
which is why generations exist in the first place, what's a declarative system without generations?

Note that generations are read-only : you never edit one, you boot one. If your main entry stops booting, pick a generation from the boot menu and roll back to it from there.

Chronos allows you to : 

- Create and remove generations
- Rewrite the bootloader configuration (useful for kernel updates)

Generations are automatically created when:

- synchronizing the system nacelle
- synchronizing the house nacelle
- merging a package from a distro subspace
- swapping init systems

Since these are what we consider "dangerous to tweak around with" : the nacelle calls `chronos create` after each of them (see the [[Nacelle]] and [[Subspaces and Merging]]).

Even so, generations are only created automatically at those moments. It is good practice to create one yourself whenever you're about to do something you think could be destructive, so you can always roll back.

## Manage generations

### How generations are stored

Chronos is built on btrfs subvolumes, and the layout is the thing that makes every command make sense :

- ```@``` : the live, writable root you boot into day to day.
- ```@.next``` : a *temporary* staging area for a pending rollback. It only exists between a rollback and its completion.
- ```@snapshots/gen-N``` : the generations themselves, read-only, mounted at ```/.snapshots```.

Each generation is a single read-only snapshot with a ```meta.toml``` sitting beside it, which records the description you gave it, a timestamp, the kernel it was captured with, and its boot cmdline. That little file is what lets chronos rebuild the boot menu faithfully later. A ```/.snapshots/.current``` file tracks which generation is the active one.

Booting is handled by Limine, so a generation is just an entry in the boot menu : a default ```/HaliadeSYS``` entry for the live system, plus a ```/Generations``` submenu listing every generation.

### The commands

| Command | What it does | Needs root |
| --- | --- | --- |
| ```create <description>``` | Snapshot the live root as a new read-only generation. | yes |
| ```list``` | List your generations (```*``` marks the current one). | no |
| ```current``` | Show the current generation and which subvolume you booted. | no |
| ```rollback <N>``` | Roll back to generation ```N```. Requires a reboot to finish. | yes |
| ```remove <N>\|all``` | Delete one generation, or every generation at once. | yes |
| ```rewrite-limine``` | Regenerate ```/boot/limine.conf``` (useful after a kernel update). | yes |
| ```cleanup-next``` | Delete the staged ```@.next``` once a rollback is complete. | yes |
| ```help``` | Print the built-in help. | no |

The read-only commands (```list```, ```current```, ```help```) can be run by anyone; anything that changes generations or the boot configuration needs superuser privileges.

A couple of everyday examples :

```
chronos create "before trying a new kernel"
chronos list
chronos rollback 3
```

### How a rollback actually works

This is the one part of chronos that isn't obvious, so it's worth explaining.

You can't delete a btrfs subvolume (This is why zstrappa forces btrfs!!!!!!) while it's mounted, and you're booted from ```@```, which is exactly the one you'd want to replace. So a normal rollback happens in two stages :

1. ```chronos rollback N``` copies generation ```N``` into ```@.next``` and points the default boot entry at it. Nothing on your live root is touched yet.
2. You reboot. You're now running on the rolled-back ```@.next```.
3. The next time chronos promotes it (on a subsequent ```create``` or ```rewrite-limine```), it first keeps a copy-on-write backup as ```@.old-<timestamp>```, then replaces ```@``` with what was ```@.next```. Nothing is ever lost.
4. Reboot once more into the real ```@```, then run ```chronos cleanup-next``` to drop the leftover ```@.next```.

There's a shortcut : if you booted straight into a generation to recover from something, you're not on a mounted ```@```, so chronos replaces ```@``` in one step with no ```@.next``` detour. That's what the note at the top of this page means by "you boot one".

### Why a rollback is safe

A few deliberate choices are what make rolling back reliable rather than just possible :

- **Each generation boots its own kernel.** A snapshot only contains the kernel modules it was captured with, so chronos pins every generation entry to *that* kernel rather than the newest one in ```/boot```. If it reused the newest kernel, a rollback could boot a kernel whose modules aren't in the snapshot, no drivers, no network.
- **The init system rolls back too.** The boot cmdline's ```init=``` parameter is restored from the generation, and ```/var/db/init``` is kept in step, so the shutdown and reboot wrappers still do the right thing right after a rollback.
- **Chronos won't let you trap yourself.** ```create``` refuses to snapshot a generation boot (you have to be on the live system), and ```remove``` refuses to delete the current or currently-booted generation.

The Nacelle is what decides what your system looks like, and Chronos is what lets you always get back to a system that worked. Between the two, experimenting stops being scary.

