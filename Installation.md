# Download 

## Get kernel source code
`git clone https://github.com/ncesnagoya/asp-gr_peach_gcc-mbed.git`

## Get kernel Configurator 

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
