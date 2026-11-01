HaliadeSYS allows you to swap PID 1, which is your init system, and the first thing that starts up when you boot into the system.

The init system is what manages ALL of your services. (See https://fr.wikipedia.org/wiki/Init)

On Haliade, the default init is OpenRC, But haliade supports 4 more inits, including :

- systemd
- runit
- dinit
- GNU shepherd

Swapping the init system inside Haliade is possible using the ```iniswap``` command
On Haliade, the default init is OpenRC.
But iniswap includes 4 more inits, including :+1: 

iniswap allows you to swap from OpenRC to Runit, from Runit to Dinit, from Dinit to Openrc and so on>
When swapping, the past init and it's services are kept so you can swap back and forth seamlessly.

Init swapping is also the reason most zeta packages are "init-agnostic" and do not provide service files, so that means you'll have to learn to write services for your init of choice.

A generation is created on each init swap so you can always recover your system if something goes wrong during swapping (see https://github.com/gretagen/HaliadeSYS/wiki/Chronos-and-Generations)

the iniswap help prompt summarizes itself:
```
Usage: iniswap [--pass] <init>

Swap the init system on next boot.

Commands:
  iniswap <init>    Swap to a different init system
  iniswap --status  Show current init system

Flags:
  --pass            Skip confirmation prompt
```

You can declare the init system you want to use inside the system nacelle. (see https://github.com/gretagen/HaliadeSYS/wiki/Nacelle)
iniswap also provides universal shutdown and reboot scripts so they behave the same on each init you have swapped to.

## But I didn't make the services!

Don't be afraid, the haliade base includes necessary services for each init, so the system can boot out of the box after every swap.

iniswap is a relatively simple tool and not much has to be said about it, since all it does is swap the init on next boot.