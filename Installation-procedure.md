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

when booting into HaliadeSYS, it'll mount your live drive, display a little animation, and will start the OpenRC init system (see more at https://en.wikipedia.org/wiki/OpenRC)

If you have booted successfully, you should see a login like this :

![Login](img/login.jpg)

Login as root, the password is "root"