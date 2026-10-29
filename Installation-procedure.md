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
Fun thing to note : The installation of HaliadeSYS does not require an internet connection and can be done fully offline, the boostrapper saves everything you do in the live iso to the real system if you choose to install Haliade (Learn more below).

when booting into HaliadeSYS, it'll mount your live drive, display a little animation, and will start the OpenRC init system (see more at https://en.wikipedia.org/wiki/OpenRC)

If you have booted successfully, you should see a login like this :

![Login](img/login.jpg)

Login as root, the password is "root"

set up your keymap using loadkeys, if you use QWERTY, this step is not needed.
If you are an experienced user, you may also notice that the shell is different, this shell is thesh (learn more at [link-placeholder])

The installation of HaliadeSYS does

![Login](img/loadkeys.jpg)

To partition our drives, we will use an command called cfdisk (learn more at https://en.wikipedia.org/wiki/Cfdisk)
This is the recommended partition tool, but you are free to use any partition tool you want.

locate your drive with lsblk with the disk you want to install haliade on :

![Login](img/lsblk.jpg)

In which the disk I want to install Haliade on is sda, which is located at /dev/sda
typing "cfdisk" alone will default to sda, but depending on how many drives you have , sda is the live environment itself,
so it is extremely important to locate which drive you want Haliade to be installed on.

(You need to be EXTREMELY careful when manipuling ANY partition tool, one wrong use, and it might result into data loss!)

We will create 2 partitions, 

- The boot partition, being between 1 or 2 gb
- The root partition, covering the full drive.



It should be looking like this



