# Build

To build an image for the [TE0803-01-03-1EA-S Starter Kit](https://shop.trenz-electronic.de/en/TE0803-01-03-1EA-S-TE0803-01-03-1EA-S-Starter-Kit-with-Zynq-UltraScale-FPGA-Module?c=373) we need:

## Yocto

To get more information about yoctoproject go [here](https://www.yoctoproject.org/).

This are the dependencies we have to install.

```
sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
   build-essential chrpath socat libsdl1.2-dev xterm
```

## Get an image

To create an image we need to clone first this repository

```
git clone -b rocko git://git.yoctoproject.org/poky.git
```

Once we have it we go inside the *poky* folder and download the next layers:

```
git clone -b rocko https://github.com/Xilinx/meta-xilinx.git
```
```
git clone https://github.com/jlamperez/meta-te0803-3eg-tebf0808.git
```

Now we source poky enviroment to create the build folder

```
source oe-init-build-env
```

Now inside build folder we need to change some configuration files located in:

* *conf/local.conf*

Inside this file we need to change the machine number and add parallel thread execution variables

```
MACHINE ??="te0803-3eg-tebf0808-zynqmp"
```

```
#
# Parallel thread execution
#
CONFIG_YOCTO_BB_NUMBER_THREADS="8"
CONFIG_YOCTO_PARALLEL_MAKE="-j 8"
```

* *conf/bblayers.conf*

Inside this file we need to add the used layers.

```
BBLAYERS ?= " \
  /path/to/Trenz_TE0803_and_TE0808/yocto/poky/meta \
  /path/to/Trenz_TE0803_and_TE0808/yocto/poky/meta-poky \
  /path/to/Trenz_TE0803_and_TE0808/yocto/poky/meta-yocto-bsp \
  /path/to/Trenz_TE0803_and_TE0808/yocto/poky/meta-xilinx/meta-xilinx-bsp \
  /path/to/Trenz_TE0803_and_TE0808/yocto/poky/meta-te0803-3eg-tebf0808 \ 
  "
```

Finally execute bitbake with:

```
bitbake core-image-minimal
```

or

```
bitbake core-image-tebf0808
```