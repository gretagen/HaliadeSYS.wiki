Some things about virtual machines :

- For VirtualBox , if you are using it, make sure the UEFI parameter in it is active, and that you are running the live disk image in x86_64 mode.
- For HyprV, it is known to have issues, currently, I am unable to fix them.
- For Qemu, it depends really. I'm not sure, so feel free to report issues.

## Booting the live iso

Now that you have an iso and made sure the requirements of your machine are correct, you're now ready to boot into Haliade's live iso disk image.

You must first flash it with either dd, or use a gui helper (Rufus, Impression, etc)...

About ventoy... :

- Ventoy is known to have issues with Haliade's bootloader, even though it depends on your situation, Haliade may sometimes boot into the bootloader, or simply not boot at all, this is because ventoy does not support Haliade's primary bootloader, which is Limine.

After you are done flashing the iso, your must rebooot into  firmware, and select the drive in which the HaliadeSYS iso disk image is burned on, and then select it for boot override, If done correctly, you should see this :

![Limine live boot menu](img/limine-live.jpg)

You should boot into the first option, which is HaliadeSYS live-env (because there is no other option)
We will now proceed with the installation process.

## Installing HaliadeSYS

The HaliadeSYS installation is very very easy, it'll take 2 seconds of your time, most likely...

(For beginners, this is likely the time you should turn back, if you have difficulty setting up or installing linux systems manually without a GUI, please do not proceed with the installation of this distribution, as you will mostly operate it using the terminal.)

The HaliadeSYS installation is very easy, it'll take 2 seconds of your time, most likely...

Fun thing to note : 

- The installation of HaliadeSYS does not require an internet connection and can be done fully offline, the boostrapper saves everything you do in the live iso to the real system if you choose to install Haliade (Learn more below).

when booting into HaliadeSYS, it'll mount your live drive, display a little animation, and will start the OpenRC init system (see more at https://en.wikipedia.org/wiki/OpenRC)

If you have booted successfully, you should see a login like this :

![Login](img/login.jpg)

Login as root, the password is "root"

set up your keymap using loadkeys, if you use QWERTY, this step is not needed.
If you are an experienced user, you may also notice that the shell is different, this shell is thesh (learn more at https://github.com/gretagen/HaliadeSYS/wiki/TheSH)

![loadkeys](img/loadkeys.jpg)

To partition our drives, we will use an command called cfdisk (learn more at https://en.wikipedia.org/wiki/Cfdisk)
This is the recommended partition tool, but you are free to use any partition tool you want.

locate your drive with lsblk with the disk you want to install haliade on :

![lsblk](img/lsblk.jpg)

In which the disk I want to install Haliade on is sda, which is located at /dev/sda
typing "cfdisk" alone will default to sda, but depending on how many drives you have , sda is the live environment itself,
so it is extremely important to locate which drive you want Haliade to be installed on.

In some case, in partitions where an OS is already installed on, you do not need to create these 2 partitions, but only need to repartition or repurpose these drives.

(You need to be EXTREMELY careful when manipuling ANY partition tool, one wrong use, and it might result into data loss!)

We will create 2 partitions, 

- The boot partition, being between 1 or 2 gb
- The root partition, covering the full drive.

Using the NEW button of cfdisk, I create these 2 partitions I have listed above 
your result should be looking like this : 

![Login](img/cfdisk-result.jpg)

Now WRITE your partitions, type "yes" when it asks you to write the partition table to disk, and then quit, the disks should sync, and your partitions should save, check lsblk again : .

![lsblk-again](img/lsblk-again.jpg)

Nice! our disks have been partitioned correctly!
As we see here : 

- sda1 is our boot device, which is 1.5 G
- sda2 is our root device, which covers my whole drive.

We are now ready to bootstrap and install the OS, this is done using the zstrappa command, syntax is :

`zstrappa --uefi [root-device] [boot-device]`

so the command to install for me would be : 

![zstrappa-example](img/zstrappa-example.jpg)

Adapt these to your partitions, and then enter.
WARNING :

- (THIS WILL WIPE THE WHOLE DRIVE'S DATA, CHECK THE PARTITIONS.)

As a failsafe, zstrappa will ask you if you want to bootstrap the system, type "y" and enter, zstrappa will then convert the root drive to BTRFS (see more at https://en.wikipedia.org/wiki/Btrfs) and the boot drive to FAT32 (see more at https://en.wikipedia.org/wiki/File_Allocation_Table#FAT32) you will then see a fountain of text that looks like this :

![zstrappa-fountain](img/zstrappa-fountain.jpg)

relax, this is just zstrappa copying everything in the live to your partitions, including everything you may have possibly done inside the live iso is kept inside the installed system.

when the bootstrapper is done, the fountain will stop, and will then add a boot entry to your firmware (so you can boot into the installed system), and it'll tell you to reboot, after reboot, you should see this : 

![Limine boot menu after install](img/limine-installed.jpg)

You will see 2 entries : 
The normal entry
and the "Generations" entry (see more at https://github.com/gretagen/HaliadeSYS/wiki/Chronos-and-Generations)

And you have now finished installing Haliade!
booting into the live, you will notice there's no longer a boot animation, and that OpenRC will start immediately with the login directly.
If you haven't changed the password, login is root, and password is root, as always.

## Post-install

Now that you've installed it, you must learn how to use the OS before we proceed to set up, you'll first learn thesh, the package manager, and finally the nacelle, these is the 3 things you need to learn to survive using HaliadeSYS.

If you want, you'll then learn the other features.

## TO CONNECT TO THE INTERNET VIA WIRELESS / Wi-FI

Use the "iwtui" command, and select your network. if it does not open, retry it again, it should, after that, type "reset" inside your terminal, however, "iwtui" should start in any terminal when you run a DE or WM, it is only a problem with the TTY.