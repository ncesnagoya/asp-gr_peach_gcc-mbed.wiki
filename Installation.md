# Download 

## Get ARM tool chain

Please visit to http://gnuarmeclipse.github.io/toolchain/install/ and install ARM Tool chain.

## Get kernel source code
`git clone https://github.com/ncesnagoya/asp-gr_peach_gcc-mbed.git`

## Get kernel configurator for TOPPERS RTOS.

`cd asp-gr_peach_gcc-mbed/asp-1.9.2-utf8/cfg/cfg`

### For MacOS X

`wget http://toppers.jp/download.cgi/cfg-osx-static-1_9_5.tar.gz`

`tar zxvf cfg-osx-static-1_9_5.tar.gz`

# Run example programs
### blinky (blink the RGB LED)
`cd asp-gr_peach_gcc-mbed/examples/blinky`

`make depend; make`

Then, a binary file (asp.bin) will be download automatically to your GR-PEACH.

### httpsample (example for http server)
`cd asp-gr_peach_gcc-mbed/examples/blinky`

`make depend; make`

You can find the IP address assigned to your GR-PEACH in the serial output.

Please check the serial output at first, then access the IP address (e.x. http://192.168.2.30/web_top.htm) by your web browser. 

# Check serial output from GR-PEACH.
`screen /dev/tty.usbmodem1412 115200`

To exit the screen, type Ctrl a+k.
