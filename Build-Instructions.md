These instructions are for a computer running Ubuntu 14.04.

## Toolchain Setup

1. Install the 32-bit library dependencies:<br>
<code>sudo apt-get install lib32bz2-1.0 lib32ncurses5 lib32tinfo5 lib32z1 libc6-i386</code>
2. Download the ARM GCC toolchain:<br> <https://launchpad.net/gcc-arm-embedded/5.0/5-2016-q1-update/+download/gcc-arm-none-eabi-5_3-2016q1-20160330-linux.tar.bz2>
3. Extract to your location of choice (e.g. `/opt/gcc-arm-none-eabi/gcc-arm-none-eabi-5_3-2016q1`)
4. Add the `bin` folder to your path. For example, if you used the same path as above, add the following line to the end of your `~/.bashrc` file:<br>
<code>export PATH="/opt/gcc-arm-none-eabi/gcc-arm-none-eabi-5_3-2016q1/bin:$PATH"</code>

## Build the firmware

First, clone the repository
```sh
git clone https://github.com/BYU-MAGICC/ROSflight2.git
cd ROSflight2
```

Then, pull the BreezySTM32 and mavlink submodules
```sh
git submodule update
git submodule init
```

Then Just type `make`.

To delete all built objects, type `make clean`.

## Flash the firmware

1. Download and install the stm32flash utility: 

```bash
git clone git://git.code.sf.net/p/stm32flash/code stm32flash-code
cd stm32flash-code
sudo make install
cd ..
rm -rf stm32flash-code
```

2. short the boot pins, and restart the naze.
3. `make flash`

## Listen to printf statements on the naze

`make listen`


