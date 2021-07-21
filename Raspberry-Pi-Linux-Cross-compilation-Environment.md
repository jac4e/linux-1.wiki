This environment can be used to [cross-compile the Raspberry Pi OS kernel](https://www.raspberrypi.org/documentation/linux/kernel/building.md) from a Linux, Windows, or Mac workstation using Docker.

This build configuration has only been tested with the Raspberry Pi 4, CM4, and Pi 400, and run on macOS.

## Bringing up the build environment

  1. Make sure Docker is installed.
  2. Download [this](https://raw.githubusercontent.com/geerlingguy/raspberry-pi-pcie-devices/master/extras/cross-compile/Dockerfile) Dockerfile
  2. Build the Docker image you'll use for compilation inside the directory containing the Dockerfile: `docker build -t cross-compile .`
  3. Run an instance of the Docker image:

     ```
     docker run --device /dev/fuse --cap-add SYS_ADMIN --name cross-compile -it cross-compile bash
     ```

You will be dropped into a shell inside the container's `/build` directory. From here you can work on compiling the kernel.

> After you `exit` out of that shell, the Docker container will stop, but will not be removed. If you want to jump back into it, you can run `docker start cross-compile` and `docker attach cross-compile`.

## Compiling the Kernel

  1. Clone the linux repo (or clone a fork or a different branch):

     ```
     git clone --depth=1 -b rpi-5.4.y https://github.com/jac4e/linux.git
     ```

  2. Run the following commands to make the .config file:

     ```
     cd linux
     make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- bcm2711_defconfig
     ```

  3. Edit the .config using menuconfig:

     ```
     make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig
     ```

  4. Select ```Device Drivers```, ```Multimedia Support```, ```Media USB Adapters```

  5. Find ```Turbosight TBS5520se support``` and press `Y` to include it 

  6. Compile the Kernel where ```-jn``` is the number of cores to use i.e if you want to use 8 cores specify ```-j8```:

     ```
     make -jn ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- zImage modules dtbs
     ```

## Copying built Kernel via remote SSHFS filesystem

It is most convenient to manage the built modules by copying them over to a running Pi, instead of doing a microSD card swap dance every time you recompile.

One prerequisite for this particular method is to set a `root` password on the Pi and allow root password login (there are other more secure ways... this is for convenience!).

### Configuring Root Password SSH login on the Pi

Logged into the Pi with SSH, run `sudo su`, then `passwd`, and set a password.

Edit the `/etc/ssh/sshd_config`, find the `PermitRootLogin` line, uncomment it, and change the value from `prohibit-password` to `yes`. (And comment out `PasswordAuthentication` if that line is set to `no`.)

Restart SSHD:

```
sudo systemctl restart sshd
```

Now make sure you can SSH into the Pi as `root` from the cross-compile VM, with:

```
ssh root@10.0.100.119
```

### Setting up an SSHFS mount

Mount the Pi's filesystems into the cross-compile environment (requires `sshfs`):

```
mkdir -p /mnt/pi-ext4
mkdir -p /mnt/pi-fat32
sshfs root@[ip]:/ /mnt/pi-ext4
sshfs root@[ip]:/boot /mnt/pi-fat32
```

Install the kernel modules onto the drive:

```
env PATH=$PATH make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- INSTALL_MOD_PATH=/mnt/pi-ext4 modules_install
```

Copy the kernel and DTBs onto the drive:

```
cp arch/arm64/boot/zImage /mnt/pi-fat32/kernel-tbs5520se.img
cp arch/arm/boot/dts/*.dtb /mnt/pi-fat32/
cp arch/arm64/boot/dts/overlays/*.dtb* /mnt/pi-fat32/overlays/
cp arch/arm64/boot/dts/overlays/README /mnt/pi-fat32/overlays/
```

On the Pi, edit /boot/config.txt and add the following line

```
kernel=kernel-tbs5520se.img
```

Unmount the filesystems:

```
umount /mnt/pi-ext4
umount /mnt/pi-fat32
```

Reboot the Pi and _voila!_, you're done!