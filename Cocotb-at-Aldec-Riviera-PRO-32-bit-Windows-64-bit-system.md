To get the cocotb working with Riviera-PRO 32-bit you have to provide additional steps:
1. Follow the official guide at http://cocotb.readthedocs.io/
2. Execute the endian_swapper example with additional ARCH switch:
   cd cocotb/examples/endian_swapper/tests
   make SIM=aldec ARCH=i686 TOP_LEVEL=VHDL GUI=1

As a result libvhpi.dll is generated but Riviera-PRO simulation ends with warning:
  # PLI: Loading library 'libvhpi.dll'
  # PLI:  Cannot load the "libvhpi.dll" library. The library does not exist or is corrupted.
  # PLI:  The specified procedure could not be found. 
The libvhpi.dll exists so the problem is caused rather by some not linked procedures. 

Workaround:
3. Set the Riviera-PRO/bin paths as a first one at Windows System PATH environment variable.
4. Execute Riviera-PRO directly from Windows (without installed mingw/msys environment)
5. Set the 'usr' and 'pyt' paths and then recompile all dll files using gcc from Riviera-PRO distribution.
  Just execute following script in Riviera-PRO console:

`set usr "D:/MinGW/msys/1.0/home/user"`
`set pyth "d:/Python27"`
`cd $usr/cocotb/cocotb/share/lib/utils`
`gcc -m32 -g -DDEBUG -shared -DALDEC -c -I$usr/cocotb/cocotb/share/include -Id:\Python27\include  -o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/cocotb_utils.o cocotb_utils.c`
`gcc -m32 -g -DDEBUG -shared -DALDEC -shared -Wl,-no-undefined -Wl,-enable-runtime-pseudo-reloc-v2 -Wl,--enable-auto-import -L/d/Python27/libs -o $usr/cocotb/examples/endian_swapper/tests/build/libs/i686/libcocotbutils.dll $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/cocotb_utils.o`
`cd $usr/cocotb/cocotb/share/lib/embed`
`gcc -m32 -g -DDEBUG -shared -DPYTHON_SO_LIB=Python27.dll -DALDEC -c -I$usr/cocotb/cocotb/share//include -I$pyt/include  -o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/gpi_embed.o gpi_embed.c`
`gcc -m32 -g -DDEBUG -shared -DPYTHON_SO_LIB=Python27.dll -DALDEC -shared -Wl,-no-undefined -Wl,-enable-runtime-pseudo-reloc-v2 -Wl,--enable-auto-import -L$pyt/libs -o $usr/cocotb/examples/endian_swapper/tests/build/libs/i686/libcocotb.dll $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/gpi_embed.o   -lPython27 -lgpilog -lcocotbutils -L$usr/cocotb/examples/endian_swapper/tests/build/libs/i686`
`cd $usr/cocotb/cocotb/share/lib/gpi`
`g++ -m32 -g -DDEBUG -shared -DVPI_CHECKING -DLIB_EXT=dll -DSINGLETON_HANDLES -DALDEC -c -I$usr/cocotb/cocotb/share//include -Id:\Python27\include  -o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/GpiCbHdl.o GpiCbHdl.cpp`
`g++ -m32 -g -DDEBUG -shared -DVPI_CHECKING -DLIB_EXT=dll -DSINGLETON_HANDLES -DALDEC -c -I$usr/cocotb/cocotb/share//include -Id:\Python27\include  -o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/GpiCommon.o GpiCommon.cpp`
`gcc -m32 -g -DDEBUG -shared -DALDEC -shared -Wl,-no-undefined -Wl,-enable-runtime-pseudo-reloc-v2 -Wl,--enable-auto-import -L/d/Python27/libs -o $usr/cocotb/examples/endian_swapper/tests/build/libs/i686/libgpi.dll  $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/GpiCbHdl.o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/GpiCommon.o  -lcocotbutils -lgpilog -lcocotb -lstdc++ -L$usr/cocotb/examples/endian_swapper/tests/build/libs/i686`
`cd $usr/cocotb/cocotb/share/lib/simulator`
`gcc -m32 -g -DDEBUG -shared  -DALDEC -c -I$usr/cocotb/cocotb/share//include -I$pyt/include  -o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/simulatormodule.o simulatormodule.c`
`gcc -m32 -g -DDEBUG -shared  -DALDEC -shared -Wl,-no-undefined -Wl,-enable-runtime-pseudo-reloc-v2 -Wl,--enable-auto-import -L$pyt/libs -o $usr/cocotb/examples/endian_swapper/tests/build/libs/i686/libsim.dll $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/simulatormodule.o   -lcocotbutils -lgpi -lgpilog -lPython27 -L$usr/cocotb/examples/endian_swapper/tests/build/libs/i686`
`#ln -sf libsim.dll $usr/cocotb/examples/endian_swapper/tests/build/libs/i686/simulator.pyd`
`cd $usr/cocotb/cocotb/share/lib/vhpi`
`g++ -m32 -g -DDEBUG -shared -DVHPI_CHECKING -DALDEC -c -I$usr/cocotb/cocotb/share//include -Id:\Python27\include  -o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/VhpiImpl.o VhpiImpl.cpp`
`g++ -m32 -g -DDEBUG -shared -DVHPI_CHECKING -DALDEC -c -I$usr/cocotb/cocotb/share//include -Id:\Python27\include  -o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/VhpiCbHdl.o VhpiCbHdl.cpp`
`gcc -m32 -g -DDEBUG -shared -DALDEC -shared -Wl,-no-undefined -Wl,-enable-runtime-pseudo-reloc-v2 -Wl,--enable-auto-import -L$pyt/libs -o $usr/cocotb/examples/endian_swapper/tests/build/libs/i686/libvhpi.dll  $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/VhpiImpl.o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/VhpiCbHdl.o  -laldecpli -lgpilog -lgpi -lstdc++ -L$aldec/bin -L$usr/cocotb/examples/endian_swapper/tests/build/libs/i686`
`cd $usr/cocotb/cocotb/share/lib/vpi`
`g++ -m32 -g -DDEBUG -shared -DVPI_CHECKING -DALDEC -c -I$usr/cocotb/cocotb/share//include -Id:\Python27\include  -o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/VpiImpl.o VpiImpl.cpp`
`g++ -m32 -g -DDEBUG -shared -DVPI_CHECKING -DALDEC -c -I$usr/cocotb/cocotb/share//include -Id:\Python27\include  -o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/VpiCbHdl.o VpiCbHdl.cpp`
`gcc -m32 -g -DDEBUG -shared -DALDEC -shared -Wl,-no-undefined -Wl,-enable-runtime-pseudo-reloc-v2 -Wl,--enable-auto-import -L$pyt/libs -o $usr/cocotb/examples/endian_swapper/tests/build/libs/i686/libvpi.dll  $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/VpiImpl.o $usr/cocotb/examples/endian_swapper/tests/build/obj/i686/VpiCbHdl.o  -laldecpli -lgpilog -lgpi -lstdc++ -L$aldec/bin -L$usr/cocotb/examples/endian_swapper/tests/build/libs/i686`

6. start endian_swapper example once more under mingw/msys:
  cd cocotb/examples/endian_swapper/tests
  make SIM=aldec ARCH=i686 TOP_LEVEL=VHDL GUI=1

Verified at Windows 10 64-bit and Riviera-PRO version 2019.04.134.7332 built for Windows on May 10, 2019.