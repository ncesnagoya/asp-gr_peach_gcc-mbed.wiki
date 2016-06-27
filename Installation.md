# Download 

## Get ARM tool chain

Please visit to http://gnuarmeclipse.github.io/toolchain/install/ and install ARM Tool chain.

## Get kernel source code

Type the following command in your terminal, or download the zip file and unzip it.

`$ git clone https://github.com/ncesnagoya/asp-gr_peach_gcc-mbed.git`

## Get the kernel configurator for TOPPERS kernel

`$ cd asp-gr_peach_gcc-mbed/asp-1.9.2-utf8/cfg/cfg`

### For MacOS X

`$ wget http://toppers.jp/download.cgi/cfg-osx-static-1_9_5.tar.gz`

`$ tar zxvf cfg-osx-static-1_9_5.tar.gz`

### For Windows

`$ wget http://toppers.jp/download.cgi/cfg-mingw-static-1_9_5.zip`

### For Linux

`$ wget http://toppers.jp/download.cgi/cfg-linux-static-1_9_5.gz`

### Source code

You can get the source code of the kernel configurator at http://toppers.jp/cfg-download.html. 

Please read TOPPERS License (http://toppers.jp/en/license.html) before re-distribution of your modified source code.

# Run example programs

## blinky (blink the RGB LED)
`$ cd asp-gr_peach_gcc-mbed/examples/blinky`

`$ make depend; make`

Then, a binary file (asp.bin) will be download automatically to your GR-PEACH.

## httpsample (example for http server)
`$ cd asp-gr_peach_gcc-mbed/examples/blinky`

`$ make depend; make`

Connect your GR-PEACH and your PC by using an Ethernet cable.

You can find the IP address assigned to your GR-PEACH in the serial output.

Please check the serial output, then access the IP address (e.x. http://192.168.2.30/web_top.htm) by your web browser. 

# Check serial output from GR-PEACH.
`$ screen /dev/tty.usbmodem1412 115200`

To exit the screen, type Ctrl A+K.
