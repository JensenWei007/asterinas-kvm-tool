# asterinas-kvm-tool

Tools used by asterinas kvm of riscv64.

You can find qemu, initramfs.cpio.gz, Image(linux-7.2 from default config without SMP) in this repo's release.

## How to use

First, you need to add these three files to the initramfs.

Then, use a command to start it:

```sh
./qemu-system-riscv64 \
  -machine virt,accel=kvm \
  -cpu host \
  -bios none \
  -m 512M \
  -kernel Image \
  -initrd rv.cpio.gz \
  -append "rdinit=/sbin/init console=ttyS0 earlycon=sbi" \
  -serial mon:stdio -nographic
```

## How to build this tools

### linux

```sh
# Download from kernel.org
wget https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.3.tar.xz
tar -xf linux-7.3.tar.xz

cd linux-7.3

make ARCH=riscv defconfig

make ARCH=riscv menuconfig
# Next, we need to disable multi-core support(Platform type->Symmetric Multi-Processing).

make ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- -j$(nproc)
# All config just press "Enter"
```

### busybox

```sh
git clone https://git.busybox.net/busybox
cd busybox
CROSS_COMPILE=riscv64-linux-gnu- make menuconfig
# Select static compilation(settings->Build static binary)

CROSS_COMPILE=riscv64-linux-gnu- make -j $(nproc)

mkdir ~/busybox-temp/
CROSS_COMPILE=riscv64-linux-gnu- make CONFIG_PREFIX=~/busybox-temp install
# If an error occurs, you need to uncheck the tc option in the net->tc configuration.

# Then, package it as a .cpio.gz file.
cd ~/busybox-temp
find . -print0 | cpio --null -ov --format=newc | gzip -9 > ~/rv.cpio.gz
```

### qemu(static)

Cross-compiling a fully static QEMU is quite cumbersome, as the configuration of the various static libraries involved is highly complex; therefore, I recommend performing the compilation within a RISC-V host environment.

```sh
wget https://cdimage.ubuntu.com/ubuntu/releases/noble/release/ubuntu-24.04.5-preinstalled-server-riscv64.img.xz
# 404 Just go to this website and find it yourself. Usually the version number has changed.
xz -dk ubuntu-24.04.5-preinstalled-server-riscv64.img.xz
qemu-img resize -f raw ubuntu-24.04.5-preinstalled-server-riscv64.img +3G

git clone https://github.com/u-boot/u-boot.git
cd u-boot
make qemu-riscv64_smode_defconfig
CROSS_COMPILE=riscv64-linux-gnu- make -j8

# Here, we launch an Ubuntu instance for RISC-V and perform the compilation within it; although this requires a bit more waiting time, it is highly straightforward and convenient.
cd ..
qemu-system-riscv64 \
    -machine virt -nographic -m 2048 -smp 4 \
    -kernel u-boot/u-boot \
    -device virtio-net-device,netdev=eth0 -netdev user,id=eth0 \
    -device virtio-rng-pci \
    -drive file=ubuntu-24.04.5-preinstalled-server-riscv64.img,format=raw,if=virtio

sudo apt-get update
sudo apt-get install -y \
    git libglib2.0-dev libfdt-dev libpixman-1-dev \
    zlib1g-dev ninja-build build-essential \
    libslirp-dev

wget https://github.com/qemu/qemu/archive/refs/tags/v11.1.4.tar.gz
tar -xzvf v11.1.4.tar.gz
cd qemu-11.1.4

wget https://github.com/util-linux/util-linux/archive/refs/tags/v2.42.4.tar.gz
tar -xzvf v2.42.4.tar.gz
cd util-linux-2.42.4

sudo apt install -y autoconf automake libtool gettext autopoint bison pkg-config flex python3-venv python3-pip
./autogen.sh

./configure --enable-static --disable-shared --prefix=/usr/local \
        --disable-cramfs \
        --disable-uuidd
make -j$(nproc)
sudo make install

# Check whether .a is generated.
ls /usr/local/lib/libmount.a

cd ..

# Compile QEMU
export LDFLAGS="-L/usr/local/lib -static"
export CFLAGS="-I/usr/local/include"
./configure --target-list=riscv64-softmmu --static \
    --extra-ldflags="-L/usr/local/lib" \
    --extra-cflags="-I/usr/local/include" \
    --extra-ldflags="-Wl,--allow-multiple-definition"
    
make -j$(nproc)
# build/qemu-system-riscv64 is what we need, about 71M
# then quit qemu and get this from img file(you can use mount/umount)
```
