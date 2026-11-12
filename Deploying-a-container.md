To deploy containers of HaliadeSYS, you will need to use the ``tower`` command (see [placeholderlink])

If you haven't already noticed, you may also have used the tower command to install Haliade systems (that'd be the case in versions after Enercon, and not the case of Savonius)

The command to deploy a custom container base is ``tower deploy`` , here is an example :

```
tower deploy ~/haliade-root
tower deploy ~/haliade-root --pass --shell bash
tower enable-generators ~/haliade-root system merged_packages
```

You can also use a system definition to have reproducible containers.

to enter a container of haliade, use the ``yaw`` command, here is an example :

```
yaw ~/haliade-root
yaw ~/haliade-root-graphical
```
