Way #1:
```
cd kernel
make run arch=x86_64 mode=debug

qemu-system-x86_64 -smp cores=4 -drive format=raw,file=target/x86_64/debug/bootimage.bin -serial mon:stdio -m 4G -device isa-debug-exit -drive format=qcow2,file=../user/build/x86_64.qcow2,media=disk,cache=writeback,id=sfsimg,if=none -device ahci,id=ahci0 -device ide-drive,drive=sfsimg,bus=ahci0.0 -nographic  -S -s

OR ## for x86_64.qcow2

qemu-system-x86_64 -smp cores=1 -drive format=raw,file=target/x86_64/release/bootimage.bin -serial mon:stdio -m 4G -device isa-debug-exit -drive format=qcow2,file=../user/build/x86_64.qcow2,media=disk,cache=writeback,id=sfsimg,if=none -device ahci,id=ahci0 -device ide-drive,drive=sfsimg,bus=ahci0.0 -nographic  -S -s

# in another terminal
# That is, if GDB is stopped at a breakpoint in a function in crate ‘A’, module ‘B’, then break B::f will attempt to set a breakpoint in a function named ‘f’ in a crate named ‘B’.
cd kernel
gdb target/x86_64/debug/rcore 
(gdb) target remote :1234
(gdb) continue
(gdb) b _start
(gdb) continue
(gdb) b rcore::trap::error::h608153f262c04ec9
## meet some crash
(gdb) where
```

Way #2:
```
cd kernel
make debug arch=x86_64 mode=debug
```

Way #3:
```
cd kernel
make run arch=x86_64 mode=debug
# in QEMU
# Press C-a c
/ # QEMU 3.1.0 monitor - type 'help' for more information
(qemu) gdbserver
Waiting for gdb connection on device 'tcp::1234'
(qemu)
# in another terminal
gdb target/x86_64/debug/rcore -x ../tools/gdbinit
```

### test gcc The quickest way to install GCC on Alpine Linux is by issuing the following command:
```
#for alpine linux
apk update
apk add build-base
```
## test dynamic_lib-based gcc
dynamic_lib-based gcc tools 位于 /usr/bin目录下
目前dynamic_lib-based gcc 执行会出错
```
### in rcore/kernel
cd kernel 
make run arch=x86_64 smp=1 mode=release LOG=debug
## 就可以进入到rcore的执行中

cd /test
#step0: 用gcc 这个driver 执行fork+execve来测试下面的cc1/as/ld的具体执行过程
gcc env1.c
#或者 分步骤测试
gcc -E env1.c -o env1.i
gcc -S env1.i

#或者 单独测试各个cc1/as/ld
#step1: produce dev1.i
gcc -E env1.c -o env1.i
#OR
/usr/libexec/gcc/x86_64-alpine-linux-musl/8.3.0/cc1 -E -quiet  env1.c -o env1.i
#step2: produce dev1.s
/usr/libexec/gcc/x86_64-alpine-linux-musl/8.3.0/cc1 -quiet env1.i -o env1.s

#step3: produce dev1.o
 /usr/x86_64-alpine-linux-musl/bin/as env1.s -o env1.o

#step4: produce dev1
/usr/x86_64-alpine-linux-musl/bin/ld -dynamic-linker /lib/ld-musl-x86_64.so.1 /usr/lib/crt1.o /usr/lib/crtn.o /usr/lib/gcc/x86_64-alpine-linux-musl/8.3.0/crtbeginS.o /usr/lib/gcc/x86_64-alpine-linux-musl/8.3.0/crtendS.o env1.o -o env1 -lc -static

```
## usr/kern mem layout
in kernel/src/arch/x86_64/consts.rs
