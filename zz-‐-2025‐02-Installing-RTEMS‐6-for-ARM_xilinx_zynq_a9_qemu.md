This page is historical, see
[RTEMS Installation on epics-docs](https://docs.epics-controls.org/en/latest/getting-started/installation-rtems.html)

```
#!/bin/bash

#RTEMS development
export RTEMS_VERSION=6
export RTEMS_ARCH=arm
export RTEMS_BSP=xilinx_zynq_a9_qemu
export RTEMS_ROOT=/home/rtems/DLS_Codeathlon_ARM_RUN/rtems/${RTEMS_VERSION}

#install rsb and rtems arm tools
# comment by Chris Johns, the link to git://git.rtems.org/ would be a
#more long term URL to use.
#git clone https://github.com/RTEMS/rtems-source-builder.git rsb
git clone git://git.rtems.org/rtems-source-builder.git rsb
cd rsb
cd rtems
../source-builder/sb-set-builder --jobs=20 --prefix=${RTEMS_ROOT} ${RTEMS_VERSION}/rtems-${RTEMS_ARCH}

export PATH=${RTEMS_ROOT}/bin:${PATH}

cd ../..
# building kernel
git clone git://git.rtems.org/rtems.git kernel
cd kernel
./waf bspdefaults --rtems-bsps=${RTEMS_ARCH}/${RTEMS_BSP} > config.ini
sed -i \
-e "s|RTEMS_POSIX_API = False|RTEMS_POSIX_API = True|" \
-e "s|BUILD_TESTS = False|BUILD_TESTS = True|" \
config.ini

./waf configure --prefix=${RTEMS_ROOT}
./waf
./waf install


#Run qemu-tests
#qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial \
#    null -serial mon:stdio -nographic \
#    -net nic,model=cadence_gem -net vde,id=vde0,sock=/tmp/vde1 \
#    -kernel myapp.exe \
#    -s -S

cd ..
# Add freebsd network
git clone https://github.com/RTEMS/rtems-libbsd.git
cd rtems-libbsd/
git checkout 6-freebsd-12
git submodule init
git submodule update rtems_waf

./waf configure --prefix=${RTEMS_ROOT} --rtems-bsps=${RTEMS_ARCH}/${RTEMS_BSP} --buildset=buildset/default.ini
./waf
./waf install
#another test
#qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial null \
#-serial mon:stdio -nographic -net nic,model=cadence_gem \
#-kernel build/arm-rtems6-xilinx_zynq_a9_qemu-default/ftpd02.exe
cd ..
```