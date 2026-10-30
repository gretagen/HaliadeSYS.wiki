<img src="img/nacelle-comparison.png" alt="nacelle system and house config side by side" width="1000">

The Nacelle is the declarative system of Haliade, it allows you to configure your Haliade system(s) in a simple, yet powerful manner and allows reproducible system builds, and cleaner environment management.

Even though the system can be used imperatively, it is recommended to use Haliade the intended way, which is declaratively.

## Categories

The nacelle has 2 categories : 

- ```system```
- ```house```

The system nacelle allows you to configure these things by default :

- the system hostname
- the system's timezone
- the locale
- the hardware clock
- the keymap of the tty
- the font of your tty
- the bootloader
- your init system (see more at [link-placeholder] and https://en.wikipedia.org/wiki/Init)
- services from selected inits
- environment variables
- users
- packages
- isolated packages
- subspaces (see more at [link-placeholder])
- subspaces packages
- merged packages (see more at [link-placeholder])
- kernel modules
- the filesystem table

The house nacelle allows you to declare these by default : 

- Configuration files
- scripts
- media (images, videos, audio)
- and run commands.

## Interact with the nacelle

## Configuring the system nacelle

## Configuring the house nacelle

##

The Nacelle is one of the most important components of HaliadeSYS, it is what makes HaliadeSYS declarative in the first place, without it, Haliade would not be a hybrid imperative-declarative system.