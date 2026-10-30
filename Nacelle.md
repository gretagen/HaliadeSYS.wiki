<img src="img/nacelle-comparison.png" alt="a system definition and a house side by side" width="1000">

The Nacelle is the declarative system of Haliade, it allows you to configure your Haliade system(s) in a simple, yet powerful manner and allows reproducible system builds, and cleaner environment management.

Even though the system can be used imperatively, it is recommended to use Haliade the intended way, which is declaratively.

A nacelle "definition" is just a single Lua file that returns a table. You declare what you want, `nacelle` works out the difference between what you asked for and what's actually on the machine, shows you, and applies it.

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
- your init system (see more at [[Init swapping]] and https://en.wikipedia.org/wiki/Init)
- services from selected inits
- environment variables
- users
- packages
- isolated packages
- subspaces (see more at [[Subspaces and Merging]])
- subspaces packages
- merged packages (see more at [[Subspaces and Merging]])
- kernel modules
- the filesystem table

The house nacelle allows you to declare these by default :

- Configuration files
- scripts
- media (images, videos, audio)
- and run commands.

## Interacting with the nacelle

Everything is done through the ```nacelle``` command :

```
nacelle [action] {system|house} [/path/to/file.lua] [option]
```

The two categories are exact words, so it's always either ```system``` or ```house```, never an alias.

## Actions

| Action | What it does |
| --- | --- |
| ```spin``` | Synchronize a category : apply your declaration to the machine. |
| ```repower``` | Rebuild a category : same as spin, but re-applies *everything* even if it already looks satisfied. |
| ```register``` | Save a copy of a category's config under a name, for later. |
| ```unregister``` | Delete one of those saved copies. |
| ```load``` | Put a saved copy back in place as the live config. |
| ```see-registered``` | List the saved copies of a category. |
| ```see-enabled``` | Show which generators a category currently runs. |
| ```enable-generator``` | Add a generator to a category's enable list. |
| ```disable-generator``` | Remove a generator from a category's enable list. |
| ```help``` | Print the built-in help (useless since you're reading this). |

Example :

```
nacelle spin system
nacelle spin house
nacelle repower system
nacelle register system
nacelle see-enabled house
```

## Flags

- ```--verbose``` : print the diagnostics as it goes (which files it reads, which commands it runs, what each planner decided).
- ```--no-generation``` : apply everything, but don't create a new boot generation afterwards. (obviously not recommended)

## Privileges

`spin system` needs superuser privileges, since it touches system files, packages, services, and basically is the system core. `spin house` does **not** need root at all, you can sync your dotfiles as a normal user, but if you happen to run it as root, it'll warn you first, because a house can absolutely **wreck** your system if you point it at the wrong thing (or if it happens to do a destructive command). Be careful what's in a house before you sync it as root.

The ```register```/```unregister```/```load``` and generator actions write to ```/etc/nacelle```, so they need root too.

## Spinning the nacelle

When you `spin` a category, a few things happen in order :

1. Your definition file is loaded and validated against the schema. A typo'd type (a string where a table belongs, say) stops things here with an error naming the key, before anything is touched.
2. Every *enabled generator* runs its planner. A generator is a small piece responsible for one concern, one for hostname, one for packages, one for users, and so on. Each one reads what's currently on disk and works out the changes it would need.
3. All the changes are gathered and printed as a preview, grouped by section, marked `[+]` (add), `[~]` (modify) or `[-]` (remove).
4. You're asked `y/N`. Nothing has been applied yet at this point, so you can read the plan and back out.
5. If you confirm, the changes are applied in a sensible order (installs happen before removals, so a package swap never leaves a gap).
6. A new generation is created with `chronos` so you can roll back if it all went wrong (more on that at [[Chronos and Generations]]).

## Repowering the nacelle?

`spin` is clever enough to leave things alone that already match your declaration, if a package is already installed, it won't try to reinstall it. That's usually exactly what you want.

However, you may sometimes you *want* to force everything to be re-laid-down : if you're testing a package build or something got corrupted behind nacelle's back, or you just want the machine to be re-converged onto the declaration no matter what. That's what `repower` is for. It's the Haliade equivalent of `nixos-rebuild switch`, every "already satisfied" check is bypassed, so every declared package is rebuilt and every declared setting is re-applied, even on a machine that was already perfectly in sync. A normal converged `spin` will tell you there's nothing to do; a `repower` will happily redo all of it.

## Configuring the system nacelle

The system definition of the nacelle lives in a single file :

```
/etc/nacelle/definition.lua
```

It's a Lua file that returns a table. Here's a fairly complete one, with comments explaining what's what :

```lua
return {
  -- identity and locale
  hostname     = "haliade",
  timezone     = "Europe/Paris",
  locale       = "en_US.UTF-8",
  hwclock      = "UTC",                -- or "local"
  keymap       = "us",
  console_font = "latarcyrheb-sun16",

  -- boot
  root_partuuid  = "1234abcd-00",      -- root=PARTUUID=... on the kernel cmdline
  kernel_cmdline = "quiet",            -- any extra params you want
  init           = "openrc",           -- openrc, runit, dinit, systemd or shepherd
  boot = {
    timeout      = 15,
    wallpaper    = "boot():/boot/image.png",
    serial       = true,
    serial_speed = 115200,
  },

  -- environment
  environment = {
    EDITOR = "vim",
    TERMINAL = "kitty",
  },

  -- packages
  ["packages-haliade"]  = { "git", "vim", "firefox" },
  ["packages-isolated"] = { "discord" },

  -- subspaces (see the Subspaces and Merging page)
  subspaces       = { "debian", "arch" },
  ["packages-arch"]   = { "wayland-utils" },     -- packages inside the arch subspace
  ["merged-arch"]     = { "steam" },             -- merged onto the host from arch

  -- kernel modules to load at boot
  modules = { "kvm", "kvm-intel" },

  -- services, for whichever init you picked above
  ["rc-services"]    = { "sshd", "NetworkManager", "elogind" },
  ["runit-services"] = {},
  ["dinit-services"] = {},
  ["sysmd-services"] = {},

  -- users, keyed by username
  users = {
    ["gretagen"] = {
      shell    = "/bin/bash",
      groups   = { "wheel", "audio", "video" },
      ssh_keys = { "ssh-ed25519 AAAA... gretagen@haliade" },
    },
  },

  -- ssh daemon
  ssh = {
    enable            = true,
    port              = 22,
    permit_root_login = false,
    authorized_keys   = { "ssh-ed25519 AAAA... gretagen@haliade" },
  },

  -- extra filesystem mounts, on top of the ones the system sets up itself
  fstab = {
    extra_mounts = {
      { uuid = "abcd-1234", mountpoint = "/data", fstype = "ext4" },
    },
  },
}
```

## Keys of the system nacelle

You don't have to declare everything, anything you leave out falls back to a sensible default. Here's every key the system nacelle understands :

**Identity and locale**

- ```hostname``` (string) : the machine's hostname.
- ```timezone``` (string) : a zone name like ```Europe/Paris```, symlinked into ```/etc/localtime```.
- ```locale``` (string) : written to ```/etc/locale.conf```, generated for you if it doesn't exist yet.
- ```hwclock``` (string) : ```UTC``` or ```local```.
- ```keymap``` (string) : the tty keymap. Written to both shapes the different inits read, so it survives an init swap.
- ```console_font``` (string) : the tty font, also written to both shapes.

**Boot**

- ```root_partuuid``` (string) : sets ```root=PARTUUID=...``` on the kernel cmdline.
- ```kernel_cmdline``` (string) : any extra kernel parameters you want appended.
- ```init``` (string) : one of ```openrc```, ```runit```, ```dinit```, ```systemd```, ```shepherd```. Setting this swaps your init system for you (more at [[Init swapping]]).
- ```boot``` (table) : bootloader settings, all optional :
  - ```timeout``` (number) : seconds before the default entry boots.
  - ```wallpaper``` (string) : the boot wallpaper.
  - ```serial``` (boolean) : enable serial console.
  - ```serial_speed``` (number) : serial console speed.

**Environment**

- ```environment``` (table) : key/value pairs written to ```/etc/environment```.

**Packages**

- ```packages-haliade``` (list) : native Haliade packages, installed and removed through zeta. Declaring a list here means anything you *don't* list but had previously declared gets removed, so treat it as the full desired set.
- ```packages-isolated``` (list) : packages to keep in their own isolated store, same idea but kept apart from the normal system.

**Subspaces and merging** (more detail on the [[Subspaces and Merging]] page)

- ```subspaces``` (list) : which distro subspaces you want installed — ```debian```, ```alpine```, ```gentoo```, ```void```, ```fedora```, ```opensuse```, ```arch``` or ```nixos```.
- ```packages-<distro>``` (list) : packages to have *inside* that subspace, e.g. ```packages-arch```.
- ```merged-<distro>``` (list) : packages to merge from that subspace onto the host, e.g. ```merged-arch```. Only glibc distros can be merged.

**Kernel**

- ```modules``` (list) : kernel modules to load at boot.

**Users**

- ```users``` (table) : keyed by username. Each user takes any of :
  - ```shell``` (string) : login shell.
  - ```groups``` (list) : supplementary groups. This is the *full* set — groups you remove from the list get removed from the account.
  - ```ssh_keys``` (list) : public keys to drop into that user's ```authorized_keys```.

  Declaring a user creates it if it's missing. Any user you *don't* declare (with a UID of 1000 or above) gets removed along with their home directory, so list everyone you want to keep.

**Services**

These four are per-init — fill in whichever matches the ```init``` you chose, and leave the rest empty :

- ```rc-services``` (list) : OpenRC services to add to the default runlevel.
- ```runit-services``` (list) : runit services to supervise.
- ```dinit-services``` (list) : dinit services to enable.
- ```sysmd-services``` (list) : systemd services to enable.

All four are add-only : adding a service to the list enables it, but taking it back out won't disable it again. That's deliberate, so a re-sync never silently stops a service you were relying on.

**SSH**

- ```ssh``` (table), all optional :
  - ```enable``` (boolean) : write out an ```sshd_config``` at all.
  - ```port``` (number) : the SSH port.
  - ```permit_root_login``` (boolean) : allow logging in as root.
  - ```authorized_keys``` (list) : keys allowed for root.

**Filesystem**

- ```fstab``` (table) : ```extra_mounts``` is a list of additional mounts, each taking a ```device``` (or ```uuid``` / ```partuuid```), a ```mountpoint```, and optionally ```fstype```, ```options```, ```dump``` and ```pass```. The system sets up the core entries itself — you're just adding to them.

## Configuring the house nacelle

Like the system nacelle, the house nacelle is configured in a single file, but there is a catch : the house nacelle focuses on users' environment, dotfiles, and scripts, and it can run commands. It lives at :

```
/etc/nacelle/houses/house.lua
```

So yes, I'll say it again : it allows you to copy your dotfiles and share them over to any HaliadeSYS machine in a single declarative file. Here's proof with an experiment. We have 2 people, me, and another contributor, throwaway.

- Gretagen's house
<img src="img/nacelle-house-example-1.png" alt="Gretagen's house definition" width="1000">

- Result after sync on throwaway's machine
<img src="img/nacelle-house-example-2.png" alt="the same dotfiles applied on another machine after a sync" width="1000">

As you can see, throwaway has Gretagen's house and exact setup, but how? Simple : the whole setup is one file, and `nacelle spin house` lays it down. Here's how you write one :

```lua
local userhome = "/home/alice" 
-- local home, to save in specific user directories.
-- this is useful so that you do not have to hardcode dirs, and is also easier for sharing houses accross users without needing much manipulation.

return {

  -- Any configuration file goes here.
  --   key   = absolute file path
  --   value = exact content to write
  -- Writes are skipped when the file already matches.
  -- Files removed from this list are left alone (not deleted).

  edit = {
    -- Example: Xorg system wide keyboard config

    -- ["/etc/X11/xorg.conf.d/00-keyboard.conf"] = [[
    -- Section "InputClass"
    --   Identifier "keyboard-all"
    --   Driver "evdev"
    --   MatchIsKeyboard "on"
    --   Option "XkbLayout" "us"
    -- EndSection
    -- ]],

    -- Another example : creating text file for Alice

    -- ["".. userhome .."/hello.txt"] = [[
    -- Hi there! succesfully created declared file!
    --  ]],
  },

  script = {
     -- Example: Script that allows you to track CPU temperature

     -- ["/etc/scripts/temperature.sh"] = [[
     -- #!/bin/bash
     --
     -- while true; do
     --     timestamp=$(date "+%Y-%m-%d %H:%M:%S")
     --
     --     if [ -f /sys/class/thermal/thermal_zone0/temp ]; then
     --         temp_milli=$(cat /sys/class/thermal/thermal_zone0/temp)
     --         temp_c=$(awk "BEGIN {print $temp_milli / 1000}")
     --         echo "[$timestamp] Temperature: ${temp_c}°C"
     --     elif command -v sensors &> /dev/null; then
     --         sensors | grep -E "Core 0|Package id 0|CPU Temp"
     --         echo "[$timestamp]"
     --     else
     --         echo "[$timestamp] Error: No thermal zones or sensors found."
     --         exit 1
     --     fi
     --
     --     sleep 2
     -- done
     -- ]],
  },

  media = {
    -- Example : Downloading a wind turbine image to destination /home/alice/downloads

    -- Directory target: saves the file under its original filename
    -- ["" .. userhome .. "/Downloads/"] = "https://futurewind.nl/futurewind/wp-content/uploads/2019/03/cam5-kleein.jpg",
  },

  command = {
    --   string             = the command; runs on every synchronize
    --   {cmd=, wd=, ...}   = record form;

    -- wd = working directory to run in
    -- cmd = the command in itself

    -- To avoid re-running each time, add a guard:
    --   creates = "/path"     skip when the path already exists
    --   check   = "<cmd>"     skip when this command exits 0

    -- Example: cloning a repository (runs once, thanks to "creates")

    -- { cmd = "git clone https://github.com/gretagen/house-handlers",
    --   wd = "/home/alice",
    --   creates = "/home/alice/house-handlers" },

    -- Example: unconditional command

    -- "echo hello",
  },
}
```

### Keys of the house nacelle

A house only declares four things :

- ```edit``` (table) : files, written out exactly as you write them. This is where your dotfiles go — map a destination path to its content :
  ```lua
  edit = {
    ["/home/gretagen/.config/kitty/kitty.conf"] = "font_size 12\n...",
    ["/home/gretagen/.bashrc"] = "alias ll='ls -l'\n...",
  }
  ```
  This is the heart of the whole dotfile-sharing thing.

- ```script``` (table) : is the same thing as ```edit```, but each file is made executable after it's written. Use it for anything meant to be run :
  ```lua
  script = {
    ["/home/gretagen/bin/startwm"] = "#!/bin/sh\nexec some-wm\n",
  }
  ```

- ```media``` (table) : files to download, mapped from a destination to a URL. Point the key at a directory (note the trailing ```/```) and it'll figure out the filename from the URL, or give it a full path to name it yourself. Files that are already there are left alone :
  ```lua
  media = {
    ["/home/gretagen/wallpapers/"] = "https://example.org/walls/mountains.jpg",
    ["/home/gretagen/logo.png"]    = "https://example.org/logo.png",
  }
  ```

- ```command``` (list) : shell commands to run, in the order you list them. Each one is either just a string, or a table if you want more control :
  ```lua
  command = {
    "git clone https://github.com/gretagen/dotfiles",
    { cmd    = "make install",
      wd     = "/home/gretagen/src/app",     -- run from here
      check  = "test -f /usr/local/bin/app"  -- skip if this succeeds
    },
  }
  ```
  ```wd``` sets the working directory, and ```creates```/```check``` are "is it already done?" tests — if the path exists (```creates```) or the command exits 0 (```check```), that entry is skipped rather than re-run. Commands run under bash, and if one fails, the rest of the sequence is held back so a broken step doesn't get papered over by the ones after it.

Like the system side, a house sync shows you the plan first and asks before applying, and it creates a generation afterwards if you ran it as root.

## Adding an extra generator to the nacelle

You may think you can only declare what's built into the nacelle, but Haliade's nacelle was created with pluggability in mind. How? With extra generators.

Let's say, for example, that you have nix installed on this Haliade system. Nix is a separate package manager, and its packages can't be declared until you give the nacelle a generator for them. That's what an extra generator is : a small drop-in that teaches the nacelle how to converge a whole new kind of thing, so it can be declared right alongside everything else.

### How one fits into the nacelle

Remember that a sync runs a list of generators, and that `definition.lua` is validated against a schema. The nacelle opens two extension points for exactly this :

- a generator is any Lua file in ```/usr/lib/nacelle/generators``` that exposes a ```plan(cfg, sync)``` function, just like the built-in ones ;
- the section it acts on gets its default value and type checking from a *plugin config* in ```/etc/nacelle/plugin-configs```, which the config loader runs automatically on every sync.

Installing a helper package ships both : the generator drops into the first directory, the plugin config into the second. Enable the generator and its section goes live — no editing the nacelle's own files required.

### Turning it on

Once the generator is installed, enable it :

```
nacelle enable-generator system nixpkgs
```

That's all it takes. This edits the system category's enable list at ```/etc/nacelle/enabled_system_generators.lua``` ,the same list ```nacelle see-enabled system``` shows you. Remove a name from it and that generator is disabled ; add one and it runs. Because the list lives in ```/etc``` (not inside any declaration or helper package), neither a declaration update nor installing a helper can ever reset it, only you decide what's enabled.

> Note : the ```--help``` text shipped by the current helper packages still names the older path, ```/etc/nacelle/enabled_modules.lua```. That file is still read as a fallback, and the nacelle will print a note asking you to rename it. Using ```nacelle enable-generator``` writes the current file for you, so you can ignore that path entirely.

### What the plugin config buys you

Your ```/etc/nacelle/definition.lua``` already accepts any section you write in it, but a section on its own does nothing. An enabled generator is what makes it act. The plugin config is what lets that section parse properly : it gives the new section a default value and type checking, exactly like the built-in sections have, so a mistyped section is reported instead of silently ignored.

For example, the nixpkgs helper ships ```/etc/nacelle/plugin-configs/nixpkgs.lua```, which is why the ```["nixpkgs"]``` section works out of the box once the generator is enabled.

### The packaged helpers

Extra generators ship as packages you can install with zeta. Each one adds a section, drives its own backend, and comes with a small ```--verify``` check so you can confirm the backend is ready before syncing :

So, with the nix generator enabled, a section like this is all it takes to declare nix packages :

```lua
["nixpkgs"] = {
  "nixpkgs#fastfetch",
  "nixpkgs#ripgrep",
  "github:guibou/nixGL",
}
```

Then just ```nacelle spin system```, and they're installed alongside everything else in your declaration.

### What they all have in common

A couple of design choices are shared across every helper, and they're worth knowing :

- **Installs are system-wide, not per-user.** Each generator deliberately installs into a shared, system-level location, nix's system profile, guix's shared profile, flatpak with ```--system``` so that a sync run as root makes the packages visible to *every* user, not just root. (A bare ```nix profile add```, by contrast, would drop them into root's private profile that nobody else's ```PATH``` reads.)
- **They only ever remove what they declared.** Each generator records the entries it added, in ```/var/db/declared-<section>```, and only ever removes entries from that record. A package you installed yourself by hand is never yanked out from under you by the declaration. This is what makes Haliade imperative-declarative. And because the record is written only after an install actually succeeds, a declined prompt or a failed install is simply retried on the next sync instead of being silently forgotten.
- **A missing backend warns, it doesn't crash.** If the tool isn't installed, the generator plans nothing and tells you why, so one absent package manager can't fail an otherwise fine sync.

After setting up a helper, you'll be able to declare exactly what you wanted to declare, right in your existing definition.

The Nacelle is one of the most important components of HaliadeSYS, it is what makes HaliadeSYS declarative in the first place, without it, Haliade would not be a hybrid imperative-declarative system.
