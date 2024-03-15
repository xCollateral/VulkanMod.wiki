# Installation on Linux explained step by step

## Introduction
It can be tricky for a newcomer to make the mod work, especially if you have a DIY-distro such as Archlinux, Voidlinux, Gentoo or NixOS. <br>
This wiki page will explain to you the basics of Vulkan on linux, and will provide you several installation guides, depending on your distribution. <br>
If you made sure to install the mod in the correct conditions (refer to the [install](./Install) wiki page) and yet the mod doesn't start, make sure you have the Vulkan libs installed.

First of all you must know that in the Linux world, there are 2 types of drivers (also called modules), both don't do the same thing:

### Kernel Modules
They are baked into the kernel if they are open source, or integrated with the Dynamic Kernel Module System (DKMS). These are in charge of making your GPU comprehend instructions sent by the kernel. <br>

Here are a few example of them:
- `AMDGPU` for AMD GPUs (Open-source)
- `i915` for Intel GPUs (Open-source)
- `nvidia` for Nvidia GPUs (Proprietary)
- `nouveau` for Nvidia GPUs as well (Open-source)

### Userspace modules
Those are installed by the user, in the userspace (hence, name), the system could theorically run without them, but in our case, they provide drivers and libraries for graphical APIs (such as Vulkan). <br>

Most of open-source Vulkan drivers on linux are provided by the [mesa stack](https://www.mesa3d.org/). <br>
For sake of simplifying the wiki, we'll focus on the mesa stack and the proprietary solution for nvidia only.

A handful of examples, for the Vulkan API:
-   `radeon-vulkan` (a.k.a `RADV`) for AMD GPUs (Open-source)
-   `vulkan-intel` for intel GPUs (Open-source)
-   `nvidia-vulkan` (a.k.a `NVK`) for nvidia GPUs (Open-source)


# How to install Vulkan userspace driver
Make sure to follow the steps according to your linux distribution and your configuration (Open vs Proprietary). <br>

For nvidia proprietary only we'll see how to install both the kernel module and the userspace Vulkan module. <br>
We recommend installing the DKMS version of the kernel module, as it will rebuild itself for the kernel updates overtime automatically. <br>

## <a href="https://www.debian.org"> <img src="./pics/Debian.svg" width="20" height="20"/> </a> Debian (and derivatives, e.g Ubuntu; Zorin; Mint; PopOS)

### Nvidia - Proprietary
1. We install the drivers (kernel + userspace modules)      <br>
`sudo apt install nvidia-driver-dkms firmware-misc-nonfree` <br>

1. You should reboot your machine afterwards                <br>
`sudo reboot`                                               <br>

<!-- Unsupported yet
### Nvidia - Open-source (not recommended as of 09/03/2024)
-->

### AMD & Intel
1. We need to install the mesa vulkan modules               <br>
`sudo apt install mesa-vulkan-drivers`                      <br>


## <a href="https://archlinux.org/"> <img src="./pics/Arch.svg" width="20" height="20"/> </a> Archlinux (and derivatives, Arco, EndeavourOS, Artix, Manjaro)

### Nvidia - Proprietary
1. We install the drivers (kernel + userspace modules)      <br>
`sudo pacman -S nvidia-dkms nvidia-settings nvidia-utils`   <br>

1. You should reboot your machine afterwards                <br>
`sudo reboot`                                               <br>

### Nvidia - Open-source (Experimental - not recommended as of 09/03/2024)
>As of 10/03/24, nvk is only accessible through the AUR as a git version. <br>
>The module should make its way by default [soon-ish](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/27832). <br>

1. To install the git version (without an aur helper)
```
git clone https://aur.archlinux.org/vulkan-nouveau-git.git;
cd vulkan-nouveau-git;
makepkg -si;
```

> Note: Unlike the Proprietary driver, a reboot is not required.    <br>

### AMD
1. We need to install the RADV module                               <br>
`sudo pacman -S vulkan-radeon`                                      <br>


### Intel
1. We need to install the vulkan intel module                       <br>
`sudo pacman -S vulkan-intel`                                       <br>



## <a href="https://voidlinux.org/"> <img src="./pics/Void.svg" width="20" height="20"/> </a> Voidlinux

### Nvidia - Proprietary
1. We install the drivers (kernel + userspace modules)      <br>
`sudo xbps-install -S nvidia-dkms nvidia-libs`              <br>

1. You should reboot your machine afterwards                <br>
`sudo reboot`                                               <br>

<!-- Unsuported yet
### Nvidia - Open-source (not recommended as of 09/03/2024)
-->

### AMD
1. We need to install the RADV module                               <br>
`sudo xbps-install -S mesa-vulkan-radeon`                           <br>

### Intel
1. We need to install the Vulkan intel module                      <br>
`sudo xbps-install -S mesa-vulkan-intel`                           <br>



## <a href="https://fedoraproject.org/"> <img src="./pics/Fedora.svg" width="20" height="20"/> </a> Fedora
### Nvidia - Proprietary
For the proprietary driver, you should install the package provided by RPM Fusion <br>

1. We install the drivers (kernel + userspace modules)      <br>
`sudo dnf install akmod-nvidia`                             <br>

1. You should reboot your machine afterwards                <br>
`sudo reboot`                                               <br>

<!-- Unsuported yet
### Nvidia - Open-source (not recommended as of 09/03/2024)
-->

### AMD & Intel
1. We need to install the vulkan modules for both Intel and AMD GPUs    <br>
`dnf install mesa-vulkan-drivers`                                       <br>
