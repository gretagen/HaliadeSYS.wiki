![Limine Generations subsection](img/limine-subsection.jpg)

Chronos is the generation manager of HaliadeSYS.

Generations are snapshots of your system, they allow you to rollback to a previous state of your system in case you believe you have lost something important, or if a component is misbehaving.

We believe that users should not have to spend hours of their life trying to fix a problem,
which is why generations exists in the first place, what's a declarative system without generations?

Note that generations are read-only, if your main entry is not booting, boot into a new geneeration

Chronos allows you to : 

- Create and remove generations
- Rewrite the bootloader configuration (useful for kernel updates)

Generations are automatically created when:

- synchronizing the system nacelle
- synchronizing the house nacelle
- merging a package from a distro subspace
- swapping init systems

Since these are what we consider "dangerous to tweak around with."

Even if generations are created automatically during these moments, it is good practice is to create a
generation when you believe something you do can be destructive, so you can always rollback.

## Manage generations

