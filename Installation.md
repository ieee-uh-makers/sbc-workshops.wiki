## Virtual Machine
One of the best ways to get started experimenting with Linux is to install it in a virtual machine. [Virtual Box][virtualbox] is freely available virtualization software which lets you run Ubuntu on your computer without messing with dual booting / partitioning.

1. Download and install [Virtualbox][virtualbox]
2. Download an [Ubuntu 18.04 Disc Image][ubuntu]
3. Create a Linux virtual machine, choosing the disc Ubuntu disc image as the installation media.
4. Run through the installation process
5. You now should be able to login to your Ubuntu VM

## Installation for Jetson

1. Download the [Jetson Nano SD Card Image][nanosd]
2. Download and install [Etcher][etcher]
3. Insert a Micro SD card into your computer, and use Etcher to write the image to the SD card. You may need a USB SD card adapter for this step.
4. Insert the micro SD card into the Jetson Nano
5. Connect a keyboard, mouse, and monitor. 
6. Connect the power to the Jetson Nano
7. Follow the installation process on the screen when prompted

## Installation for RaspberryPi

1. Download an [Ubuntu Mate SD Card Image][pisd]
2. Download and install [Etcher][etcher]
3. Insert a Micro SD card into your computer, and use Etcher to write the image to the SD card. You may need a USB SD card adapter for this step.
4. Insert the micro SD card into the Raspberry Pi
5. Connect a keyboard, mouse, and monitor. 
6. Connect the power to the Raspberry Pi
7. Follow the installation process on the screen when prompted

[etcher]: https://www.balena.io/etcher/
[virtualbox]: https://www.virtualbox.org/
[ubuntu]: https://www.ubuntu.com/download/desktop
[pisd]: https://ubuntu-mate.org/raspberry-pi/
[nanosd]: https://developer.nvidia.com/embedded/dlc/jetson-nano-dev-kit-sd-card-image